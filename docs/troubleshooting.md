# Troubleshooting — real failures from the field

Every entry below was hit and root-caused during the NVIDIA-1662 bring-up on a
BM SNO (OCP 4.22 / CNV 4.22.18 / GPU Operator 26.7.3 / 2× A2).

## Cluster / operators

| Symptom | Root cause | Fix |
|---|---|---|
| HCO `Available=False` forever after CNV **reinstall**; `MigController resource has no conditions` | migration-operator's cluster-scoped RBAC survives the namespaced uninstall; new operator orphan-loops on it | `oc delete clusterrole,clusterrolebinding -l app.kubernetes.io/managed-by=kubevirt-migration-operator` |
| KubeVirt CR feature-gate patch reverts in seconds | HCO owns the CR and reconciles it | use the `kubevirt.kubevirt.io/jsonpatch` **annotation on the HCO CR** instead |
| ClusterPolicy `notReady` on `state-operator-validation` although all operands healthy | `nvidia-operator-validator` hung in init (cuda-validation stuck after success) | bounce: `oc delete pod -l app=nvidia-operator-operator-validator -n nvidia-gpu-operator` |
| GPUCluster controller refuses to reconcile | a ClusterPolicy still exists — mutually exclusive | delete ClusterPolicy first (save its spec) |
| NVIDIADriver CR ignored: "useNvidiaDriverCRD is not enabled" | ClusterPolicy gate required before the CR is processed | `spec.driver.useNvidiaDriverCRD: true` in ClusterPolicy first |
| `GPUCluster ... featureGates.PassthroughSupport in body must be of type boolean` | wrote `"true"` strings; CRD is `map[string]bool` | set booleans |

## DRA

| Symptom | Root cause | Fix |
|---|---|---|
| virt-launcher Pending: `cannot allocate all claims` | driver publishes only `type: gpu` devices; `vfio.gpu.nvidia.com` selects `type: vfio` | GPUCluster: `draDriver.featureGates: {PassthroughSupport: true, DeviceMetadata: true}` |
| libvirt: `unsupported configuration: VFIO PCI device assignment is not supported by the host` | launcher pod lacks `/dev/vfio/vfio` control device — dra-driver **v0.5.1** defaults `enableAPIDevice: false` | add `VfioDeviceConfig` opaque block to the claim: `iommu.enableAPIDevice: true` (default true from driver v0.6.0) |
| claim allocation fails at device preparation (`DeadlineExceeded`) | a process holds open `/dev/nvidia*` on the GPU — often DCGM/DCGM-exporter | disable dcgm + dcgmExporter on the GPUCluster (KubeVirt nodes) |
| no `type: vfio` devices after enabling the gates | device discovery happens only at kubelet-plugin start | wait for the plugin DaemonSet rollout (operator restarts it), then re-check slices |
| VM created but never Running + claim unallocated + PVC pending | same WFSC + scheduler chain: pod can't schedule ⇒ PVC never populates | fix the claim allocation first; the volume follows |

## VM / storage

| Symptom | Root cause | Fix |
|---|---|---|
| `ErrorPvcNotFound` on the VMI | PVCs cannot be referenced cross-namespace (golden image in another ns) | clone the DataVolume into the VM namespace |
| DataVolume stuck `PendingPopulation` | WFSC: no consumer bound yet; upload DVs deadlock | create a throwaway consumer pod or `virtctl image-upload --force-bind` |
| VM webhook: `userdata exceeds 2048 byte limit` | inline `cloudInitNoCloud.userData` size cap | offload to a Secret + `cloudInitNoCloud.secretRef` (CNV 4.22 name) |
| cloud-init did nothing / crashed parsing | multi-line script inside `runcmd:` breaks the YAML | base64 the script into a single-line runcmd |
| VM admitter: `unknown field userDataSecretRef` | field renamed in CNV 4.22 | use `secretRef` |
| virtctl upload fails 503 / upload proxy unreachable | apps domain not resolvable from workstation | add node IP → proxy hostname to `/etc/hosts` |

## Guest (RHEL 9.8 image)

| Symptom | Root cause | Fix |
|---|---|---|
| dnf installs driver **620**, module never builds on CS9 kernel | `module_hotfixes=1` on the NVIDIA repo defeats the `535-dkms` stream selection | hotfixes on CS9 repos only, never on the NVIDIA repo |
| driver installed but `nvidia-smi: command not found` | nvidia-smi ships in `nvidia-driver-cuda`, not the default profile | install `nvidia-driver-cuda` explicitly |
| dkms shows module `added` but never `installed` | `dkms.service` disabled; running kernel has no kernel-devel (unregistered image) | `dkms autoinstall -k $(rpm -q --qf '%{EVR}.%{ARCH}\n' kernel | sort -V | tail -1)` before reboot |
| gpu_burn instantly `DIED!` | `compare.ptx` missing next to the binary | always copy binary + compare.ptx together |
| gpuburn container `RunPodSchedulable` never satisfied in vm-passthrough mode | expected — GPUs are reserved for VMs in that mode | run container workloads before switching to vm-passthrough, or use the DRA mode |

## Test-tooling gotchas

- Ginkgo label filter `nvidia-ci` matches **every** spec whose label starts with
  `nvidia-ci:` (hierarchical labels) — filter by the plain suite labels
  (`vmgpuburn`, `vmgpuburn-dra`, `cnv`, …) to select one.
- glog at high verbosity is silent in default runs — anything needed for failure
  diagnosis must use the GinkgoWriter.
