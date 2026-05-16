# Linux Packet Loss Map

Use this reference when the symptom is broad, mixed, or unclear.

## Symptom Triage

| Symptom | First fault domains | First checks |
|---|---|---|
| Connect timeout | SYN backlog, accept queue, firewall, route, conntrack | `ss -lnt`, `netstat -s`, `dmesg`, packet capture |
| Intermittent packet loss | NIC drops, backlog, softirq, conntrack, route asymmetry | `ethtool -S`, `/proc/net/softnet_stat`, conntrack stats |
| Local service unreachable | loopback, bind address, local firewall, listen state | `ip addr`, `ss -lntup`, `iptables`/`nft` |
| High latency | RTT, queueing, retransmission, small packet delay | `ping`, `hping`, `ss -ti`, packet capture |
| UDP loss | socket receive buffer, app processing, NIC/backlog, firewall | `ss -u`, socket stats, `ethtool -S` |
| Path-specific failure | route, rp_filter, MTU, firewall, ARP/neighbor | `ip route get`, `ip neigh`, `tracepath` |
| Name resolution failure or slow first connect | DNS config, nameserver reachability, CoreDNS | `dig`, `time dig`, `/etc/resolv.conf` |
| EADDRNOTAVAIL / "cannot assign requested address" | port exhaustion, TIME_WAIT, local port range | `ss -s`, `sysctl ip_local_port_range` |
| Idle connection fails after inactivity | NAT/firewall idle timeout vs keepalive settings | `ss -ti`, `sysctl tcp_keepalive_time` |
| Container/pod connectivity failure | veth, overlay MTU, CNI, kube-proxy rules | `ip netns`, `kubectl get endpoints`, `iptables-save` |

## Investigation Order

1. Define the failing tuple: source IP, destination IP, protocol, port, interface, time window.
2. Confirm whether the server is listening and which address it binds.
3. Check local socket queues and TCP statistics before blaming the network path.
4. Check kernel drop counters: NIC stats, backlog, conntrack, firewall, route/neighbor.
5. Capture packets close to both endpoints when counters do not explain the symptom.
6. Only then recommend tuning or topology changes.

## Common Branches

- SYN seen by server but no SYN-ACK: inspect SYN backlog, syncookies, firewall, or local TCP stack.
- SYN-ACK leaves server but client times out: inspect return route, firewall, rp_filter, NAT, or asymmetric path.
- Handshake completes but application stalls: inspect accept queue, app processing, socket buffers, TCP retransmits.
- Drops rise under load: inspect NIC Ring Buffer, softnet backlog, CPU softirq, conntrack table.
- Failure only across subnets: inspect route, rp_filter, ARP/neighbor, MTU, firewall policy.
- Name-based connect fails but IP-based succeeds: DNS is the cause — see `references/dns-and-resolution.md`.
- `connect()` returns EADDRNOTAVAIL: local port range exhausted — check TIME_WAIT count and `ip_local_port_range`.
- Established connection silently dies after idle period: keepalive vs NAT/firewall timeout mismatch — see `references/tcp-queue-and-timeout.md`.
- Container or pod cannot reach a service or peer pod: check overlay MTU, kube-proxy rules, and CNI status — see `references/container-and-k8s.md`.

