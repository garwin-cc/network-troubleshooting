# Tools and Commands

Use this reference when concrete commands or result interpretation are needed.

## Command Table

| Scenario | Command | Inspect | Possible meaning |
|---|---|---|---|
| Listening sockets | `ss -lnt` | `Recv-Q`, `Send-Q` | accept queue pressure or backlog limit |
| Socket details | `ss -ti` | RTT, cwnd, retransmits, keepalive | congestion, retransmission, path quality |
| TCP stats | `netstat -s` | listen overflow, SYN drops, timestamp rejects | TCP queue or PAWS issues |
| Conntrack capacity | `cat /proc/sys/net/netfilter/nf_conntrack_count` | current tracked flows | table pressure |
| Conntrack max | `cat /proc/sys/net/netfilter/nf_conntrack_max` | capacity | capacity planning |
| Conntrack failures | `cat /proc/net/stat/nf_conntrack` | insert/drop counters | CT creation/drop issue |
| Routes | `ip route get <ip>` | egress interface, source IP | route or source selection issue |
| Neighbor | `ip neigh show` | FAILED/STALE/REACHABLE | ARP/neighbor resolution |
| Interface stats | `ip -s link show dev <iface>` | RX/TX drops/errors | interface-level drops |
| Driver stats | `ethtool -S <iface>` | driver-specific drops | NIC/driver/Ring pressure |
| Ring sizes | `ethtool -g <iface>` | RX/TX ring | burst tolerance |
| Backlog | `cat /proc/net/softnet_stat` | dropped column | CPU backlog drops |
| Kernel logs | `dmesg` | SYN flood, conntrack full, OOM | kernel-level evidence |
| Firewall legacy | `iptables -L -n -v` | packet counters | matching drop/accept rules |
| Firewall nft | `nft list ruleset` | rules and counters | matching policy |
| MTU path | `tracepath <ip>` | path MTU | MTU black hole |
| Active probe | `hping3` or `ping` | reachability, RTT, loss | path quality |
| DNS resolution | `dig <hostname>` / `time dig <hostname>` | status, query time | DNS failure or latency |
| Port range | `sysctl net.ipv4.ip_local_port_range` | min/max ephemeral port | port exhaustion risk |
| Socket summary | `ss -s` | TIME-WAIT count | port pressure at a glance |
| FD limits | `cat /proc/<pid>/limits` | open files limit | fd exhaustion |
| Interface throughput | `sar -n DEV 1 5` | rxkB/s, txkB/s | real-time bandwidth per interface |
| TC queue stats | `tc -s qdisc show dev <iface>` | dropped, overlimits | traffic shaping or rate-limit drops |
| eBPF drop trace | `bpftrace -e 'kprobe:kfree_skb { printf("%s\n", kstack); }'` | kernel drop location | precise drop point in kernel |

## Packet Capture Examples

Basic TCP port capture:

```bash
tcpdump -i <iface> -nn 'host <peer-ip> and port <port>' -w issue.pcap
```

GRE traffic:

```bash
tcpdump -i <iface> -nn 'ip[9:1]=47' -w gre.pcap
```

Specific GRE key-like offset example:

```bash
tcpdump -i <iface> 'ip[37:1]=1 and ip[24:4]=75918' -w gre-key.pcap
```

Tips:

- Capture near both endpoints when possible.
- Include a short duration and exact reproduction window.
- Compare whether SYN, SYN-ACK, ACK, data, and retransmits appear on each side.

## Throughput Testing with iperf3

Use iperf3 when the symptom is low bandwidth or high retransmits rather than connection failure.

Server side:
```bash
iperf3 -s -p <port>
```

Client side (30-second test, 4 parallel streams):
```bash
iperf3 -c <server-ip> -p <port> -t 30 -P 4
```

Key output fields:
- **Retransmits**: non-zero indicates packet loss or congestion on the path.
- **Bandwidth far below link speed**: suggests buffer limits, CPU saturation, or NIC throttling.

## Replay and Packet Construction

- `tcpreplay`: replay captured packets in controlled environments.
- `scapy`: construct packets for reproducible probes.
- `ipdecap`: decapsulate tunneled packets when analyzing encapsulation.

