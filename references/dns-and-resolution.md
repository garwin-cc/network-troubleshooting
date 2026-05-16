# DNS and Resolution

Use this reference when the symptom is connection timeout or failure and the service is identified by name rather than IP, or when DNS lookup latency is suspected. DNS failures are frequently misidentified as TCP or network path problems — rule them out early.

## When to Suspect DNS

- Application connects by hostname and fails intermittently or with high latency.
- `curl <IP>` succeeds but `curl <hostname>` fails or is slow.
- First connection is slow; subsequent connections are fast (TTL caching effect).
- Kubernetes pods cannot reach services by name.
- `strace`/`ltrace` on the process shows `getaddrinfo` blocking.

## Basic Checks

```bash
# Check configured resolvers and options
cat /etc/resolv.conf

# Resolve using the system resolver
dig <hostname>
resolvectl query <hostname>        # systemd-resolved environments
nslookup <hostname>

# Test directly against a specific nameserver
dig @<nameserver-ip> <hostname>

# Measure resolution time
time dig <hostname>

# Confirm whether the issue is DNS-only (try the IP directly)
curl -v http://<ip>:<port>/
```

## Common Failure Patterns

### ndots and search domain latency

Kubernetes sets `ndots:5` by default. Short names are tried with each search domain suffix before a global lookup. With 3–4 search domains, a single unqualified hostname may trigger 4–5 DNS queries before succeeding.

```bash
grep -E 'ndots|search|options' /etc/resolv.conf
```

Use a trailing dot to force a fully-qualified lookup and skip search domains:

```bash
dig <hostname>.
```

### Slow or unreachable nameserver

```bash
for ns in $(awk '/^nameserver/{print $2}' /etc/resolv.conf); do
  echo "=== $ns ==="; dig @$ns <hostname> | grep -E 'Query time|status'
done
```

If one nameserver is slow and others are fast, the resolver may be hitting it first.

### Large response triggering UDP → TCP fallback

DNS uses UDP by default. Responses exceeding 512 bytes (or the negotiated EDNS buffer size) trigger a TCP retry. If port 53 TCP is blocked but UDP is allowed, large lookups time out silently.

```bash
# Force TCP
dig +tcp <hostname>

# Check response size
dig <hostname> | grep 'MSG SIZE'
```

## Kubernetes / CoreDNS

```bash
# Check CoreDNS pod health
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check CoreDNS logs for errors
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50

# Test DNS resolution from inside a pod
kubectl run dnstest --image=busybox --restart=Never --rm -it -- \
  nslookup <service>.<namespace>.svc.cluster.local

# Confirm the cluster DNS service and endpoints are healthy
kubectl get svc -n kube-system kube-dns
kubectl get endpoints -n kube-system kube-dns
```

CoreDNS issues manifest as `SERVFAIL` or timeout for in-cluster names while external DNS works fine.

## Interpretation

| Result | Meaning |
|--------|---------|
| `NXDOMAIN` | Name does not exist — check spelling, namespace, or missing DNS record |
| `SERVFAIL` | Upstream resolver failed — check connectivity to nameserver |
| No response / timeout | Firewall blocking UDP/TCP port 53 to the nameserver |
| Correct IP returned, connection still fails | DNS is not the cause — move to TCP/routing path |
| Very high `Query time` | Nameserver is slow or unreachable; resolver is retrying |
