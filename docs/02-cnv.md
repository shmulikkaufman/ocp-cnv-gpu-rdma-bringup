# 02 — OpenShift Virtualization (CNV)

Installs the CNV 4.22 operator stack via OLM and the HyperConverged (HCO) CR, plus
HostPath Provisioner storage for VM disks. Validated: CNV 4.22.18 on OCP 4.22.22.

## 1. Install the operator

```bash
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-cnv
  labels:
    openshift.io/cluster-monitoring: "true"
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: kubevirt-hyperconverged-group
  namespace: openshift-cnv
spec: {}
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv
spec:
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  name: kubevirt-hyperconverged
  channel: stable-v4.22
  installPlanApproval: Automatic
EOF
```

## 2. Create the HyperConverged CR

```bash
cat <<'EOF' | oc apply -f -
apiVersion: hco.kubevirt.io/v1
kind: HyperConverged
metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv
EOF
```

Wait for Available (takes a few minutes on a SNO):

```bash
oc wait --for=jsonpath='{.status.conditions[?(@.type=="Available")].status}'=True \
  hyperconverged -n openshift-cnv kubevirt-hyperconverged --timeout=20m
```

## 3. VM storage — HostPath Provisioner

CNV's HPP is the simplest VM-disk storage on a SNO (uses node-local disks):

```bash
cat <<'EOF' | oc apply -f -
apiVersion: hostpathprovisioner.kubevirt.io/v1beta1
kind: HostPathProvisioner
metadata:
  name: hostpath-provisioner
spec:
  volumePools:
  - name: base
    path: /var/hppVolumes
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: hostpath-cnv
provisioner: kubevirt.io.hostpath-provisioner
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer    # important, see gotchas
EOF
```

> **WFSC gotcha**: with `WaitForFirstConsumer`, a DataVolume stays
> `PendingPopulation` until a pod actually consumes the PVC. If you create a
> DataVolume with no consumer (e.g. an upload DataVolume), the PVC-prime pod
> deadlocks. Fix: create a throwaway consumer pod that mounts the PVC, or bind
> the upload PVC with `virtctl image-upload --force-bind`.

## 4. Gotchas learned the hard way

### Re-install deadlock (CNV 4.22 migration operator)

Uninstalling CNV (deleting the HCO CR + Subscription + CSV + namespace) does **not**
remove the `kubevirt-migration-operator`'s cluster-scoped RBAC. On reinstall the
fresh operator treats the leftovers as orphan objects and reconcile-loops forever;
its `MigController` never gets conditions and **HCO stays `Available=False` /
`Progressing=True` indefinitely** (all operands are actually healthy).

Symptom: `MigController resource has no conditions` in the HCO conditions;
`Orphan object exists` spam in the migration operator log.

Fix — before reinstalling, remove the stale RBAC:

```bash
oc delete clusterrole -l app.kubernetes.io/managed-by=kubevirt-migration-operator
oc delete clusterrolebinding -l app.kubernetes.io/managed-by=kubevirt-migration-operator
```

### Unsupported KubeVirt feature gates

Never patch the `kubevirt` CR directly — HCO reverts it within seconds. For gates
the HCO API doesn't expose (the DRA gates in chapter 05), use the supported
jsonpatch annotation on the HCO CR:

```bash
oc annotate --overwrite -n openshift-cnv hyperconverged kubevirt-hyperconverged \
  kubevirt.kubevirt.io/jsonpatch='[{"op":"add","path":"/spec/configuration/developerConfiguration/featureGates/-","value":"<GateName>"}]'
```

HCO applies the patch and deliberately does not reconcile it back.

### CNV 4.22 API restructure

`permittedHostDevices` moved under `spec.virtualization.permittedHostDevices`
(older docs show it at the top level — stale).
