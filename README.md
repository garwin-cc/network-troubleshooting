# network-troubleshooting

一个用于诊断 Linux 网络故障的 [Claude Code](https://claude.ai/code) Skill。

从观察到的症状出发，沿着故障域逐层缩小范围：DNS → 应用 socket 队列 → TCP → IP 路由 → 防火墙 → conntrack → 网卡 → 内核资源。每一步优先从命令输出、计数器和抓包中取证，在有证据之前不推荐调参。

---

## 覆盖场景

| 参考文件 | 覆盖内容 |
|----------|----------|
| `linux-packet-loss-map.md` | 症状分类、故障域路由、通用排查顺序 |
| `dns-and-resolution.md` | DNS 超时、ndots/search domain 延迟、CoreDNS、UDP→TCP fallback |
| `tcp-queue-and-timeout.md` | SYN drop、accept queue 溢出、TIME_WAIT、PAWS、TCP keepalive、端口/fd 耗尽 |
| `conntrack-and-nat.md` | conntrack 表满、NAT 短连接风暴、NAT timestamp 陷阱 |
| `ip-routing-arp-mtu.md` | 路由不对称、rp_filter、防火墙、ARP/neighbor、MTU、分片 |
| `nic-driver-and-kernel.md` | NIC RX/TX drops、Ring Buffer、softirq、netdev backlog、eBPF/bpftrace 丢包追踪 |
| `container-and-k8s.md` | veth/bridge、overlay MTU、CNI（Flannel/Calico/Cilium）、kube-proxy、Pod 互通 |
| `tools-and-commands.md` | 命令速查表、tcpdump 示例、iperf3 吞吐测试 |

---

## 安装

### 方法一：通过 Claude Code 安装（推荐）

在 Claude Code 中运行：

```
/skill install https://github.com/garwin-cc/network-troubleshooting
```

### 方法二：手动安装

```bash
git clone https://github.com/garwin-cc/network-troubleshooting.git ~/.claude/plugins/network-troubleshooting
```

---

## 使用示例

安装后，在 Claude Code 中直接描述你的网络问题即可触发：

```
服务端偶发 connect timeout，高峰期明显，怎么查？
```

```
NAT 后面大量短连接，偶发访问失败，抓包没看到服务端响应。
```

```
Kubernetes pod 之间访问不通，但直接用 IP 可以 ping 通。
```

```
连接在空闲几分钟后就断了，应用没有主动关闭。
```

```
客户端报 "cannot assign requested address"，connect() 失败。
```

---

## 文件结构

```
network-troubleshooting/
├── SKILL.md                        # Skill 入口：症状分类、故障域路由、输出规范
├── references/
│   ├── linux-packet-loss-map.md
│   ├── dns-and-resolution.md
│   ├── tcp-queue-and-timeout.md
│   ├── conntrack-and-nat.md
│   ├── ip-routing-arp-mtu.md
│   ├── nic-driver-and-kernel.md
│   ├── container-and-k8s.md
│   └── tools-and-commands.md
└── evals/
    └── evals.json                  # 测试用例
```

---

## 贡献

欢迎提交 PR 补充新的故障场景、命令示例、或修正错误。建议在 `evals/evals.json` 中同步添加对应的测试 prompt，方便验证改动效果。

---

## License

MIT © [garwin-cc](https://github.com/garwin-cc)
