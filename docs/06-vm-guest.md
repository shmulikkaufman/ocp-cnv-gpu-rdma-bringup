# 06 — VMs & guest driver (gpu_burn verification)

How to get a RHEL 9.8 guest with an NVIDIA driver onto the cluster, attach a
GPU (via chapter 04 *or* 05), and prove the GPU works with gpu_burn.

## 1. Golden guest image upload (one-time)

Upload a qcow2 into a `virtual-machines` "golden" namespace; test runs clone
from it (never touch the golden copy):

```bash
oc create ns virtual-machines --dry-run=client -o yaml | oc apply -f -
oc label ns virtual-machines pod-security.kubernetes.io/enforce=privileged --overwrite

cat <<EOF | oc apply -f -
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: golden-rhel9
  namespace: virtual-machines
spec:
  source: {upload: {}}
  pvc:
    accessModes: [ReadWriteOnce]
    resources: {requests: {storage: 12Gi}}
    storageClassName: hostpath-cnv
EOF

# upload; --force-bind unblocks the WFSC PVC-prime deadlock (chapter 02)
virtctl image-upload dv golden-rhel9 -n virtual-machines --size=12Gi \
  --image-path=rhel-9.8-x86_64-kvm.qcow2 --storage-class=hostpath-cnv \
  --uploadproxy-url=https://cdi-uploadproxy-openshift-cnv.apps.<domain> \
  --insecure --no-create --force-bind
```

If the upload proxy hostname doesn't resolve from your workstation, add the
node IP to `/etc/hosts` for the apps domain.

## 2. Clone per test-run

PVCs cannot be referenced cross-namespace, so clone the golden DataVolume into
the test namespace (inherits storage class + size):

```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: vm-root
  namespace: <test-namespace>
spec:
  source:
    pvc: {name: golden-rhel9, namespace: virtual-machines}
  pvc:
    accessModes: [ReadWriteOnce]
    resources: {requests: {storage: 12Gi}}
    storageClassName: hostpath-cnv
```

Under WFSC the clone populates when the VMI pod binds the PVC — no waiting on
the DataVolume itself.

## 3. Cloud-init: the two hard limits

1. **2048 bytes**: inline `cloudInitNoCloud.userData` larger than 2048 bytes is
   rejected by the admission webhook. Put big payloads in a Secret and reference
   it — CNV 4.22 field name is `secretRef` (renamed from `userDataSecretRef`):

   ```yaml
   volumes:
   - name: cloudinitdisk
   cloudInitNoCloud:
       secretRef:
         name: <vm>-cloudinit      # secret must contain key: userdata
   ```

2. **YAML validity**: a multi-line shell script inside `runcmd:` breaks the
   cloud-config YAML. Base64-encode the script into a single-line entry:

   ```yaml
   runcmd:
   - echo <base64-of-script> | base64 -d | sudo bash
   ```

## 4. In-guest NVIDIA driver recipe (validated)

The RHEL 9.8 cloud image is unregistered with **no repositories**. The working
recipe uses CentOS Stream 9 repos for build tools and the NVIDIA CUDA repo for
the driver — **branch 535** (620 fails to compile on the CS9 kernel:
`dma_buf_invalidate_mappings` API removal).

Script (run via the base64 runcmd above):

```bash
#!/bin/bash
# CS9 repos: module_hotfixes=1 is REQUIRED here (lets CS9 packages bypass
# the NVIDIA module's filtering)
sudo tee /etc/yum.repos.d/cs9.repo >/dev/null <<'REPOS'
[cs9-base]
name=CentOS Stream 9 Base
baseurl=https://mirror.stream.centos.org/9-stream/BaseOS/x86_64/os/
enabled=1
gpgcheck=0
module_hotfixes=1

[cs9-app]
name=CentOS Stream 9 AppStream
baseurl=https://mirror.stream.centos.org/9-stream/AppStream/x86_64/os/
enabled=1
gpgcheck=0
module_hotfixes=1
REPOS

# NVIDIA repo: NO module_hotfixes here! With it, dnf ignores the enabled
# 535-dkms stream and installs 620 open-dkms, which cannot build on CS9.
sudo tee /etc/yum.repos.d/nvidia.repo >/dev/null <<'NVIDIA'
[cuda-rhel9-x86_64]
name=NVIDIA CUDA RHEL9
baseurl=https://developer.download.nvidia.com/compute/cuda/repos/rhel9/x86_64/
enabled=1
gpgcheck=0
NVIDIA

sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm >/dev/null 2>&1
sudo dnf install -y kernel kernel-devel gcc make dkms >/dev/null 2>&1

sudo dnf module reset nvidia-driver -y >/dev/null 2>&1
sudo dnf module enable nvidia-driver:535-dkms -y >/dev/null 2>&1

# nvidia-smi ships in nvidia-driver-cuda; the default profile does NOT pull it!
sudo dnf install -y nvidia-driver nvidia-driver-cuda >/dev/null 2>&1
sudo dnf install -y cuda-libraries-12-2 cuda-cudart-12-2 libcublas-12-2 >/dev/null 2>&1

# dkms.service is disabled on this image and the running kernel has no
# kernel-devel - build explicitly for the kernel that will boot:
KVER=$(rpm -q --qf '%{EVR}.%{ARCH}\n' kernel | sort -V | tail -1)
sudo dkms autoinstall -k "$KVER"

echo "blacklist nouveau" | sudo tee /etc/modprobe.d/blacklist-nouveau.conf >/dev/null
echo "options nouveau modeset=0" | sudo tee -a /etc/modprobe.d/blacklist-nouveau.conf >/dev/null
sudo dracut --force --kver "$KVER" >/dev/null 2>&1
sudo reboot
```

Runtime: ~5–10 min including the reboot. Validate with `nvidia-smi` (expect the
passed-through GPU, driver 535.309.01).

## 5. gpu_burn in the guest

gpu_burn needs the binary **and** `compare.ptx` side-by-side — missing .ptx
causes instant `DIED!` errors.

```bash
# extract from the container image on the runner:
podman cp $(podman create --name gb quay.io/wabouham/gpu_burn_amd64:ubi9):/app/gpu_burn .
podman cp gb:/app/compare.ptx . && podman rm gb

# copy into the guest (NodePort SSH):
scp -i <key> -P <nodeport> gpu_burn compare.ptx cloud-user@<nodeip>:/tmp/
ssh ... "cd /tmp && chmod +x gpu_burn && ./gpu_burn 60"
```

Pass criteria: output contains `OK`, no `FAILED`, `errors: 0`.
Validated on the A2s: ~2800 Gflop/s per GPU.
