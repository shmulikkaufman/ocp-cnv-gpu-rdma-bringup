# Automation mapping — nvidia-ci suites

Every chapter of this runbook has a canonical, re-runnable implementation in the
nvidia-ci repo (PR #874: https://github.com/rh-ecosystem-edge/nvidia-ci/pull/874).
The suites are idempotent against a standing cluster (adopt what exists) and
clean up what they create.

```bash
export KUBECONFIG=<system:admin kubeconfig>
```

| Chapter | Suite / step | Invocation |
|---|---|---|
| 01 gates | preflight | `TEST_FEATURES=preflight TEST_LABELS='nvidia-ci,preflight' make run-tests` |
| 02 CNV | cnv (install + keep) | `CNV_CLEANUP=false TEST_FEATURES=cnv TEST_LABELS='nvidia-ci,cnv' make run-tests` |
| 03 NFD + GPU operator | envprep | `TEST_FEATURES=envprep TEST_LABELS='nvidia-ci,envprep' make run-tests` |
| 03 ClusterPolicy + gpuburn-in-containers | nvidiagpu | `NVIDIAGPU_CLEANUP=false TEST_FEATURES=nvidiagpu TEST_LABELS='nvidia-ci,gpu' make run-tests` |
| 04 IOMMU | envprep step | `TEST_FEATURES=envprep TEST_LABELS='iommu-enable' make run-tests` |
| 04 vm-passthrough switch | envprep step | `TEST_FEATURES=envprep TEST_LABELS='vm-passthrough' make run-tests` |
| 05 native DRA (deploy + claims) | dra suite | `TEST_FEATURES=dra TEST_LABELS='nvidia-ci,gpu' make run-tests` (gpuallocation/computedomain suites) |
| 05+06 DRA passthrough VM + gpuburn | vmgpuburn-dra | `TEST_FEATURES=vmgpuburn TEST_LABELS='vmgpuburn-dra' make run-tests` |
| 04+06 device-plugin VM + gpuburn | vmgpuburn | `TEST_FEATURES=vmgpuburn TEST_LABELS='vmgpuburn' make run-tests` |
| 07 NVIDIA Network Operator | nvidianetworking | `TEST_FEATURES=nvidianetwork TEST_LABELS='nvidia-ci,nno' make run-tests` |

Notes:

- The two VM suites are **mutually exclusive cluster modes**; never pass both
  labels in one filter. Each deploys its mode, tests, then restores.
- Guest image: the suites clone the golden DataVolume (default
  `a2-guest` in namespace `virtual-machines`); upload it once as in chapter 06,
  or override with `VMGPUBURN_DATAVOLUME` / `VMGPUBURN_SOURCE_NAMESPACE`.
- `NVIDIAGPU_CLEANUP=false` / `CNV_CLEANUP=false` keep the installed state for
  the next suite instead of uninstalling (chain mode).
- Suites require: golden guest image uploaded, cluster admin kubeconfig,
  `virtctl`, `podman` (gpu_burn extraction) on the runner.

Validated chain (2026-12-09/10, on the reference BM SNO):

```
preflight → cnv → envprep → nvidiagpu → envprep(vm-passthrough) → vmgpuburn   # device-plugin
preflight → cnv → envprep → nvidiagpu → vmgpuburn-dra                          # DRA
```

All steps green. (Detailed run logs live in the internal NVIDIA-1662 validation
report — not part of this repo.)
