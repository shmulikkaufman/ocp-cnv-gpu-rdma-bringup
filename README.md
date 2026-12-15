# OCP + CNV + GPU + RDMA bring-up runbook

Detailed, field-tested steps to bring up a bare-metal OpenShift single-node (SNO)
cluster with OpenShift Virtualization (CNV), NVIDIA GPUs usable by **containers and
virtual machines** (device-plugin and DRA paths), and RDMA networking for
GPU-direct workloads.

Everything in chapters 01–06 was validated end-to-end on real hardware during the
NVIDIA-1662 bring-up effort; the RDMA chapter (07) is the documented procedure and
is explicitly marked as such.

## Reference environment (validated)

| Component | Value |
|---|---|
| Machine | Dell PowerEdge bare metal, 112 CPUs, 251 GB RAM |
| GPUs | 2× NVIDIA A2 (GA107GL, 16 GB, PCI `10de:25b6`), headless 3D controllers |
| Cluster | SNO, OCP 4.22.22 (k8s 1.35), single `control-plane,master,worker` node |
| OpenShift Virtualization | CNV 4.22.18 (kubevirt-hyperconverged) |
| GPU Operator | NVIDIA GPU Operator v26.7.3 (native NVIDIADriver/GPUCluster capable) |
| DRA driver | dra-driver-nvidia-gpu v0.5.1 (bundled by GPU Operator 26.7) |
| Guest OS | RHEL 9.8 cloud image, unregistered, no repos (CS9 repos used for builds) |
| BIOS | Virtualization + VT-d enabled (ACPI DMAR tables present) |
| IOMMU | `intel_iommu=on iommu=pt` kernel args via MachineConfig |

## Chapter index

| # | Doc | What it covers |
|---|---|---|
| 01 | [Bare metal & SNO baseline](docs/01-bare-metal-and-sno.md) | BIOS prerequisites, SNO install (the assumed baseline), AWS dev SNO for automation development |
| 02 | [OpenShift Virtualization (CNV)](docs/02-cnv.md) | OLM install, HCO CR, HostPath storage, reinstall gotchas |
| 03 | [NFD + GPU Operator](docs/03-gpu-operator.md) | GPU labeling, GPU operator, ClusterPolicy, gpuburn-in-containers sanity |
| 04 | [IOMMU & VM passthrough mode](docs/04-iommu-vm-passthrough.md) | IOMMU MachineConfig, ClusterPolicy sandboxWorkloads, HCO permitted devices |
| 05 | [Native DRA](docs/05-dra.md) | KubeVirt DRA gates, NVIDIADriver + GPUCluster, ResourceClaims, vfio class |
| 06 | [VMs & guest driver](docs/06-vm-guest.md) | Guest image upload/clone, cloud-init driver install, gpu_burn verification |
| 07 | [RDMA / GPUDirect](docs/07-rdma.md) | NIC prerequisites, NVIDIA Network Operator, peermem, verification |
| — | [Troubleshooting](docs/troubleshooting.md) | Every real failure hit during bring-up, with root causes |
| — | [Automation mapping](docs/automation.md) | Which nvidia-ci suite automates which chapter |

## Install order (hard dependencies)

```
01 SNO baseline
 └─> 02 CNV                        (needs: nothing beyond baseline)
      └─> 03 GPU Operator          (needs: NFD first for GPU labels)
           ├─> 04 IOMMU + vm-passthrough   (needs: GPU operator ready)
           │    └─> 06 VM + guest driver   (needs: 02 + 04)
           └─> 05 Native DRA               (needs: GPU operator >= 26.7)
                └─> 06 VM + guest driver   (DRA variant of the VM path)
07 RDMA                            (needs: 03; independent of 02/04/05)
```

ClusterPolicy (03/04) and GPUCluster (05) are **mutually exclusive** — the cluster
runs exactly one GPU management mode at a time. The mode can be flipped, but each
flip re-rolls the driver DaemonSets on the node (~5–10 min).

## Conventions

- `oc` commands assume a `system:admin` kubeconfig on the cluster.
- Where a step is automated by a test suite, the `automation.md` mapping names the
  exact suite and label filter — the suites are the canonical, re-runnable version
  of this runbook.
- Versions matter: pin to the versions above or re-read the linked docs for the
  CNV/GPU-operator deltas.
