# 01 — Bare metal & SNO baseline

The baseline is **assumed, not automated**: machine + BIOS + SNO install + network
egress. Everything else in this runbook is scripted or scriptable.

## 1. Hardware / BIOS prerequisites

| Setting | Why |
|---|---|
| **VT-d / Intel VT-d enabled** | mandatory for GPU VFIO passthrough to VMs; verify ACPI DMAR tables exist (see check below) |
| **VT-x / virtualization enabled** | KubeVirt needs `/dev/kvm` (check: `ls -l /dev/kvm`) |
| **Above 4G decoding enabled** | large GPU BARs |
| SR-IOV enabled (if RDMA planned) | SR-IOV VFs on Mellanox NICs, see chapter 07 |

Verify DMAR/IOMMU support before installing anything:

```bash
# on any live Linux on the machine:
dmesg | grep -i dmar        # expect "DMAR: IOMMU enabled" entries / DRHD units
```

No DMAR tables = BIOS setting missing → fix in BIOS before continuing; software
cannot retrofit it.

## 2. SNO install (the baseline)

Single-node OpenShift on bare metal: use the agent-based installer (ZTP flow) or
`openshift-install` with a single-node `install-config.yaml` (`mastersSchedulable`,
one control-plane node that also runs workloads). Out of scope for this runbook —
follow the official OpenShift docs for the version you target (validated: 4.22).

After install, confirm:

```bash
oc get nodes                 # one node, Ready, roles master,worker
oc get clusterversion        # version complete
oc get co | grep -v True     # no degraded operators
```

## 3. AWS dev SNO (optional, for automation development)

A cloud SNO cannot do GPU passthrough (no real VFIO), but it is an excellent
cheap dev platform for the *automation* itself (CNV install, suite wiring, CI
dry runs). A complete IPI install/destroy script was developed during the bring-up effort
(single `install` / `destroy` entry point, m6i.2xlarge, ~$1.30/day); the same
flow is described in the official OpenShift IPI-on-AWS docs — automate it however
suits your environment.

## 4. Console access (debug lifeline)

Set up an htpasswd identity provider and keep the kubeadmin password flow working.
On a lab cluster it is worth keeping a static `system:admin` kubeconfig on your
workstation — most of this runbook assumes it.
