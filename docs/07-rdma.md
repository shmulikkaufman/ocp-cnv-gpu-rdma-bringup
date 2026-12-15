# 07 — RDMA / GPUDirect RDMA

> ⚠️ **Status: documented procedure.** Chapters 01–06 were validated on real
> hardware. This chapter was *not* exercised on the reference SNO
> (no RDMA-capable NIC present) — it is compiled from the NVIDIA/Red Hat
> documentation and the nvidia-ci `nvidianetworking` suite. Verify on your
> hardware and feed fixes back into this repo.

RDMA gives pods and VMs direct memory access over the network without CPU copies;
**GPUDirect RDMA** extends this to GPU memory (no GPU↔CPU staging). Typical use:
NCCL-based distributed training, GPUDirect Storage, storage backends (NVMe-oF).

## 0. Prerequisites

| Requirement | Notes |
|---|---|
| RDMA-capable NIC | NVIDIA/Mellanox ConnectX-4 Lx or newer (RoCE) or InfiniBand HCA |
| BIOS | SR-IOV enabled (chapter 01) |
| Host kernel | RDMA core modules available (RHCOS ships them); MOFED driver needed for advanced features — deployed by the NVIDIA Network Operator below |
| GPU Operator | chapter 03 installed (for peermem) |
| IOMMU | not strictly required for RoCE; required if you use VF passthrough |

Check what the node actually has:

```bash
oc debug node/<node> -- chroot /host sh -c 'lspci | grep -i mellanox; lsmod | grep -E "ib_|mlx"'
```

## 1. SR-IOV Network Operator (Red Hat)

```bash
cat <<'EOF' | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: sriov-network-operator
  namespace: openshift-sriov-network-operator
spec:
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  name: sriov-network-operator
  channel: stable
  installPlanApproval: Automatic
EOF
```

Create a node policy exposing VFs on the ConnectX port (example: ConnectX-4 Lx,
`ens1f0`, RoCE):

```bash
cat <<'EOF' | oc apply -f -
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetworkNodePolicy
metadata:
  name: rdma-nic-policy
  namespace: openshift-sriov-network-operator
spec:
  nodeSelector:
    feature.node.kubernetes.io/custom-rdma: "true"   # or your GPU node selector
  resourceName: mellanoxrdma
  priority: 99
  numVfs: 8
  nicSelector:
    pfNames: ["ens1f0"]
  deviceType: netdevice
  isRdma: true          # enables RDMA mode on the VFs
EOF
```

Wait for the node to be configured (`oc get sriovnetworknodestates -n openshift-sriov-network-operator -o yaml`).

## 2. NVIDIA Network Operator (MOFED driver + OFED stack)

The NVIDIA Network Operator deploys MOFED (driver container), the RDMA device
plugin, and NIC-related DaemonSets. It is the NVIDIA-recommended path when you
need full OFED features (including the cni plugins and multi-NIC GPUDirect):

```bash
oc create ns nvidia-network-operator
# install the operator from NVIDIA's catalog (network-operator), then create the
# NVIDIANetwork CR pinned to your NIC family:
cat <<'EOF' | oc apply -f -
apiVersion: nvidia.com/v1alpha1
kind: NVIDIANetwork
metadata:
  name: nvidia-network
  namespace: nvidia-network-operator
spec:
  ofedDriver:
    deploy: true
  rdmaSharedDevicePlugin:
    deploy: true
    resources:
    - name: rdma_shared_device_a
      vendors: ["15b3"]        # Mellanox vendor ID
EOF
```

> The nvidia-ci `nvidianetworking` suite automates exactly this
> (see automation.md, label `nno`). If you use the SR-IOV operator path only
> (step 1) with the in-kernel RDMA stack, MOFED is optional for basic RoCE —
> but GPUDirect RDMA and NCCL generally want MOFED.

## 3. Enable RDMA in the GPU Operator (peermem)

GPUDirect RDMA needs the NVIDIA peer-memory kernel module. The GPU Operator
deploys it when enabled:

```bash
oc patch clusterpolicy gpu-cluster-policy --type merge \
  -p '{"spec":{"rdma":{"enabled":true}}}'
oc wait --for=jsonpath='{.status.state}'=ready clusterpolicy/gpu-cluster-policy --timeout=20m
```

This rolls the `nvidia-peermem` DaemonSet onto GPU nodes (works alongside both
ClusterPolicy and NVIDIADriver modes).

## 4. RDMA network attachment for pods

```bash
cat <<'EOF' | oc apply -f -
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetwork
metadata:
  name: rdma-net
  namespace: openshift-sriov-network-operator
spec:
  resourceName: mellanoxrdma
  networkNamespace: <app-namespace>
  isRdma: true
EOF
```

Pods request the network via a NetworkAttachmentDefinition + annotation
(`k8s.v1.cni.cncf.io/networks: rdma-net`).

## 5. RDMA tests (ordered, infra → GPU)

### Test 1 — device visibility (single pod)

```bash
oc run rdma-check --rm -it --image=quay.io/mellanox/rdma-tools:latest \
  --restart=Never -- sh -c 'ibv_devinfo | head -30; ibstat | head -20'
```

Expect: `mlx5_0` (or similar) devices, `PORT_ACTIVE`, link layer Ethernet (RoCE)
or InfiniBand.

### Test 2 — bandwidth pod-to-pod (perftest)

```bash
# server
oc run bw-server --image=quay.io/mellanox/rdma-tools:latest --restart=Never \
  -- sh -c 'ib_write_bw -d mlx5_0 -R --report_gbits'

# client (in another pod on another node, same RDMA network)
oc run bw-client --image=quay.io/mellanox/rdma-tools:latest --restart=Never \
  -- sh -c 'ib_write_bw -d mlx5_0 -R --report_gbits <server-ip>'
```

Expect: line-rate Gbit/s figures (ConnectX-4 Lx ~ 25 Gb/s per port at 100GbE...
i.e. whatever your link speed allows, ~90%+ of nominal).

### Test 3 — GPUDirect RDMA (GPU buffers over RDMA)

perftest's `--use_cuda` exercises GPU memory registration directly — the
definitive GPUDirect check:

```bash
# server (on GPU node A; requests an NVIDIA GPU + RDMA net)
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: gd-server
  annotations:
    k8s.v1.cni.cncf.io/networks: <app-namespace>/rdma-net
spec:
  restartPolicy: Never
  containers:
  - name: gd
    image: quay.io/mellanox/perftest:latest   # or a CUDA-enabled perftest build
    command: ["ib_write_bw", "-d", "mlx5_0", "-R", "--use_cuda=0", "--report_gbits"]
    resources:
      limits:
        nvidia.com/gpu: 1
        rdma/mellanoxrdma: 1
EOF
```

Point a matching client at it (same flags + server IP). Compare against
Test 2: GPU-direct numbers within ~10% of host-memory numbers confirm
GPUDirect is actually bypassing the CPU. If perftest errors with
`ibv_reg_mr failed` / `Cannot allocate memory` → peermem not loaded
(`lsmod | grep nvidia_peermem` on the node; check step 3).

### Test 4 — NCCL sanity (real-world workload)

If the end goal is distributed training, a 2-pod NCCL allreduce over the RDMA
network is the final acceptance test (NCCL_DEBUG=INFO shows
`NET/IB` or `NET/IBGDA` transport selected — the latter = GPUDirect).

## Troubleshooting

- `ibv_devinfo` empty → VF policy not applied / wrong resourceName; check
  `sriovnetworknodestates`
- `Cannot allocate memory` on GPU registration → peermem module missing
- Bandwidth at CPU-copy levels → GPUDirect not engaged; verify
  `--use_cuda` + peermem + MOFED presence
- MOFED vs kernel RDMA mismatch after node upgrade → redeploy the driver
  DaemonSet (Network Operator handles this)
