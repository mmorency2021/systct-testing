# OpenShift Sysctl Configuration Guide

Complete procedure for configuring kernel sysctl parameters in OpenShift at every level: node, namespace, pod, and interface.

This guide uses `net.unix.max_dgram_qlen` as the example sysctl, but the same patterns apply to any namespaced `net.*` sysctl.

---

## Prerequisites

- OpenShift Container Platform 4.18+ (procedures apply to 4.20 / 4.22)
- Cluster admin privileges
- `oc` CLI authenticated to the cluster
- For interface-level: Multus CNI and the tuning plugin available (installed by default on OCP)

---

## 1. Node-Level Configuration

### Option A: Node Tuning Operator (Tuned CR)

The Node Tuning Operator manages the TuneD daemon on every node. This is the **recommended approach** for node-level sysctl tuning on OpenShift.

Create a custom Tuned CR:

```yaml
apiVersion: tuned.openshift.io/v1
kind: Tuned
metadata:
  name: custom-unix-dgram
  namespace: openshift-cluster-node-tuning-operator
spec:
  profile:
  - data: |
      [main]
      summary=Custom sysctl profile for net.unix.max_dgram_qlen
      include=openshift-node
      [sysctl]
      net.unix.max_dgram_qlen=512
    name: custom-unix-dgram
  recommend:
  - match:
    - label: node-role.kubernetes.io/worker
    priority: 20
    profile: custom-unix-dgram
```

Apply:

```bash
oc create -f custom-unix-dgram-tuned.yaml
```

Verify the profile is applied:

```bash
oc get profile.tuned.openshift.io -n openshift-cluster-node-tuning-operator
```

The `TUNED` column shows the active profile. `APPLIED: True` confirms the TuneD daemon applied it.

Verify on a node:

```bash
oc debug node/<node-name> -- chroot /host sysctl net.unix.max_dgram_qlen
# Expected: net.unix.max_dgram_qlen = 512
```

**Notes:**
- Always `include=openshift-node` (for workers) or `include=openshift-control-plane` (for control plane nodes) to inherit default tuning.
- Priority must be lower than 30 (the default `openshift-node` catch-all priority) to take effect. Use 20 or lower.
- The Tuned CR must be created in the `openshift-cluster-node-tuning-operator` namespace.
- Do not modify the default Tuned CR — create a new one. Changes to the default CR are overwritten by the Operator.

### Option B: MachineConfig

Writes a sysctl drop-in file directly to the node filesystem via the Machine Config Operator.

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  name: 99-worker-sysctl-unix-dgram
  labels:
    machineconfiguration.openshift.io/role: worker
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
      - path: /etc/sysctl.d/99-unix-dgram.conf
        mode: 0644
        contents:
          source: "data:,net.unix.max_dgram_qlen%3D512%0A"
```

Apply:

```bash
oc create -f 99-worker-sysctl-unix-dgram.yaml
```

**Note:** MachineConfig changes trigger a rolling reboot of the affected nodes. The Node Tuning Operator (Option A) does not require a reboot, making it the preferred approach for sysctl changes.

---

## 2. Namespace-Level Configuration

Namespace-level scoping requires two components: allowing the unsafe sysctl on the nodes (KubeletConfig) and restricting which namespaces can use it (SCC).

### Step 1: Allow the unsafe sysctl on nodes via KubeletConfig

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: allow-unix-dgram-sysctl
spec:
  machineConfigPoolSelector:
    matchLabels:
      pools.operator.machineconfiguration.openshift.io/worker: ""
  kubeletConfig:
    allowedUnsafeSysctls:
      - "net.unix.max_dgram_qlen"
```

Apply:

```bash
oc create -f allow-unix-dgram-kubeletconfig.yaml
```

Wait for the Machine Config Operator to roll out the change:

```bash
oc get mcp worker -w
# Wait for UPDATED=True, UPDATING=False
```

### Step 2: Create a custom SCC that permits the sysctl

```yaml
apiVersion: security.openshift.io/v1
kind: SecurityContextConstraints
metadata:
  name: allow-unix-dgram-scc
allowHostDirVolumePlugin: false
allowHostIPC: false
allowHostNetwork: false
allowHostPID: false
allowHostPorts: false
allowPrivilegeEscalation: false
allowPrivilegedContainer: false
allowedCapabilities: []
allowedUnsafeSysctls:
  - "net.unix.max_dgram_qlen"
defaultAddCapabilities: []
fsGroup:
  type: RunAsAny
readOnlyRootFilesystem: false
requiredDropCapabilities:
  - ALL
runAsUser:
  type: MustRunAsRange
seLinuxContext:
  type: MustRunAs
supplementalGroups:
  type: RunAsAny
volumes:
  - configMap
  - downwardAPI
  - emptyDir
  - persistentVolumeClaim
  - projected
  - secret
```

Apply:

```bash
oc create -f allow-unix-dgram-scc.yaml
```

### Step 3: Bind the SCC to the target namespace

```bash
oc adm policy add-scc-to-user allow-unix-dgram-scc -z default -n <target-namespace>
```

To bind to a specific service account:

```bash
oc adm policy add-scc-to-user allow-unix-dgram-scc -z <service-account> -n <target-namespace>
```

Only pods running in the target namespace with the matching service account will be allowed to set `net.unix.max_dgram_qlen`.

---

## 3. Pod-Level Configuration

Once the KubeletConfig and SCC are in place (from Section 2), set the sysctl per pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sysctl-test-pod
  namespace: <target-namespace>
spec:
  securityContext:
    sysctls:
    - name: net.unix.max_dgram_qlen
      value: "512"
  containers:
  - name: test
    image: registry.access.redhat.com/ubi9/ubi
    command: ["/bin/bash", "-c", "sysctl net.unix.max_dgram_qlen && sleep INF"]
```

Apply and verify:

```bash
oc create -f sysctl-test-pod.yaml
oc logs sysctl-test-pod -n <target-namespace>
# Expected output: net.unix.max_dgram_qlen = 512
```

Alternative verification:

```bash
oc exec sysctl-test-pod -n <target-namespace> -- sysctl net.unix.max_dgram_qlen
```

**Note:** If the KubeletConfig does not list the sysctl, the pod will be scheduled but will **not launch**. The pod events will show: `forbidden sysctl: "net.unix.max_dgram_qlen" not whitelisted`.

---

## 4. Interface-Level Configuration (Multus + Tuning CNI Plugin)

The tuning CNI meta plugin allows setting **interface-specific** network sysctls on secondary networks managed by Multus. It operates in a chain with a main CNI plugin.

**Important:** The tuning CNI plugin only supports **interface-level** sysctls (e.g., `net.ipv4.conf.IFNAME.*`, `net.ipv6.conf.IFNAME.*`). Non-interface sysctls like `net.unix.max_dgram_qlen` cannot be set via this method — use Sections 1-3 instead.

### Step 0: Verify Multus is available and configure the additional network

Multus CNI is installed by default on OpenShift. Verify it is running:

```bash
oc get pods -n openshift-multus -l app=multus
# All pods should be Running

oc get pods -n openshift-multus -l app=multus-additional-cni-plugins
# Confirms the tuning plugin is available
```

Verify the Cluster Network Operator supports additional networks:

```bash
oc get network.operator.openshift.io cluster -o jsonpath='{.spec.additionalNetworks}' | jq .
```

#### Option A: Configure the additional network via Cluster Network Operator

You can define additional networks cluster-wide through the Cluster Network Operator. This creates the NetworkAttachmentDefinition automatically in the target namespace.

```bash
oc edit networks.operator.openshift.io cluster
```

Add under `spec.additionalNetworks`:

```yaml
spec:
  additionalNetworks:
  - name: tuning-bridge-network
    namespace: <target-namespace>
    type: Raw
    rawCNIConfig: '{
      "cniVersion": "0.4.0",
      "name": "tuning-bridge-network",
      "plugins": [
        {
          "type": "bridge",
          "bridge": "mybr0",
          "ipam": {
            "type": "static",
            "addresses": [{"address": "10.10.0.0/24"}]
          }
        },
        {
          "type": "tuning",
          "sysctl": {
            "net.ipv4.conf.IFNAME.accept_redirects": "0",
            "net.ipv4.conf.IFNAME.accept_source_route": "0"
          }
        }
      ]
    }'
```

Verify the NetworkAttachmentDefinition was created:

```bash
oc get net-attach-def -n <target-namespace>
```

#### Option B: Create the NetworkAttachmentDefinition directly

If you prefer to manage it per-namespace without the Cluster Network Operator, create the NAD manually (shown in Step 1 below).

### Step 1: Create a NetworkAttachmentDefinition with the tuning plugin

```yaml
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: tuning-sysctl-example
  namespace: <target-namespace>
spec:
  config: '{
    "cniVersion": "0.4.0",
    "name": "tuning-sysctl-example",
    "plugins": [
      {
        "type": "bridge",
        "bridge": "mybr0",
        "ipam": {
          "type": "static",
          "addresses": [{"address": "10.10.0.10/24"}]
        }
      },
      {
        "type": "tuning",
        "sysctl": {
          "net.ipv4.conf.IFNAME.accept_redirects": "0",
          "net.ipv4.conf.IFNAME.accept_source_route": "0",
          "net.ipv4.conf.IFNAME.rp_filter": "1"
        }
      }
    ]
  }'
```

`IFNAME` is a token that gets replaced at runtime with the actual interface name (e.g., `net1`).

Apply:

```bash
oc create -f tuning-sysctl-nad.yaml
```

### Step 2: Create a pod that references the NetworkAttachmentDefinition

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multus-sysctl-test
  namespace: <target-namespace>
  annotations:
    k8s.v1.cni.cncf.io/networks: tuning-sysctl-example
spec:
  containers:
  - name: test
    image: registry.access.redhat.com/ubi9/ubi
    command: ["/bin/bash", "-c", "sysctl -a | grep net.ipv4.conf.net1 && sleep INF"]
    securityContext:
      runAsUser: 2000
      runAsGroup: 3000
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
```

Apply:

```bash
oc create -f multus-sysctl-test.yaml
```

### Step 3: Verify

```bash
oc exec multus-sysctl-test -n <target-namespace> -- sysctl net.ipv4.conf.net1.accept_redirects
# Expected: net.ipv4.conf.net1.accept_redirects = 0

oc exec multus-sysctl-test -n <target-namespace> -- sysctl net.ipv4.conf.net1.rp_filter
# Expected: net.ipv4.conf.net1.rp_filter = 1
```

---

## Testing Procedure

### Test 0: Validate partner claim — pod-level sysctls do NOT apply to Multus interfaces

The partner reports that interface-level sysctls set via `securityContext.sysctls` do not take effect on Multus secondary interfaces. This test validates that claim before investing in the tuning CNI plugin setup.

**Objective:** Prove that `securityContext.sysctls` only affects the pod's default network namespace and does NOT propagate to Multus secondary interfaces.

#### Prerequisites for this test

```bash
# Verify Multus is running
oc get pods -n openshift-multus -l app=multus
oc get pods -n openshift-multus -l app=multus-additional-cni-plugins

# Create a test namespace
oc new-project sysctl-multus-test

# If testing with unsafe sysctls, ensure KubeletConfig and SCC are in place (Section 2)
# For a simpler test, net.ipv4.conf.all.accept_redirects defaults to 1 on most systems
```

#### Step 1: Create a basic NetworkAttachmentDefinition (no tuning plugin)

```yaml
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: multus-no-tuning
  namespace: <target-namespace>
spec:
  config: '{
    "cniVersion": "0.4.0",
    "name": "multus-no-tuning",
    "plugins": [
      {
        "type": "bridge",
        "bridge": "testbr0",
        "ipam": {
          "type": "static",
          "addresses": [{"address": "10.20.0.10/24"}]
        }
      }
    ]
  }'
```

#### Step 2: Deploy a pod with Multus AND pod-level sysctl (no tuning plugin)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multus-no-tuning-pod
  namespace: <target-namespace>
  annotations:
    k8s.v1.cni.cncf.io/networks: multus-no-tuning
spec:
  securityContext:
    sysctls:
    - name: net.ipv4.conf.all.accept_redirects
      value: "0"
  containers:
  - name: test
    image: registry.access.redhat.com/ubi9/ubi
    command: ["/bin/bash", "-c", "sleep INF"]
```

**Note:** `net.ipv4.conf.all.accept_redirects` requires KubeletConfig `allowedUnsafeSysctls` and SCC to be in place. Alternatively, use a safe sysctl like `net.ipv4.ping_group_range` for a simpler test.

#### Step 3: Check the sysctl on both interfaces

```bash
# Check the default interface (eth0) — should reflect the pod-level sysctl
oc exec multus-no-tuning-pod -n <target-namespace> -- sysctl net.ipv4.conf.eth0.accept_redirects
# Expected: 0 (pod-level sysctl applied)

# Check the Multus secondary interface (net1) — partner says this will NOT reflect the sysctl
oc exec multus-no-tuning-pod -n <target-namespace> -- sysctl net.ipv4.conf.net1.accept_redirects
# Expected: 1 (default value — pod-level sysctl NOT applied to Multus interface)

# Also check the "all" and "default" pseudo-interfaces for comparison
oc exec multus-no-tuning-pod -n <target-namespace> -- sysctl net.ipv4.conf.all.accept_redirects
oc exec multus-no-tuning-pod -n <target-namespace> -- sysctl net.ipv4.conf.default.accept_redirects
```

#### Step 4: Now deploy with the tuning CNI plugin and compare

```yaml
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: multus-with-tuning
  namespace: <target-namespace>
spec:
  config: '{
    "cniVersion": "0.4.0",
    "name": "multus-with-tuning",
    "plugins": [
      {
        "type": "bridge",
        "bridge": "testbr0",
        "ipam": {
          "type": "static",
          "addresses": [{"address": "10.20.0.20/24"}]
        }
      },
      {
        "type": "tuning",
        "sysctl": {
          "net.ipv4.conf.IFNAME.accept_redirects": "0"
        }
      }
    ]
  }'
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multus-with-tuning-pod
  namespace: <target-namespace>
  annotations:
    k8s.v1.cni.cncf.io/networks: multus-with-tuning
spec:
  containers:
  - name: test
    image: registry.access.redhat.com/ubi9/ubi
    command: ["/bin/bash", "-c", "sleep INF"]
```

```bash
# Check the Multus interface — should now reflect the tuning plugin sysctl
oc exec multus-with-tuning-pod -n <target-namespace> -- sysctl net.ipv4.conf.net1.accept_redirects
# Expected: 0 (tuning CNI plugin applied it at interface level)
```

#### Step 5: Compare results

| Scenario | `eth0` value | `net1` (Multus) value | Result |
|----------|-------------|----------------------|--------|
| Pod-level `securityContext.sysctls` only | 0 (applied) | 1 (default, NOT applied) | Confirms partner claim |
| Tuning CNI plugin via NAD | default | 0 (applied) | Tuning plugin works |

If `net1` shows the default value (1) in the first scenario and the configured value (0) in the second, the partner's claim is validated: **you must use the tuning CNI plugin to set sysctls on Multus secondary interfaces**.

#### Cleanup

```bash
oc delete pod multus-no-tuning-pod multus-with-tuning-pod -n <target-namespace>
oc delete net-attach-def multus-no-tuning multus-with-tuning -n <target-namespace>
```

---

### Test 1: Verify node-level (NTO or MachineConfig)

```bash
# Pick a worker node
NODE=$(oc get nodes -l node-role.kubernetes.io/worker -o jsonpath='{.items[0].metadata.name}')

# Check the sysctl value on the node
oc debug node/$NODE -- chroot /host sysctl net.unix.max_dgram_qlen

# If using NTO, check the applied profile
oc get profile.tuned.openshift.io -n openshift-cluster-node-tuning-operator
```

### Test 2: Verify pod-level

```bash
# Deploy test pod
oc apply -f sysctl-test-pod.yaml

# Check pod status (should be Running, not Pending)
oc get pod sysctl-test-pod -n <target-namespace>

# Verify the sysctl value inside the pod
oc exec sysctl-test-pod -n <target-namespace> -- sysctl net.unix.max_dgram_qlen

# Check pod events if it fails to launch
oc describe pod sysctl-test-pod -n <target-namespace>
```

### Test 3: Verify Multus interface-level

```bash
# Deploy the NetworkAttachmentDefinition and test pod
oc apply -f tuning-sysctl-nad.yaml
oc apply -f multus-sysctl-test.yaml

# Verify secondary interface exists
oc exec multus-sysctl-test -n <target-namespace> -- ip a show net1

# Verify interface-level sysctl
oc exec multus-sysctl-test -n <target-namespace> -- sysctl net.ipv4.conf.net1.accept_redirects
```

### Test 4: Negative test (verify isolation)

```bash
# Deploy a pod in a namespace WITHOUT the SCC binding
oc create namespace sysctl-denied-test

cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: sysctl-denied-pod
  namespace: sysctl-denied-test
spec:
  securityContext:
    sysctls:
    - name: net.unix.max_dgram_qlen
      value: "512"
  containers:
  - name: test
    image: registry.access.redhat.com/ubi9/ubi
    command: ["sleep", "INF"]
EOF

# This pod should fail to launch — verify:
oc describe pod sysctl-denied-pod -n sysctl-denied-test
# Expected event: forbidden sysctl or SCC denial

# Cleanup
oc delete namespace sysctl-denied-test
```

---

## Quick Reference

| Level | Method | Scope | Reboot Required | Works for `net.unix.max_dgram_qlen`? |
|-------|--------|-------|-----------------|--------------------------------------|
| **Node** | Node Tuning Operator (Tuned CR) | All pods on matching nodes | No | Yes |
| **Node** | MachineConfig | All pods on matching nodes | Yes | Yes |
| **Namespace** | KubeletConfig + SCC | Pods in namespace with matching SCC | Rolling (KubeletConfig) | Yes |
| **Pod** | `securityContext.sysctls` | Single pod | No | Yes |
| **Interface** | Multus + Tuning CNI plugin | Per-interface on secondary networks | No | No (interface-level only) |

---

## References

- [OCP 4.22 — Using sysctls in containers](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/nodes/working-with-containers#safe_and_unsafe_sysctls_nodes-containers-using)
- [OCP 4.18 — Node Tuning Operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/scalability_and_performance/using-node-tuning-operator)
- [OCP 4.20 — Configuring network settings (tuning CNI)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html-single/configuring_network_settings/index)
- [OCP 4.15 — Tuning plugin for interface-level sysctls](https://docs.redhat.com/en/documentation/openshift_container_platform/4.15/html/networking/configure-syscontrols-interface-tuning-cni)
- [OKD Latest — Using sysctls in containers](https://docs.okd.io/latest/nodes/containers/nodes-containers-sysctls.html)
- [OKD 4.14 — Node Tuning Operator](https://docs.okd.io/4.14/scalability_and_performance/using-node-tuning-operator.html)
- [Red Hat Blog — Using Multus CNI in OpenShift](https://www.redhat.com/en/blog/using-the-multus-cni-in-openshift)
- [Kernel patch — net.unix.max_dgram_qlen namespace support](https://patchwork.kernel.org/project/netdevbpf/patch/20211210204023.2595573-1-joannekoong@fb.com/)
- [Red Hat KB — Unable to enable unsafe sysctl in application pods](https://access.redhat.com/solutions/6977410)
