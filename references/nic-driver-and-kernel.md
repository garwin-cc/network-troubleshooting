# NIC, Driver, and Kernel Resources

Use this reference for RX/TX drops, Ring Buffer overflow, `netdev_max_backlog`, softirq pressure, driver errors, or kernel memory pressure.

## NIC and Driver Statistics

Checks:

```bash
ip -s link show dev <iface>
ethtool <iface>
ethtool -S <iface>
ethtool -g <iface>
```

Look for:

- RX drops or missed errors.
- TX errors.
- Driver-specific queue drops.
- Ring parameters too small for burst traffic.
- Duplex, speed, or link negotiation problems.

## Ring Buffer Pressure

If driver counters show RX drops during bursts, inspect and possibly increase ring sizes:

```bash
ethtool -g <iface>
ethtool -G <iface> rx <value> tx <value>
```

Only tune after correlating drops with traffic bursts and CPU/softirq behavior.

## netdev_max_backlog

`net.core.netdev_max_backlog` is the per-CPU queue used after packets are received from the NIC and before the protocol stack processes them.

When packet arrival rate exceeds protocol stack processing rate, backlog grows and can drop packets.

Checks:

```bash
sysctl net.core.netdev_max_backlog
cat /proc/net/softnet_stat
```

Mitigation after evidence:

```bash
sysctl -w net.core.netdev_max_backlog=2000
```

Also inspect CPU softirq pressure, RSS, RPS/XPS, IRQ affinity, and application CPU saturation.

## Kernel and TCP Memory

Checks:

```bash
dmesg | grep -i -E 'out of memory|tcp_mem|memory'
cat /proc/sys/net/ipv4/tcp_mem
netstat -s | grep -i -E 'buffer|memory|prune'
```

If memory pressure causes drops, tune buffers only after considering application throughput, CPU, and host memory capacity.

## Function-Level Drop Tracing

When standard counters do not point to the drop location, use kernel tracing to find the exact function where packets are freed.

### dropwatch and perf

```bash
# dropwatch: interactive drop location reporter
dropwatch -l kas

# perf: count kfree_skb events (packet drops) system-wide
perf stat -e skb:kfree_skb -a sleep 10

# perf: record stack traces for each drop
perf record -e skb:kfree_skb -ag sleep 10
perf report
```

### eBPF and bpftrace

bpftrace provides a low-overhead way to trace drop locations without rebuilding the kernel. Requires Linux ≥ 4.9 and kernel headers (BTF preferred for ≥ 5.8).

```bash
# Print process name and kernel stack for every packet drop
bpftrace -e 'kprobe:kfree_skb { printf("%s\n", kstack); }'

# Count drops grouped by kernel function
bpftrace -e 'kprobe:kfree_skb { @[kstack(5)] = count(); } interval:s:10 { print(@); clear(@); }'

# bcc toolset: per-function drop summary
/usr/share/bcc/tools/droptrace
```

### TC-level and XDP drops

Traffic control queueing disciplines and XDP programs can drop packets before they reach the socket layer — invisible to netstat but visible here:

```bash
# Check queueing discipline stats and drops
tc -s qdisc show dev <iface>

# XDP drop events via perf
perf stat -e xdp:xdp_exception -a sleep 10

# Cilium / XDP: monitor drop reasons
cilium monitor --type drop
```

If `tc -s qdisc` shows growing `dropped` or `overlimits`, a traffic shaping policy (bandwidth limiter, fq_codel) is the cause rather than the NIC or kernel memory.

