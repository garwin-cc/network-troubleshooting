# TCP Queue and Timeout

Use this reference for TCP connect timeout, SYN drop, accept queue overflow, TIME_WAIT pressure, PAWS timestamp drops, or TCP reordering.

## Listen Queue Semantics

For LISTEN sockets in `ss -lnt`:

- `Recv-Q`: completed TCP handshakes waiting for the application to call `accept()`.
- `Send-Q`: maximum listen backlog, effectively constrained by `min(backlog, net.core.somaxconn)`.

High `Recv-Q` approaching `Send-Q` means the application or worker model may not be accepting fast enough.

## SYN Drops

Likely causes:

- SYN backlog full.
- SYN flood or burst connection storm.
- Firewall drops.
- Conntrack pressure.

Checks:

```bash
ss -lnt
netstat -s | grep -i -E 'listen|syn|overflow|drop'
dmesg | grep -i -E 'syn|listen|overflow'
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_synack_retries
```

Interpretation:

- `SYNs to LISTEN sockets dropped`: SYN queue pressure or policy drops.
- `Possible SYN flooding`: burst or attack pattern; validate with packet capture.
- High SYN retransmits from client: server, path, or return route is not completing handshake.

Common tuning after evidence:

```bash
sysctl -w net.ipv4.tcp_max_syn_backlog=8192
sysctl -w net.ipv4.tcp_syncookies=1
sysctl -w net.ipv4.tcp_synack_retries=3
```

## Accept Queue Overflow

Checks:

```bash
ss -lnt
netstat -s | grep -i -E 'listen|overflow|rejected'
sysctl net.core.somaxconn
```

Interpretation:

- `listen queue of a socket overflowed`: completed connections are not accepted quickly enough.
- `passive connections rejected`: accept queue overflow or policy rejection.

Mitigations after evidence:

- Increase application `listen(backlog)`.
- Increase `net.core.somaxconn`.
- Improve application accept/worker throughput.
- Consider `net.ipv4.tcp_abort_on_overflow=1` only when fast failure is preferred over silent retry.

## TIME_WAIT Pressure

Checks:

```bash
ss -ant state time-wait | wc -l
dmesg | grep -i 'time wait'
sysctl net.ipv4.tcp_max_tw_buckets
sysctl net.ipv4.tcp_tw_reuse
```

Guidance:

- `tcp_tw_reuse` mainly helps clients reuse TIME_WAIT sockets for outbound connections.
- Avoid `tcp_tw_recycle`; it is unsafe with NAT/public networks and removed from modern Linux kernels.
- If `tcp_max_tw_buckets` overflows and memory is sufficient, consider increasing it.

## PAWS Timestamp Drops

Checks:

```bash
netstat -s | grep -i -E 'timestamp|paws|reject'
```

Look for:

- `passive connections rejected because of time stamp`
- `packets rejects in established connections because of timestamp`

NAT and timestamp reuse can trigger false drops. Validate with packet captures before changing timestamp behavior.

## TCP Reordering

Checks:

```bash
ss -ti
netstat -s | grep -i -E 'reorder|retrans|fast retrans'
```

Use packet capture to confirm out-of-order packets and fast retransmits. In multi-path or unstable networks, `net.ipv4.tcp_reordering` can be adjusted only after evidence.

## TCP Keepalive and Idle Connection Failures

Symptom: a long-lived connection (database, message queue, load-balanced backend) appears open on both ends but fails after a period of inactivity. Stateful firewalls and NAT devices silently expire idle connection state before the application detects the failure.

Checks:

```bash
sysctl net.ipv4.tcp_keepalive_time
sysctl net.ipv4.tcp_keepalive_intvl
sysctl net.ipv4.tcp_keepalive_probes

# Confirm keepalive is active on a specific socket and time remaining
ss -ti | grep -A3 <port>
```

Interpretation:

- `tcp_keepalive_time`: seconds idle before the first keepalive probe is sent. Default is 7200 (2 hours).
- `tcp_keepalive_intvl`: interval between probes when no reply is received. Default 75 seconds.
- `tcp_keepalive_probes`: probes without reply before the connection is declared dead. Default 9.

If a firewall or NAT device has an idle timeout shorter than `tcp_keepalive_time`, it will drop the connection's state long before keepalives fire. The peer eventually responds with RST or the connection silently hangs.

Mitigation after evidence:

```bash
# Reduce keepalive idle to beat typical NAT/firewall timeouts (60–300 s is common)
sysctl -w net.ipv4.tcp_keepalive_time=60
sysctl -w net.ipv4.tcp_keepalive_intvl=10
sysctl -w net.ipv4.tcp_keepalive_probes=3
```

Application-level heartbeats (database ping intervals, gRPC keepalive, MQTT keepalive) are preferable when the protocol supports them — they are independent of kernel version and apply per-connection rather than system-wide.

## Port and File Descriptor Exhaustion

Symptom: high-rate short-connection clients fail with `EADDRNOTAVAIL` (cannot assign requested address) or applications log "too many open files". Both indicate resource exhaustion before the packet ever leaves the host.

### Local Port Range

```bash
sysctl net.ipv4.ip_local_port_range    # default: 32768 60999 → ~28K ports
ss -s                                   # summary: TIME-WAIT count
ss -tan state time-wait | wc -l        # count of TIME_WAIT sockets
```

When the number of outbound connections (including TIME_WAIT sockets holding ports) fills the local port range, new `connect()` calls fail immediately.

Mitigation after evidence:

```bash
# Widen the ephemeral port range
sysctl -w net.ipv4.ip_local_port_range="1024 65535"

# Allow TIME_WAIT sockets to be reused for new outbound connections (client-side safe)
sysctl -w net.ipv4.tcp_tw_reuse=1
```

### File Descriptor Limits

```bash
# Per-process fd limit and current usage
cat /proc/<pid>/limits | grep 'open files'
ls /proc/<pid>/fd | wc -l

# System-wide: open / free / max
cat /proc/sys/fs/file-nr
sysctl fs.file-max
```

If open file count approaches the process limit, the application cannot accept new connections or open new sockets.

Mitigation after evidence:

```bash
# Raise limit for the current session
ulimit -n 65536

# Persistent: add to /etc/security/limits.conf
# <user> soft nofile 65536
# <user> hard nofile 65536

# For systemd-managed services, set in the unit file:
# LimitNOFILE=65536
```

