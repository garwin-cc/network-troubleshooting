# Container and Kubernetes Networking

Use this reference when the failing service runs inside Docker, containerd, or Kubernetes pods, or when veth pairs, overlays, CNI plugins, kube-proxy, or service routing are suspected.

## Layered Diagnosis Order

Container networking stacks layers on top of the host kernel. Work through them in order to avoid chasing symptoms at the wrong layer:

1. DNS resolution (can the pod look up the service name?) → `references/dns-and-resolution.md`
2. Pod/container connectivity (veth, bridge, overlay reachability)
3. MTU (overlay encapsulation reduces effective MTU)
4. Service routing (kube-proxy iptables/IPVS rules)
5. Node-level conntrack and firewall
6. Host network and physical path

## MTU in Overlay Networks

Overlay encapsulation reduces the effective MTU available to pod traffic:

| Encapsulation | Overhead | Safe pod MTU (host MTU 1500) |
|---------------|----------|-------------------------------|
| VXLAN | ~50 bytes | 1450 |
| IPIP | 20 bytes | 1480 |
| WireGuard | ~60 bytes | 1440 |

Mismatched MTU causes connections that work for small payloads but hang or drop for larger ones (e.g., HTTP works, but large file transfers or gRPC streams fail).

```bash
# Check host interface MTU
ip link show

# Check MTU inside a pod network namespace
ip netns exec <netns-id> ip link show eth0

# Or exec directly into the pod
kubectl exec -it <pod> -- ip link show eth0

# Test for path MTU issues
ping -M do -s 1400 <pod-ip>
```

## veth and Bridge Checks

```bash
# List network namespaces (each pod gets one)
ip netns list

# Show all veth pairs on the node
ip link show type veth

# Show bridge and its ports
bridge link show

# Map a container PID to its network namespace (Docker)
docker inspect <container> --format '{{.State.Pid}}'
nsenter -t <pid> -n ip link show
nsenter -t <pid> -n ip route
```

## Pod-to-Pod Connectivity

```bash
# Basic reachability between pods
kubectl exec -it <pod-a> -- ping <pod-b-ip>

# Confirm node-level routing for a pod IP
ip route get <pod-ip>

# Check node's pod CIDR
kubectl get node <node-name> -o jsonpath='{.spec.podCIDR}'

# Traceroute across overlay
kubectl exec -it <pod> -- traceroute <target-ip>
```

If `ping` works between pods on the same node but fails across nodes, the overlay network is not routing between nodes correctly.

## CNI Plugin Diagnostics

### Flannel (VXLAN mode)

```bash
# Check VXLAN tunnel interface
ip link show flannel.1

# Check VXLAN FDB (should have an entry per node)
bridge fdb show dev flannel.1

# Check flannel routes
ip route show | grep flannel
```

Missing FDB entries mean traffic to pods on another node has no forwarding path.

### Calico

```bash
# Node status and BGP peer health
calicoctl node status

# Check if policy is blocking traffic
calicoctl get networkpolicy -A
kubectl describe networkpolicy <name> -n <namespace>
```

### Cilium

```bash
cilium status
cilium endpoint list
cilium monitor --type drop    # live drop events with reason
```

## kube-proxy and Service Routing

```bash
# Check kube-proxy mode (iptables or ipvs)
kubectl get configmap -n kube-system kube-proxy -o yaml | grep mode

# Verify service endpoints are populated
kubectl get endpoints <service-name> -n <namespace>

# iptables mode: find rules for a service
iptables-save | grep <service-cluster-ip>

# IPVS mode: list backend servers for a VIP
ipvsadm -Ln | grep -A5 <service-cluster-ip>
```

If a service has no endpoints, kube-proxy has no backends to forward to. Check that backing pods are `Running` and pass their readiness probe.

## Node-Level Conntrack for Container Traffic

Container runtimes and kube-proxy generate many short-lived connections. Conntrack table exhaustion is common on high-traffic nodes and causes intermittent new-connection failures.

```bash
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max

# Filter for a specific pod IP
conntrack -L 2>/dev/null | grep <pod-ip> | head -20
```

See `references/conntrack-and-nat.md` for mitigation steps.

## Common Patterns and Root Causes

| Symptom | First suspects |
|---------|---------------|
| Pod reaches external IPs but not other pods | Overlay routing, missing VXLAN FDB entries |
| Service cluster IP unreachable | kube-proxy not running, iptables/IPVS rules missing |
| Intermittent failures under load on a node | Conntrack table exhaustion |
| Large payload hangs, small requests work | MTU mismatch in overlay |
| DNS names fail inside pod, IPs work | CoreDNS unreachable, or ndots/search domain misconfiguration |
| Works on same node, fails across nodes | Overlay network, node firewall, or BGP routing issue |
