# Conntrack and NAT

Use this reference for NAT, large connection counts, short-connection storms, intermittent connection failures, or suspected connection tracking drops.

## When to Suspect Conntrack

- Many short TCP connections.
- NAT gateway or container node.
- Intermittent connect timeout under load.
- Packet capture shows request enters the host but response path is missing or inconsistent.
- Kernel logs or counters show conntrack insert failures.

## Checks

```bash
cat /proc/sys/net/netfilter/nf_conntrack_max
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/net/stat/nf_conntrack
dmesg | grep -i -E 'conntrack|nf_conntrack|table full'
sysctl -a | grep -E 'nf_conntrack|ip_conntrack'
```

Some older systems use:

```bash
sysctl net.ipv4.netfilter.ip_conntrack_max
sysctl net.ipv4.netfilter.ip_conntrack_tcp_timeout_established
```

## Interpretation

- `nf_conntrack_count` near `nf_conntrack_max`: table exhaustion risk.
- `insert_failed` or `drop` counters increasing: new flows may be dropped.
- `table full, dropping packet`: conntrack capacity problem.

## Mitigation After Evidence

Increase maximum tracked connections:

```bash
sysctl -w net.netfilter.nf_conntrack_max=655360
```

Reduce long-lived established tracking timeout when appropriate:

```bash
sysctl -w net.netfilter.nf_conntrack_tcp_timeout_established=10800
```

Also consider:

- Reducing unnecessary tracked traffic with firewall raw table rules.
- Reusing upstream connections or reducing short-connection churn.
- Scaling NAT or load balancer nodes.

## NAT Timestamp Warning

Do not recommend `tcp_tw_recycle` for NAT/public networks. Timestamp-based recycling can break clients behind NAT because different hosts share one public source IP with different timestamp sequences.

