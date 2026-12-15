# 03 — NFD + GPU Operator

Labels GPU nodes via Node Feature Discovery and installs the NVIDIA GPU Operator
with a ready ClusterPolicy: driver in containers, device plugin, DCGM.

## 1. NFD operator

```bash
cat <<'EOF' | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: nfd
  namespace: openshift-nfd
spec:
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  name: cluster-nfd
  channel: stable
  installPlanApproval: Automatic
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: nfd-operator-group
  namespace: openshift-nfd
EOF

cat <<'EOF' | oc apply -f -
apiVersion: nfd.openshift.io/v1
kind: NodeFeatureDiscovery
metadata:
  name: nfd-instance
  namespace: openshift-nfd
EOF
```

Verify GPU nodes are labeled:

```bash
oc get nodes -l nvidia.com/gpu.present=true
```

## 2. GPU Operator

The GPU operator is deployed from NVIDIA's own catalog (validated: v26.7.3):

```bash
oc create ns nvidia-gpu-operator
oc label ns nvidia-gpu-operator openshift.io/cluster-monitoring=true

cat <<'EOF' | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: gpu-operator-certified
  namespace: nvidia-gpu-operator
spec:
  source: certified-operators
  sourceNamespace: openshift-marketplace
  name: gpu-operator-certified
  channel: v26.7
  installPlanApproval: Automatic
EOF
```

## 3. ClusterPolicy (GPU management)

The simplest deployment is the CSV's alm-examples ClusterPolicy (default
driver-container mode). In the operator's namespace:

```bash
oc get csv -n nvidia-gpu-operator -o json | jq -r '.items[0].metadata.annotations["alm-examples"]' \
  | jq '.[] | select(.kind=="ClusterPolicy")' | oc apply -f -
```

Set the node selector to your GPU worker label first if needed, then wait:

```bash
oc wait --for=jsonpath='{.status.state}'=ready clusterpolicy/gpu-cluster-policy --timeout=20m
```

## 4. Sanity check — gpuburn in a container

```bash
cat <<'EOF' | oc run gpuburn --rm -it --image=quay.io/wabouham/gpu_burn_amd64:ubi9 --restart=Never -- -i 3600 2>/dev/null || true
apiVersion: v1
kind: Pod
metadata:
  name: gpuburn
spec:
  restartPolicy: Never
  containers:
  - name: gpuburn
    image: quay.io/wabouham/gpu_burn_amd64:ubi9
    command: ["./gpu_burn", "60"]
    resources:
      limits:
        nvidia.com/gpu: 1
EOF
```

Expect `OK` and `errors: 0` in the output. Note: `compare.ptx` ships inside the
image — running the bare binary elsewhere without it yields instant `DIED!`
errors.

## Gotchas

- **ClusterPolicy vs GPUCluster are mutually exclusive** (chapter 05 deploys
  GPUCluster and must delete ClusterPolicy first). The `gpucluster-controller`
  refuses to reconcile while a ClusterPolicy exists.
- **`useNvidiaDriverCRD=true`** must be set in the ClusterPolicy
  (`spec.driver.useNvidiaDriverCRD`) *before* the operator will reconcile an
  NVIDIADriver CR — without it the nvidia-driver-controller silently skips with
  "useNvidiaDriverCRD is not enabled in ClusterPolicy".
- **`nvidia-operator-validator` can hang mid-init** (cuda-validation stuck after
  success), leaving `state-operator-validation` not ready forever while
  everything is actually healthy. Bouncing the validator pod fixes it instantly:
  `oc delete pod -n nvidia-gpu-operator -l app=nvidia-operator-validator`
