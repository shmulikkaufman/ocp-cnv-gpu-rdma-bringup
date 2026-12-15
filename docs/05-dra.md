# 05 — Native DRA (ResourceClaim-based GPU assignment)

The modern path: GPUs are advertised through DRA (Dynamic Resource Allocation)
ResourceSlices, allocated via ResourceClaims, and (for VMs) bound to vfio-pci by
the DRA driver at claim preparation. Requires GPU Operator >= 26.7.

**Mutually exclusive with ClusterPolicy** — this chapter deletes it and deploys
`NVIDIADriver` + `GPUCluster` instead. Unlike chapter 04, no sandbox mode is
needed: the DRA driver does the vfio binding itself, and **container and VM
workloads can coexist on one node**.

## 1. Enable KubeVirt DRA feature gates

VMs consume claims only with the alpha `GPUsWithDRA` / `HostDevicesWithDRA`
gates. They are not exposed through the HCO API — set them via the jsonpatch
annotation (HCO applies it to the kubevirt CR and does not revert it):

```bash
oc annotate --overwrite -n openshift-cnv hyperconverged kubevirt-hyperconverged \
  kubevirt.kubevirt.io/jsonpatch='[{"op":"add","path":"/spec/configuration/developerConfiguration/featureGates/-","value":"GPUsWithDRA"},{"op":"add","path":"/spec/configuration/developerConfiguration/featureGates/-","value":"HostDevicesWithDRA"}]'
```

Verify propagation (also triggers a virt-api/virt-controller rollout):

```bash
oc get kubevirt -n openshift-cnv kubevirt-kubevirt-hyperconverged \
  -o jsonpath='{.spec.configuration.developerConfiguration.featureGates}'
```

## 2. Deploy NVIDIADriver

```bash
# 2a. ClusterPolicy must allow the NVIDIADriver CR to be reconciled
oc patch clusterpolicy gpu-cluster-policy --type merge \
  -p '{"spec":{"driver":{"useNvidiaDriverCRD":true}}}'
oc wait --for=jsonpath='{.status.state}'=ready clusterpolicy/gpu-cluster-policy --timeout=20m

# 2b. create NVIDIADriver from the CSV alm-examples
oc get csv -n nvidia-gpu-operator -o json \
  | jq -r '.items[0].metadata.annotations["alm-examples"]' \
  | jq '.[] | select(.kind=="NVIDIADriver")' | oc apply -f -

oc wait --for=jsonpath='{.status.state}'=ready nvidiadriver/gpu-driver --timeout=12m
```

## 3. Delete ClusterPolicy, create GPUCluster

```bash
oc delete clusterpolicy gpu-cluster-policy
oc wait --for=delete clusterpolicy/gpu-cluster-policy --timeout=5m

oc get csv -n nvidia-gpu-operator -o json \
  | jq -r '.items[0].metadata.annotations["alm-examples"]' \
  | jq '.[] | select(.kind=="GPUCluster")' | oc apply -f -
```

### For VM passthrough, patch the GPUCluster before/after apply

Three settings are required for `vfio.gpu.nvidia.com` claims to work:

```bash
oc patch gpucluster gpu-cluster --type merge -p '{
  "spec": {
    "dcgm":          {"enabled": false},
    "dcgmExporter":  {"enabled": false},
    "draDriver": {
      "featureGates": {
        "PassthroughSupport": true,
        "DeviceMetadata": true
      }
    }
  }
}'
```

Why each:
- **`PassthroughSupport`** — without it the driver advertises only `type: gpu`
  devices; the `vfio.gpu.nvidia.com` DeviceClass selects `type: vfio` devices, so
  claims **never allocate** ("cannot allocate all claims" forever).
- **`DeviceMetadata`** — exposes the VFIO API device + PCI metadata that
  virt-launcher/libvirt require.
- **DCGM/DCGM-exporter off** — they hold open handles on the GPUs and block the
  rebind to vfio-pci during claim preparation.

> `featureGates` values are **booleans** (`map[string]bool`) — string `"true"`
> fails CRD validation.

Verify: `vfio.gpu.nvidia.com` DeviceClass exists and the slices carry vfio
devices (discovery happens at kubelet-plugin start; wait for the plugin rollout):

```bash
oc get deviceclass
oc get resourceslices -o json | jq '[.items[].spec.devices[] | select(.attributes.type.string=="vfio")] | length'
# expect: >= 1
```

## 4. Claim template + VM

```bash
cat <<'EOF' | oc apply -f -
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: dra-gpu-claim
  namespace: <vm-namespace>
spec:
  spec:
    config: []            # v1 API has no claim-level config; see devices.config below
    devices:
      config:
      - opaque:
          driver: gpu.nvidia.com
          parameters:
            apiVersion: resource.nvidia.com/v1beta1
            kind: VfioDeviceConfig
            iommu:
              backendPolicy: LegacyOnly
              enableAPIDevice: true
      requests:
      - name: gpu
        exactly:
          deviceClassName: vfio.gpu.nvidia.com
          allocationMode: ExactCount
          count: 1
EOF
```

> **The opaque `VfioDeviceConfig` is required with dra-driver v0.5.1** (bundled by
> GPU Operator 26.7): `iommu.enableAPIDevice` defaults to **false** there (true
> only from v0.6.0). Without it the claim allocates, but virt-launcher lacks
> `/dev/vfio/vfio` and libvirt fails with *"unsupported configuration: VFIO PCI
> device assignment is not supported by the host"*.

VM wiring (kubevirt.io/v1):

```yaml
spec:
  template:
    spec:
      resourceClaims:
      - name: gpuclaim
        resourceClaimTemplateName: dra-gpu-claim
      domain:
        devices:
          gpus:
          - name: gpu0
            claimName: gpuclaim      # references spec.resourceClaims[].name
            requestName: gpu         # references the claim's request name
```

## 5. Verify

At allocation, the scheduler binds the claim, the DRA driver rebinds the physical
GPU to `vfio-pci`, and the launcher pod receives `/dev/vfio/<group>` **and**
`/dev/vfio/vfio`. Inside the guest: `lspci` shows the NVIDIA GPU; install the
guest driver (chapter 06) and run gpu_burn.

## Rollback

Delete GPUCluster, delete NVIDIADriver, recreate the ClusterPolicy (keep a copy
of its spec before deleting — the automation saves/restores it). With
`sandboxWorkloads` in the saved spec, vm-passthrough mode returns with it.
