---
name: network-troubleshooting
description: Use when the user has a Linux network problem — including connection timeouts, packet loss, TCP drops, SYN failures, accept queue overflow, conntrack exhaustion, firewall rules, rp_filter issues, MTU/fragmentation, NIC drops, routing failures, NAT problems, port exhaustion, idle connection failures, DNS resolution failures, or container/Kubernetes network issues. Also trigger for casual descriptions like "can't reach the server", "intermittent connection failures", "high latency under load", "docker network not working", or "pods can't talk to each other".
---

# Network Troubleshooting

Diagnose Linux network failures by narrowing the fault domain from observed symptom to root cause: DNS → application socket queues → TCP → IP routing → firewall → conntrack → NIC → kernel resources. Prefer evidence from commands, counters, and packet captures before recommending changes.

## First Step: Classify the Symptom

Ask up to three questions only when the request lacks enough detail:

- Is the symptom timeout, reset, packet loss, high latency, local service unreachable, or intermittent?
- Is the failure seen on the client, server, or both?
- Is the traffic TCP, UDP, ICMP, GRE, NATed, containerized, or load-balanced?

If enough context is present, proceed directly.

## Fault Domain Routing

Load only the references needed for the current case:

- Broad or unclear packet loss, first-step triage: `references/linux-packet-loss-map.md`
- Name resolution failure, DNS timeout, CoreDNS, K8s service names: `references/dns-and-resolution.md`
- TCP timeout, SYN drop, listen queue, TIME_WAIT, PAWS, keepalive, port/fd exhaustion: `references/tcp-queue-and-timeout.md`
- NAT, short connections, large connection count, or conntrack suspicion: `references/conntrack-and-nat.md`
- Route, firewall, ARP/neighbor, rp_filter, MTU, or fragmentation: `references/ip-routing-arp-mtu.md`
- RX/TX drops, Ring Buffer, driver stats, softirq, backlog, kernel memory, or eBPF tracing: `references/nic-driver-and-kernel.md`
- Container, Docker, Kubernetes, pod networking, overlay MTU, kube-proxy, CNI: `references/container-and-k8s.md`
- Command syntax or interpretation tables: `references/tools-and-commands.md`

## Required Output Pattern

For diagnosis requests, structure the answer as:

1. Initial fault domains
2. Immediate checks
3. Commands to run
4. How to interpret results
5. Next branch based on findings

Keep commands read-only unless the user explicitly asks for changes. For tuning, explain the evidence required first and mark changes as temporary or persistent.

## Operating Rules

- Do not tune sysctl parameters before proving the bottleneck.
- Do not assume packet loss is caused by the external network path before checking local queues and kernel drops.
- Do not recommend `tcp_tw_recycle` for NAT, public network, or modern Linux environments.
- For LISTEN sockets, treat `Recv-Q` as current completed connections waiting for `accept()` and `Send-Q` as maximum listen backlog.
- When packet captures are needed, include interface, host/port/protocol filters, duration, and expected evidence.
- Prefer a short diagnostic branch over a huge checklist.

