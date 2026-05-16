# IP Routing, ARP, MTU, and Fragmentation

Use this reference for route asymmetry, firewall drops, neighbor/ARP issues, rp_filter, MTU, or fragmentation.

## Routing and Reverse Path Filtering

`rp_filter` checks whether the source IP of a received packet is reachable through the expected reverse path.

Modes:

- `0`: disabled.
- `1`: strict mode; source must be reachable through the receiving interface's best reverse route.
- `2`: loose mode; source must be reachable through any route.

Checks:

```bash
ip route get <peer-ip>
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.<iface>.rp_filter
```

If asymmetric routing is expected, prefer disabling strict mode or using loose mode after validating policy:

```bash
sysctl -w net.ipv4.conf.all.rp_filter=2
sysctl -w net.ipv4.conf.<iface>.rp_filter=2
```

## Firewall Drops

Check both legacy and modern firewall stacks:

```bash
iptables -S
iptables -L -n -v
nft list ruleset
```

Use packet counters to confirm whether a rule is actually matching the failing traffic.

## ARP and Neighbor Issues

Checks:

```bash
ip neigh show
ip -s neigh show
sysctl -a | grep net.ipv4.neigh.default.gc_thresh
sysctl -a | grep arp_ignore
```

Symptoms:

- Neighbor entries stuck in `FAILED` or frequently flapping.
- ARP table pressure during bursts.
- ARP creation failure causing application-visible packet loss.

Mitigation after evidence:

```bash
sysctl -w net.ipv4.neigh.default.gc_thresh1=1024
sysctl -w net.ipv4.neigh.default.gc_thresh2=2048
sysctl -w net.ipv4.neigh.default.gc_thresh3=4096
```

## MTU

Checks:

```bash
ip link show dev <iface>
tracepath <peer-ip>
ping -M do -s <size> <peer-ip>
```

Look for path MTU black holes when small packets work but large packets hang or retransmit.

## Fragmentation and Reassembly

Likely causes:

- Fragment timeout.
- Fragment memory pressure.
- Fragment hash bucket conflict chains.
- Security distance checks.
- Insufficient memory to create a fragment queue.

Checks:

```bash
netstat -s | grep -i -E 'frag|reasm'
sysctl -a | grep -E 'ipfrag|frag'
dmesg | grep -i -E 'frag|memory|drop'
```

Prefer fixing MTU and path behavior over increasing fragmentation tolerance blindly.

