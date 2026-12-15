# 04 — IOMMU & VM passthrough mode (device-plugin path)

Prepares the host for VFIO passthrough and switches the GPU operator to the
sandbox device-plugin mode so kubevirt VMs can consume GPUs. This is the
**legacy/de-risk path**; the DRA path is chapter 05. Use one or the other.

## 1. Enable host IOMMU

GPU VFIO passthrough requires an IOMMU. On Intel nodes apply a MachineConfig with
`intel_iommu=on iommu=pt` to the machine-config pool hosting the GPUs:

```bash
cat <<'EOF' | oc apply -f -
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: master
  name: 99-enable-iommu
spec:
  kernelArguments:
  - intel_iommu=on
  - iommu=pt
EOF
```

The node reboots (takes ~10 min on a SNO). Verify:

```bash
oc debug node/<node> -- chroot /host sh -c \
  'dmesg | grep -e DMAR -e IOMMU | head; ls /sys/kernel/iommu_groups | wc -l'
```

Expect DRHD units and hundreds of IOMMU groups on a typical server.

> Without an ACPI DMAR table (BIOS VT-d disabled), no kernel arg helps — the
> MachineConfig applies but no IOMMU groups appear. Fix the BIOS (chapter 01).

## 2. Switch ClusterPolicy to vm-passthrough

This enables the sandbox device plugin and vfio-manager (binds GPUs to vfio-pci):

```bash
oc patch clusterpolicy gpu-cluster-policy --type merge \
  -p '{"spec":{"sandboxWorkloads":{"enabled":true,"defaultWorkload":"vm-passthrough","mode":"kubevirt"}}}'

oc wait --for=jsonpath='{.status.state}'=ready clusterpolicy/gpu-cluster-policy --timeout=20m
```

After reconcile, the node:
- is labeled `nvidia.com/gpu.workload.config=vm-passthrough`
- exposes the sandbox resource named after the **full PCI product string**
  (e.g. `nvidia.com/GA107GL_A2___A16`) — *not* the NFD short name
- no longer exposes `nvidia.com/gpu` to containers (expected!)

```bash
oc get node -o json | jq '.items[].status.allocatable' | grep nvidia
```

## 3. Permit the devices in HCO

CNV 4.22+: permitted devices live under `spec.virtualization.permittedHostDevices`
(top-level in older docs — stale). The selector is `vendor:device` PCI IDs and
must mark the resource as externally provided by the sandbox device plugin:

```bash
oc patch hyperconverged -n openshift-cnv kubevirt-hyperconverged --type merge \
  -p '{"spec":{"virtualization":{"permittedHostDevices":{"pciHostDevices":[{"pciDeviceSelector":"10DE:25B6","resourceName":"nvidia.com/GA107GL_A2___A16","externalResourceProvider":true}]}}}}'
```

## 4. Verify the full path

Create a VM whose `spec.domain.devices.gpus[]` references the sandbox resource
(`deviceName: nvidia.com/GA107GL_A2___A16`), wait for Running, install the driver
in the guest (chapter 06), and run gpu_burn. The A2s validated at ~2800 Gflop/s.

> **Mode switching**: to return GPUs to containers, remove `sandboxWorkloads`
> from the ClusterPolicy (`oc patch ... --type json -p '[{"op":"remove","path":"/spec/sandboxWorkloads"}]'`)
> and wait for ready. The validator pod may need a bounce (chapter 03 gotchas).
