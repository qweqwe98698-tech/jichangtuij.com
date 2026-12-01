---
title: "TUN虚拟网卡驱动冲突解决：WFP过滤平台底层交互机制与驱动死锁、路由黑洞、代理残留系统级急救指南"
description: "从WFP过滤引擎与TUN/TAP驱动内核态交互切入，剖析IRP挂起导致的TUN死锁无法联网、路由表与WFP层错位形成的路由黑洞、WinINET与WinHTTP代理注册表残留三类故障的根因链路。提供Wireshark抓包定位、netsh wfp show state诊断、RFC 8446握手RTT异常判定与注册表精准清理的完整急救清单。"
keywords:
  - "TUN虚拟网卡驱动冲突解决"
  - "WFP网络过滤平台排错"
  - "系统代理注册表残留"
  - "TUN死锁无法联网"
  - "TAP网卡冲突急救"
tags:
  - "客户端"
  - "故障排查"
  - "新手入门"
layout: doc
pageType: article
status: published
author: 机场推荐技术评测组
created: 2026-12-01
updated: 2026-12-01
verified: 2026-12-01
faq:
  - q: "如何快速判断TUN死锁是WFP callout阻塞还是驱动IRP挂起？"
    a: "执行netsh wfp show state导出XML，检索<callout>节点下activeClassifyCount，若持续大于0且不回落，判定为WFP callout阻塞；同时用pktmon count或Get-NetAdapterStatistics观察TUN接口，若Tx丢弃递增而Rx为零且IRP队列未清空，判定为驱动层IRP挂起。两者常并发，优先用netsh wfp delete filter移除可疑callout后重启TUN驱动。"
  - q: "TUN卸载后路由表残留0.0.0.0/0导致无法上网，如何精准清理而不误删物理网卡路由？"
    a: "先用Get-NetRoute -DestinationPrefix 0.0.0.0/0 | Format-Table ifIndex,NextHop,RouteMetric,InterfaceAlias定位NextHop为TUN网关（如10.0.0.1或198.18.0.1）的条目，用route delete 0.0.0.0 mask 0.0.0.0 <tun_gw> if <ifIndex>精确删除；随后Get-NetIPInterface检查物理网卡InterfaceMetric是否被抬高，必要时Set-NetIPInterface -InterfaceIndex <物理ifIndex> -InterfaceMetric 25恢复默认优先级。"
  - q: "代理注册表残留如何与WFP规则叠加导致浏览器能上网但系统更新失败？"
    a: "浏览器走WinINET读取HKCU Internet Settings的ProxyServer，系统更新走WinHTTP读取HKLM Connections键值。若仅清理了HKCU而HKLM仍指向失效TUN端口，WinHTTP请求在CONNECT阶段RST。用netsh winhttp show proxy确认，执行netsh winhttp reset proxy清除；再用reg query检查HKCU下ProxyEnable与AutoConfigURL，置0并删除AutoConfigURL，重启WinHttpAutoProxySvc服务。"
  - q: "Wireshark如何区分TUN死锁丢包与物理链路丢包？"
    a: "在物理网卡与TUN接口同时抓包：物理网卡可见出站SYN但TUN接口无对应入站帧，说明报文在WFP/NDIS层被丢弃（死锁或filter阻断）；若TUN接口有入站帧但无出站SYN-ACK，说明TUN驱动未上送协议栈。结合tcp.analysis.retransmission与RTO退避时间（1s、2s、4s）判定丢包发生在本地协议栈而非远端。"
  - q: "QUIC流量在TUN代理下完全不通，但TCP正常，排查方向是什么？"
    a: "WFP的Stream层无法解析QUIC加密载荷，仅Datagram层五元组过滤生效。检查TUN驱动是否对UDP 443做了丢弃策略，用Wireshark过滤udp.port==443 && quic观察Initial包（长头类型0x00）是否有去无回。若代理软件仅实现TCP转发而未处理UDP，需在应用层禁用QUIC（浏览器策略或防火墙阻断UDP 443）强制回落TCP，或启用TUN的UDP转发模式。"
---

# TUN虚拟网卡驱动冲突解决：WFP过滤平台底层交互机制与驱动死锁、路由黑洞、代理残留系统级急救指南

::: tip 💡 核心结论与技术要点（Executive Summary）
TUN虚拟网卡驱动冲突的本质是WFP callout与NDIS miniport之间的IRP完成顺序失配。优先用netsh wfp show state确认callout挂起数，配合pktmon或Wireshark比对TUN接口入站帧与WFP ALE层事件；路由黑洞以Get-NetRoute与tracert -d交叉验证；代理残留清理HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings下ProxyEnable与ProxyServer键值，并重置WinHTTP代理。
:::

## 一、WFP与TUN/TAP驱动的内核态交互架构与RFC协议栈定位

### 1.1 WFP分层过滤引擎与TUN miniport的IRP数据通路

Windows Filtering Platform（WFP）从Vista时代起就是Windows网络栈的强制过滤骨架，它不是一个驱动，而是一套由`fwpkclnt.sys`、`tcpip.sys`、`ndis.sys`共同承载的分层拦截框架。整个平台在内核态以“层（Layer）”为单位暴露拦截点，每个层对应协议栈上的一个确定位置：`FWPS_LAYER_INBOUND_IPPACKET_V4`在IP包刚进入主机、尚未做路由决策时触发；`FWPS_LAYER_ALE_AUTH_CONNECT_V4`在连接建立前做授权判定；`FWPS_LAYER_STREAM_V4`则在TCP流重组之后、把字节流交给socket之前触发。TUN驱动要做的，是把自己的数据通路挂到这条链路的某个环节上，让内核的过滤决策与用户态代理的转发逻辑对齐。

WFP的扩展机制是`WFP_CALLOUT`注册。一个callout驱动在`DriverEntry`阶段调用`FwpmEngineOpen0`拿到引擎句柄，再调用`FwpmCalloutAdd0`把`FWPS_CALLOUT0`结构体注册进指定层。这个结构体里最关键的是三个回调：`classifyFn`、`notifyFn`、`flowDeleteFn`。`classifyFn`是数据面回调，每来一个包（或在流层每来一段数据）就被调用一次，它必须在极短时间内返回`FWP_ACTION_PERMIT`、`FWP_ACTION_BLOCK`或`FWP_ACTION_CALLOUT_TERMINATING`之类的裁决。这里有一个所有写过WFP callout的人都踩过的坑：`classifyFn`在`IRQL == DISPATCH_LEVEL`（值为2）下执行。这个IRQL级别意味着回调里不能访问分页内存、不能调用`KeWaitForSingleObject`做阻塞等待、不能触碰任何可能触发页错误的用户态缓冲区。很多TUN驱动在调试期顺手在classify里加一句`DbgPrint`或者查询一个非分页的链表，跑得通；一旦换成`ExAllocatePoolWithTag`（非`NonPagedPoolNx`）或者调用`FwpsFlowRemoveContext0`之外的同步原语，立刻蓝屏`IRQL_NOT_LESS_OR_EQUAL`。实战里判断一个WFP callout是否写崩了，第一件事就是看`!irql`和`!analyze -v`里报的IRQL与调用栈是否落在`fwpkclnt!FwpsClassify`路径上。

TUN驱动侧走的是NDIS 6.x miniport模型。它向NDIS注册一个微型端口适配器，声明自己是一个无物理介质的虚拟网卡，`SendNetBufferListsHandler`和`ReturnNetBufferListsHandler`是它和协议栈之间的收发入口。数据流向可以这样理解：当用户态代理（比如sing-box的tun inbound）通过`DeviceIoControl`把一段IP包写进TUN设备，TUN驱动把它封装成`NET_BUFFER_LIST`，调用`NdisMIndicateReceiveNetBufferLists`向上层指示“收到一个包”。这个指示会先经过NDIS的过滤驱动链，再进入`tcpip.sys`的接收路径，而在进入IP层之前，WFP的`FWPS_LAYER_INBOUND_IPPACKET_V4`层正好卡在这个位置，callout的`classifyFn`被调用，对这个从TUN注入的包做一次裁决。反过来，主机发出、目标被路由到TUN网卡的包，走`tcpip.sys`→NDIS→`SendNetBufferListsHandler`，TUN驱动把`NET_BUFFER_LIST`里的数据拷贝到用户态环形缓冲区，代理进程读走后再通过真实物理网卡发出。这条通路上，WFP的`FWPS_LAYER_OUTBOUND_IPPACKET_V4`在包离开IP层、进入NDIS之前触发，是出站方向的拦截点。

下面这张图把一次“代理进程经TUN注入、被WFP inbound层拦截”的帧交互顺序画清楚：

```mermaid
sequenceDiagram
    participant Proxy as 用户态代理进程
    participant TUN as TUN Miniport Driver
    participant NDIS as NDIS 6.x
    participant WFP as WFP (fwpkclnt.sys)
    participant TCPIP as tcpip.sys
    participant NIC as 物理网卡

    Proxy->>TUN: DeviceIoControl(WRITE) 写入IP包
    TUN->>TUN: 构造NET_BUFFER_LIST
    TUN->>NDIS: NdisMIndicateReceiveNetBufferLists
    NDIS->>WFP: FWPS_LAYER_INBOUND_IPPACKET_V4
    WFP->>WFP: classifyFn @ IRQL DISPATCH_LEVEL
    alt 裁决 PERMIT
        WFP->>TCPIP: 包进入IP层/传输层
        TCPIP->>Proxy: 经socket交付（若目标为本机）
    else 裁决 BLOCK
        WFP-->>TUN: 丢弃，包不向上层指示
    end
    Note over TCPIP,NIC: 出站方向：TCPIP -> FWPS_LAYER_OUTBOUND_IPPACKET_V4 -> NDIS -> SendNetBufferListsHandler(TUN) 或物理NIC
```

这里有一个容易被忽略的细节：`NdisMIndicateReceiveNetBufferLists`指示上来的包，在WFP inbound IP packet层看到的源地址是TUN网卡的对端网关地址（比如`198.18.0.1`或`172.19.0.1`），而不是原始公网源IP。代理软件在TUN内部做了一层NAT或者叫“用户态路由”，WFP层看到的是这层封装之后的三层头。排障时如果发现WFP事件里源地址全是`198.18.0.x`，不要以为抓错了，这正是TUN注入路径的正常表现。

### 1.2 TUN与TAP在协议栈中的位置：从NDIS 6.x到RFC 8999 QUIC不可见性

TUN和TAP虽然常被并称，但在WFP眼里是两个完全不同的可见性世界。TAP工作在二层，它的miniport向上指示的是完整的以太网帧，包含14字节以太头（目的MAC、源MAC、以太类型）。这意味着WFP在`FWPS_LAYER_INBOUND_MAC_FRAME_ETHERNET`这类二层层上能直接观测到以太类型字段（`0x0800`表示IPv4、`0x0806`表示ARP、`0x86DD`表示IPv6），ARP请求和应答在TAP模式下是WFP可见的独立帧。TUN工作在三层，它向上指示的`NET_BUFFER_LIST`里第一个字节就是IP头，没有以太头，WFP在二层MAC层上根本看不到它，只能在`FWPS_LAYER_INBOUND_IPPACKET_V4`及以上的IP层拦截。这个差异直接决定了代理软件的规则匹配行为：TAP模式下的WFP规则可以基于以太类型做分流，TUN模式下所有规则必须下沉到IP五元组。

把两者放在一张对比表里更清楚：

| 维度 | TAP（二层） | TUN（三层） | WFP可见层 | 典型代理场景 |
|---|---|---|---|---|
| 指示帧格式 | 完整以太网帧（含14B eth header） | 裸IP包（无eth header） | TAP: MAC层+IP层；TUN: 仅IP层 | TAP用于桥接/透明代理，TUN用于路由模式 |
| WFP可观测字段 | 目的/源MAC、以太类型（0x0800/0x0806/0x86DD） | 仅IP头（版本、协议号、五元组） | `FWPS_LAYER_INBOUND_MAC_FRAME_ETHERNET` vs `FWPS_LAYER_INBOUND_IPPACKET_V4` | TAP可拦ARP，TUN不能 |
| ARP可见性 | 可见，独立帧 | 不可见（TUN不承载ARP） | MAC层 | TAP下WFP可做ARP级过滤 |
| 路由决策位置 | 桥接，二层转发 | IP层路由表决定是否进TUN | IP层 | TUN依赖`route add`把目标网段指向tun网关 |
| MTU影响 | 以太网MTU 1500，含头开销 | IP MTU，通常1420~1500 | NDIS miniport MTU属性 | TUN常设1420避免分片 |
| QUIC可见性 | 仅见UDP 443五元组 | 仅见UDP 443五元组 | Datagram层 | 两者都无法解密QUIC载荷 |

说到QUIC，这是WFP规则失效的重灾区。RFC 9000定义的QUIC把传输层握手、TLS 1.3、流复用全部塞进UDP载荷里，端口通常是443。WFP的`FWPS_LAYER_STREAM_V4`层是为TCP流重组设计的，它依赖TCP的序列号和流状态机来拼出字节流；QUIC跑在UDP上，根本没有TCP流的概念，WFP的Stream层对QUIC流量完全不触发。退一步到`FWPS_LAYER_DATAGRAM_DATA_V4`层，WFP能看到UDP五元组（源IP、目的IP、源端口、目的端口、协议号），但再往里的QUIC长头（Long Header，首字节高位置1，包类型0x00表示Initial）、连接ID、加密的TLS握手，WFP一概解析不了。RFC 8999定义的QUIC版本无关属性更是把版本协商也加密进载荷，连版本号都不在明文里。这就解释了一个经典现象：某代理软件的WFP规则写了“拦截所有到443的TCP”，QUIC流量照样穿透，因为规则匹配的是TCP协议号6，而QUIC是UDP协议号17，五元组里协议字段就对不上。要拦QUIC，规则必须显式写`udp.port == 443`，而且只能做到五元组级别的粗过滤，无法做域名或SNI级别的精细分流——SNI在QUIC的ClientHello里是加密的，WFP看不到。

实战抓包验证时，在TUN接口上观察QUIC Initial包，Wireshark过滤表达式这样写：

```
ip.addr == 198.18.0.1 && udp.port == 443
```

进一步只看QUIC长头Initial包（首字节包类型0x00，即`udp[8] & 0xf0 == 0xc0`且低4位为0x00的长头形式），可以加显示过滤：

```
ip.addr == 198.18.0.1 && udp.port == 443 && quic.long.packet_type == 0
```

把Wireshark抓到的包时间戳和WFP ALE层事件日志（用`netsh wfp show state`导出或者ETW的`Microsoft-Windows-WFP` provider）做对比，会发现一个稳定的偏差：WFP `FWPS_LAYER_ALE_AUTH_CONNECT_V4`事件的时间戳比TUN接口抓到的QUIC Initial包早几十到几百微秒。原因在于ALE层在连接发起时（UDP的“连接”是伪连接，靠flow上下文）就触发裁决，而TUN接口抓包是在包已经被注入、经过NDIS指示之后才被捕获，中间隔着一次内核到用户态的环形缓冲区拷贝。这个偏差量级在排障时很有用：如果ALE事件有记录但TUN接口没抓到包，说明包在WFP层就被BLOCK了，根本没走到TUN注入；如果TUN抓到了包但ALE没事件，说明这条流量绕过了WFP的ALE层（比如走了`FWPS_LAYER_INBOUND_IPPACKET_V4`直接注入的路径），代理软件的规则链存在缺口。这个时间戳对齐技巧，是判断“规则到底在哪一层生效”的硬手段，比翻文档猜层号靠谱得多。

---

## 二、TUN死锁无法联网的根因链路：IRP挂起、自旋锁与WFP callout重入

TUN 驱动把“网络断了”这件事伪装得很好。用户看到的现象是浏览器转圈、SSH 卡在 banner 交换、ping 网关超时，第一反应永远是“链路挂了”“机场炸了”“DNS 错了”。真正把机器从这种误判里拉回来的，是你打开 WFP 状态一看，`activeClassifyCount` 挂在那儿一直不归零。这一节把这条死锁链路从 IRP 挂起一路拆到 TLS 握手 RTT 异常，讲清楚它是怎么形成的、怎么在早期识别、怎么在急救现场动手。

### 2.1 死锁三要素：IRP pending、classifyFn 阻塞、NDIS 自旋锁持有

TUN 驱动（Wintun、Tap-windows6、以及各类自研 NDIS 6.x 虚拟微型端口）在发送路径上的核心是 `MiniportSendNetBufferLists` 或 `DispatchWrite`。上层协议栈（tcpip.sys）把 NBL（NET_BUFFER_LIST）交下来，驱动如果不能在当前 IRQL 下同步完成，就必须把 IRP 标记为 `STATUS_PENDING` 并返回，等硬件/用户态完成后再 `IoCompleteRequest`。这一步本身完全合法，问题出在“什么时候完成”。

WFP 的 callout 在 `FWPM_LAYER_ALE_AUTH_CONNECT_V4` / `FWPM_LAYER_STREAM_V4` / `FWPM_LAYER_OUTBOUND_TRANSPORT_V4` 这些层上注册 `classifyFn`。一个写得不好的代理型 callout（典型是某些旧版 Clash for Windows 的 WFP 分流组件、部分企业 VPN 客户端）会在 `classifyFn` 内部做同步决策——它需要查路由表、查规则库、甚至调用 `FwpsInjectNetworkSendAsync` 把包重注入到另一个接口。`classifyFn` 运行在 `DISPATCH_LEVEL`，此时它已经持有 WFP 内部的 classify 锁，而 `FwpsInjectNetworkSendAsync` 的重注入路径最终会重新进入同一接口的发送路径，回到 TUN 驱动的 `DispatchWrite`。TUN 驱动这时在等 callout 返回（因为它自己也被 WFP 的 outbound 层拦着），callout 在等注入完成，注入在等 TUN 驱动的 IRP 完成——三角闭环。

再叠上 NDIS 自旋锁这一层：微型端口在 `MiniportSendNetBufferLists` 里如果持有 `MiniportAdapterContext` 相关的自旋锁去操作发送队列，而 callout 的重入路径试图在同一 CPU 上获取同一把锁，`DISPATCH_LEVEL` 下自旋锁不可抢占、不可睡眠，直接就是硬死锁。表现是某个 CPU 核心 100% 忙等（`KeStallExecutionProcessor` 式的 spin），`!analyze -v` 在 dump 里能看到 `nt!KiSpinlockSpin` 或 `ndis!ndisAcquireSpinLock` 的栈。

```mermaid
flowchart TD
    A[tcpip.sys 下发 NBL] --> B[TUN 驱动 DispatchWrite]
    B --> C{能否同步完成?}
    C -->|否| D[IRP 标记 STATUS_PENDING]
    D --> E[WFP OUTBOUND classifyFn 被调用]
    E --> F[callout 查规则/路由]
    F --> G[FwpsInjectNetworkSendAsync 重注入]
    G --> H[重注入回到 TUN 发送路径]
    H --> I[尝试获取 NDIS 自旋锁]
    I --> J{锁被谁持有?}
    J -->|被 B 持有| K[自旋等待 DISPATCH_LEVEL]
    K --> L[callout 无法返回]
    L --> M[IRP 永不完成]
    M --> N[Tx 队列堆积 / 上层超时]
    N --> O[用户态表现为断网]
    E -.->|classifyFn 阻塞| L
```

这条链路的关键在于：环上每一方都在“合法地等待”，没有一方主动报错，所以系统不会蓝屏，只会静默地不转发包。这就是为什么它比 BSOD 更难查。

### 2.2 判定指标：activeClassifyCount 与 pktmon 的 Tx/Rx 不对称

现场第一步不是抓包，是看 WFP 内部计数。管理员权限下：

```cmd
netsh wfp show state file=wfp_state.xml
```

打开 XML，搜 `activeClassifyCount`。正常空闲时该值应快速回落到 0；如果某个 callout（尤其是 `FWPM_CALLOUT_*` 里名字带代理厂商前缀的）的 `activeClassifyCount` 持续非零且随流量增长不回落，基本可以钉死“classifyFn 里阻塞了”。同时看 `netsh wfp show filters` 里该 filter 的 `numClassifyCalls` 与 `numClassifyPermits` 的差值是否只增不减。

第二步用 pktmon 确认 Tx/Rx 不对称：

```cmd
pktmon filter remove
pktmon filter add -i "TUN" -t tcp
pktmon start --etw -m real-time
:: 另开窗口制造流量后
pktmon stop
pktmon count -i "TUN" -t tcp
```

健康状态下 TUN 接口的 Tx（从系统视角是驱动发送）与 Rx（驱动上送）应大致对称。死锁时的典型指纹是：Tx 丢弃计数（`Dropped` / `TxDrops`）持续递增，Rx 计数为零或极低。因为 IRP 卡在 pending，NBL 进不了硬件队列，pktmon 在 miniport 层看到的就是“发出去了但没下文”。

第三步看 TCP 握手，用 Wireshark 抓 TUN 接口：

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.analysis.retransmission
tcp.analysis.fast_retransmission
```

两种指纹要分清：SYN 发出后完全没有 SYN-ACK，说明出站包在 WFP 层就被吞了（classifyFn 阻塞在 outbound）；SYN-ACK 到达了但 TUN 侧没上送、客户端重传 SYN，说明入站路径的 IRP 完成回调没被触发（inbound callout 重入或 TUN Rx 路径死锁）。前者对应 `FWPM_LAYER_OUTBOUND_TRANSPORT_V4`，后者对应 `FWPM_LAYER_INBOUND_TRANSPORT_V4` 或 `ALE_AUTH_RECV_ACCEPT`。

### 2.3 TLS 1.3 握手 RTT 异常作为死锁早期信号

比 ping 超时更早暴露问题的是 TLS 1.3 握手。RFC 8446 的 1-RTT 握手里，客户端发 ClientHello 后，正常情况下一个 RTT 内就能收到 ServerHello。如果 WFP 层开始间歇性吞包（还没到完全死锁），你会看到 ClientHello 重传。Wireshark 里过滤：

```text
tls.handshake.type == 1 && tcp.analysis.retransmission
```

判定阈值：初始 RTO 默认 1s，指数退避到 2s、4s。若 ClientHello 之后 ServerHello 延迟超过 3 个 RTO（即累计约 7s 还没到），且链路上行 RTT 本身正常（用 `ping` 对同网段网关验证），判定为 WFP 层丢包而非链路故障。这个判据的价值在于：链路故障通常伴随 ICMP 不可达或路由收敛，而 WFP 丢包是“TCP 层重传、ICMP 却通”的分裂现象——`ping` 走的是 `FWPM_LAYER_ICMP_ERROR` 附近路径，可能绕开了出问题的 callout 层。

关于 0-RTT 降级：如果服务端支持 TLS 1.3 early data，客户端在重连时会尝试 0-RTT。WFP 死锁早期，0-RTT 的 ClientHello（带 `early_data` 扩展）往往第一个被吞，客户端回退到完整 1-RTT 握手，再吞，再退避。Wireshark 里看 `tls.handshake.extensions.early_data` 出现后又消失、会话复用（`tls.handshake.type == 2` 的 session ticket 复用失败），是 WFP 层不稳定的旁证。

### 2.4 Windows 与 Linux 的参数对照

Windows 侧没有 `net.ipv4.tcp_syn_retries` 的直接等价物，最接近的是全局 TCP 参数：

```cmd
:: 查看当前全局参数
netsh int tcp show global

:: 调整初始 RTO 相关（Windows 无直接 RTO 参数，靠 RSS/自动调优间接影响）
netsh int tcp set global autotuninglevel=normal
netsh int tcp set global rss=enabled
netsh int tcp set global ecncapability=disabled
```

Linux 侧对照：

```bash
# SYN 重传次数，默认 6（约 127s 放弃），死锁排查时临时降到 2 加快暴露
sysctl -w net.ipv4.tcp_syn_retries=2
# SYN-ACK 重传
sysctl -w net.ipv4.tcp_synack_retries=2
# 初始 RTO 下限，默认 200ms
sysctl -w net.ipv4.tcp_rto_min_us=200000
# 观察重传统计
nstat -az TcpRetransSegs TcpExtTCPTimeouts
```

排查 WFP 死锁时把 `tcp_syn_retries` 降到 2，是为了让“连不上”在 3 秒内暴露而不是拖 2 分钟，缩短现场复现窗口。

### 2.5 急救步骤

按风险从低到高：

第一步，降低 WFP 事件开销，先确认是不是 netevents 风暴放大了 classify 阻塞：

```cmd
netsh wfp set options netevents=off
```

这一步可逆，重启后恢复，适合先止血观察。

第二步，定位并临时禁用可疑 callout。先列出：

```cmd
netsh wfp show callouts
```

找到名字带代理/VPN 厂商前缀、且 `activeClassifyCount` 非零的那条，记下其 `calloutId`，然后删对应 filter：

```cmd
netsh wfp show filters
netsh wfp delete filter <filterId>
```

注意 `delete filter` 删的是 filter 不是 callout，callout 本身由驱动注册，驱动不卸载它还在。删 filter 能让流量绕过该 callout 层，是现场最快的“摘钩子”手段。

第三步，重启 TUN 驱动前必须确认 IRP 队列清空，否则 `devcon restart` 会在 pending IRP 上挂住：

```cmd
devcon status "ROOT\NET\0000"
devcon restart "ROOT\NET\0000"
```

`devcon restart` 之前用 `pktmon count` 确认 Tx 计数不再增长、`netsh wfp show state` 里 `activeClassifyCount` 已回落，再执行。若 restart 卡住超过 30s，说明还有 IRP 未完成，直接 `devcon disable` 再 `enable`，或者走 `pnputil /restart-device`。

第四步，抓包留证。在摘钩子前后各抓一段：

```bash
# Windows 侧用 pktmon 转 pcapng
pktmon start --etw -f capture.etl
pktmon stop
pktmon etl2pcap capture.etl -o capture.pcapng
```

Linux 侧对照：

```bash
tcpdump -i tun0 -nn -s 0 -w tun_deadlock.pcap 'tcp port 443 and (tcp[tcpflags] & tcp-syn != 0)'
```

把 `tcp.analysis.retransmission` 的时间戳和 `netsh wfp show state` 的采样时间对齐，能画出“classify 阻塞开始 → 首个 SYN 重传”的时间线，这是写事故报告和向驱动厂商提 issue 的硬证据。

整条链路记住一句话：TUN 的 IRP 在等 callout，callout 在等注入，注入在等 IRP，NDIS 自旋锁让这个环在 DISPATCH_LEVEL 上锁死。识别它靠 `activeClassifyCount` 不归零加 pktmon 的 Tx/Rx 不对称，早期信号是 TLS 1.3 ClientHello 超过 3 个 RTO 的重传，急救靠删 filter 摘钩子、关 netevents 降噪、确认 IRP 清空后再 restart 驱动。

---

## 三、路由黑洞的构造与识别：TUN默认路由、多宿主选路与WFP重定向错位

### 3.1 TUN接口Metric与0.0.0.0/0注入：一场静默的选路政变

TUN驱动装完，系统里凭空多出一块虚拟网卡，这件事本身不稀奇。真正决定流量走向的，是安装器往路由表里塞了什么。绝大多数TUN客户端（Clash、Sing-box、WireGuard、OpenVPN的tun模式）在初始化阶段会做两件事：一是创建TUN接口并配置一个点对点网关地址（常见如198.18.0.1、10.0.0.1、172.19.0.1），二是向IPv4路由表注入一条 `0.0.0.0/0` 的默认路由，下一跳指向这个TUN网关。

问题出在Metric上。Windows的接口Metric默认是自动计算的，公式大致基于链路速度：`InterfaceMetric = 基数 + (链路速度倒数项)`。物理千兆网卡自动算出来的InterfaceMetric通常在25左右，Wi-Fi在35~50之间，而TUN接口因为NDIS层上报的链路速度往往是伪造的高值（有的驱动直接报100Gbps，有的报0），自动Metric可能低到5甚至被强制设为1。于是路由表里出现两条默认路由：

```
DestinationPrefix  NextHop        InterfaceIndex  RouteMetric  InterfaceMetric
0.0.0.0/0          192.168.1.1    12              0            25      (物理网卡)
0.0.0.0/0          198.18.0.1     27              0            1       (TUN)
```

Windows选路时先比较RouteMetric，再比较InterfaceMetric，TUN以绝对优势胜出。全流量劫持就此完成——所有出站报文的第一跳都指向TUN网关。这不是bug，是设计意图，代理软件要的就是这个效果。

真正的坑在于卸载不干净。TUN进程被强杀、驱动崩溃、或者客户端异常退出，TUN接口句柄失效，但那条 `0.0.0.0/0` 路由还挂在路由表里。此时系统仍然把报文往一个不存在的下一跳送，NDIS层找不到可用的miniport，报文被静默丢弃。用户看到的现象是：网卡灯亮着，ping网关通，但ping 8.8.8.8超时，浏览器转圈，没有任何报错弹窗。这就是路由黑洞的经典形态。

诊断第一步，看默认路由有几条、Metric各是多少：

```powershell
# 列出所有默认路由，按RouteMetric排序，重点看NextHop和InterfaceIndex
Get-NetRoute -DestinationPrefix 0.0.0.0/0 | Sort-Object RouteMetric | Format-Table -AutoSize

# 交叉验证接口状态：TUN接口是否还是Up，InterfaceMetric是否异常低
Get-NetIPInterface -AddressFamily IPv4 | Sort-Object InterfaceMetric | Format-Table ifIndex, InterfaceAlias, InterfaceMetric, ConnectionState, NlMtu
```

这里有个细节值得盯：如果TUN接口的 `ConnectionState` 显示 `Disconnected` 但路由还在，基本可以坐实黑洞。另一种情况是接口被删了、ifIndex复用给了别的网卡，路由表里残留的NextHop指向一个已经不存在的网关地址，`Get-NetRoute` 能看到，`route print` 也能看到，但 `arp -a` 里查不到对应条目。

### 3.2 首跳验证：tracert的沉默证词

确认黑洞最快的动作是tracert。正常代理链路下，首跳是TUN网关，第二跳开始是代理出口的公网地址。黑洞状态下，首跳有回应（TUN驱动还在响应ARP/ICMP，或者网关地址是本地虚拟地址直接由驱动应答），第二跳开始全部星号：

```
tracert -d -h 5 8.8.8.8

  1     1 ms     1 ms     1 ms  198.18.0.1
  2     *        *        *     请求超时。
  3     *        *        *     请求超时。
```

首跳通、后续全丢，这是TUN侧收包后没有能力转发出去的典型特征。对比另一种故障——物理网卡路由被删、TUN路由也没了——首跳就会直接超时，连198.18.0.1都ping不通。两种现象的区分点就在第一跳。

更狠的验证手段是抓包。在物理网卡上抓出站ICMP，同时在TUN接口上抓入站：

```powershell
# 物理网卡侧：能看到Echo Request出站帧，目的MAC是物理网关
pktmon start --capture --comp nics --pkt-size 128 -f C:\caps\phys.etl

# TUN侧：正常应有对应的入站帧；黑洞时TUN侧零入站
# 若用Wireshark，过滤表达式：
# 物理网卡：icmp && ip.dst == 8.8.8.8
# TUN接口：icmp && ip.src == <本机TUN地址>
```

物理侧见出站、TUN侧无入站，说明报文在NDIS的miniport边界就被丢了，根本没进TUN驱动的接收路径。这时候去查TUN驱动的设备状态（设备管理器里看有没有黄色感叹号、`Get-PnpDevice` 看Status）比在路由表上反复折腾更有意义。

### 3.3 WFP IPFORWARD层重定向：比路由表更早出手的策略路由

路由表不是唯一的决策者。Windows Filtering Platform在 `FWPS_LAYER_IPFORWARD_V4` 层挂的callout，效果等价于Cisco/Juniper上的PBR（策略路由）——它在路由查找之前或并行介入，直接把报文重定向到指定接口。代理软件的WFP分流模块（Clash的TUN模式、Sing-box的auto-route、Surge的增强模式）大量使用这一层做按进程、按目标IP的分流。

把WFP重定向和BGP选路做个类比，能看清优先级关系：

| 维度 | BGP选路 | Windows WFP IPFORWARD | 路由表查找 |
|------|---------|----------------------|-----------|
| 决策层级 | 控制平面，先于转发 | 数据平面，先于/并行于路由查找 | 数据平面，FIB查表 |
| 优先级手段 | Weight、LocalPref、AS-Path、MED | callout的filter权重、子层优先级 | RouteMetric、InterfaceMetric |
| 重定向能力 | 改NextHop、改出接口 | 直接指定出接口索引、改写目的地址 | 只能按FIB选下一跳 |
| 失效后果 | 路由撤销后收敛 | filter残留指向失效接口句柄，静默丢包 | 路由残留形成黑洞，ICMP不可达 |
| 观测手段 | show ip bgp | netsh wfp show filters | route print / Get-NetRoute |

关键点在于：WFP的IPFORWARD层callout一旦命中，报文被重定向到callout指定的接口，路由表的选路结果被绕过。如果callout里缓存的接口句柄（对应某个ifIndex）在TUN进程崩溃后失效，WFP不会自动清理这条filter，报文被交给一个已销毁的NDIS miniport，在 `NdisSendNetBufferLists` 阶段返回失败，WFP层不做回退、不生成ICMP，直接丢弃。这就是“WFP重定向错位”——路由表看起来正常（或者看起来指向TUN），WFP却把包送去了一个死接口。

排查WFP层的残留filter：

```powershell
# 导出所有WFP filter，重点看IPFORWARD层、Action为Redirect/Block的条目
netsh wfp show filters file=C:\caps\wfp_filters.xml
# 打开XML后搜索 LayerKey="FWPS_LAYER_IPFORWARD_V4"
# 关注 filterId、weight、以及 calloutKey 对应的 provider

# 查当前WFP会话与sublayer
netsh wfp show state file=C:\caps\wfp_state.xml

# 删除孤立filter（filterId从上面XML里取，确认provider已不存在再删）
netsh wfp delete filter filterid=<id>
```

删除前务必确认filter的provider归属。代理软件正常退出时会注销自己的provider并连带清filter；异常崩溃时provider残留，filter变成孤儿。用 `netsh wfp show providers` 对照providerKey，找不到对应进程的，就是可删对象。

### 3.4 黑洞对QUIC流量的特殊杀伤：没有RST的超时

TCP流量撞上黑洞，表现是SYN重传、最终连接超时，应用层能感知到“连不上”。UDP上的QUIC更隐蔽。QUIC（RFC 9000/9001，版本协商机制在RFC 9368及后续草案中演进，工程上常把版本协商与黑洞检测放在一起讨论）没有内核级重传，可靠性由用户态实现，丢包恢复依赖PTO（Probe Timeout）。黑洞丢的是全部出站包，PTO会指数退避重发，客户端表现为连接挂起数十秒后报 `QUIC handshake timeout` 或 `connection timed out`，而不是收到RST或ICMP端口不可达。

这在抓包上很好认：

```bash
# 物理网卡抓UDP 443，能看到Initial包反复重发，间隔按PTO退避
tcpdump -i eth0 -nn 'udp port 443 and host 142.250.x.x' -w quic_blackhole.pcap
# 分析：同一DCID的Initial包出现多次，时间间隔 1s/2s/4s/8s 递增
# TUN侧无任何对应入站，确认黑洞而非对端不回
```

应用层做QUIC健康检查时，PTO超时阈值要设得比TCP connect timeout更保守，否则用户感知就是“网页一直转圈然后报错”。代理软件如果对UDP走TUN、对TCP走系统代理，黑洞状态下会出现“TCP通、QUIC全挂”的割裂现象，容易被误判为QUIC被墙。

### 3.5 急救流程：清路由、复位Metric、清WFP孤儿filter

确认黑洞后的处置顺序有讲究，先清WFP还是先清路由，取决于现场。稳妥的做法是先断WFP重定向，再清路由，最后复位接口Metric，避免清理过程中流量在两条失效路径间反复横跳。

```powershell
# 第一步：定位并删除TUN的默认路由（网关地址以实际为准）
route delete 0.0.0.0 mask 0.0.0.0 198.18.0.1

# 第二步：若TUN接口仍在但Metric异常，复位为自动计算
Set-NetIPInterface -InterfaceAlias "Clash" -AddressFamily IPv4 -InterfaceMetric 0
# 或直接禁用再启用接口，触发Metric重算
Disable-NetAdapter -Name "Clash" -Confirm:$false
Enable-NetAdapter -Name "Clash" -Confirm:$false

# 第三步：清理WFP IPFORWARD层孤儿filter（filterId从wfp_filters.xml取）
netsh wfp show filters file=C:\caps\wfp_filters.xml
netsh wfp delete filter filterid=xxxxx

# 第四步：验证恢复
Get-NetRoute -DestinationPrefix 0.0.0.0/0 | Sort-Object RouteMetric
tracert -d -h 3 8.8.8.8
```

如果TUN接口已经彻底消失、路由表里却还挂着指向它的条目，`route delete` 可能报“找不到元素”，此时用 `Get-NetRoute` 拿到ifIndex，配合 `Remove-NetRoute -InterfaceIndex <idx> -DestinationPrefix 0.0.0.0/0 -Confirm:$false` 强制清理。清理完跑一遍 `Get-NetIPInterface` 确认物理网卡的Metric回到了正常区间，再用 `netsh wfp show state` 确认没有残留的IPFORWARD重定向，黑洞才算真正堵上。

这套流程走完，如果tracert首跳回到物理网关、QUIC的Initial包在物理侧和TUN侧都能对上，说明路由层和WFP层都干净了。剩下的驱动死锁问题，那是另一章要拆的NDIS锁序问题，路由黑洞只是它露在地表的那一截。

---

## 四、系统代理注册表残留与WinINET/WinHTTP双栈污染清理

### 4.1 两套代理栈，两套账本

Windows 的代理配置从来不是"一份配置全局生效"这么简单。浏览器和大部分用户态应用走的是 WinINET（Internet Options 那套），系统服务、Windows Update、部分 .NET 组件走的是 WinHTTP。这两套栈各自维护代理状态，存储位置、读取逻辑、生效范围完全不同。TUN 类代理客户端（Clash、Sing-box、V2RayN 之类）在启动时通常会同时写入两边，退出时若进程被强杀、驱动卸载顺序错乱、或者客户端自身清理逻辑有 bug，就会留下"半边脏"的状态——这正是大量"卸载了代理软件但浏览器还是打不开网页"案例的根源。

先把两套账本的位置钉死：

WinINET 的用户级配置在注册表：

```
HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings
```

关键值就三个：

- `ProxyEnable` (REG_DWORD)：0 关闭，1 启用。这是总开关。
- `ProxyServer` (REG_SZ)：形如 `127.0.0.1:7890` 或 `http=127.0.0.1:7890;https=127.0.0.1:7890`。
- `AutoConfigURL` (REG_SZ)：PAC 脚本地址，形如 `http://127.0.0.1:9090/pac`。这个值存在时优先级高于 `ProxyServer`，很多人只清了 `ProxyServer` 忘了它，结果 PAC 拉取失败照样卡死。

WinHTTP 的配置则是机器级的，存在：

```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\Connections
```

以二进制 blob 形式（`WinHttpSettings`）保存，人眼不可读，必须用工具查：

```cmd
netsh winhttp show proxy
```

正常输出应该是 `Direct access (no proxy server).`。如果这里还挂着 `127.0.0.1:7890`，说明 TUN 客户端退出时没调 `WinHttpSetDefaultProxyConfiguration` 复位，系统服务层面的代理指向已经死掉的本地端口。

两套账本不一致的典型症状就是"行为分裂"：Chrome/Edge 走 WinINET，可能因为 `ProxyEnable=1` 而直接 `ERR_PROXY_CONNECTION_FAILED`；而 Windows Update、Microsoft Store、某些后台服务走 WinHTTP，可能因为 HKLM 里还残留代理而静默超时，事件日志里只留一堆 `0x80072EFD`。更阴的是反过来——浏览器能上网、系统更新死活不通，运维查了半天 DNS 和防火墙，最后发现是 WinHTTP 那本账没销。

判定残留的操作序列，我一般这么走：

```cmd
:: 1. 看 WinINET 用户级账本
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyEnable
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyServer
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v AutoConfigURL

:: 2. 看 WinHTTP 机器级账本
netsh winhttp show proxy

:: 3. 看 AutoProxy 服务是否还在跑（PAC 依赖它）
sc query WinHttpAutoProxySvc
```

`ProxyEnable=1` 且 `ProxyServer` 指向 `127.0.0.1:7890` 这类已卸载 TUN 的本地端口，就是教科书级残留。注意端口号：7890 是 Clash 默认混合端口，7891 是 SOCKS，1080 常见于 V2RayN，10808/10809 是 v2rayN 的 SOCKS/HTTP 对。看到这些数字而对应进程已不存在，基本可以定罪。

### 4.2 残留如何掐死 TLS 1.3 握手

代理残留对 TLS 的影响，得从连接建立阶段讲起，不能笼统说"上不了网"。分三种情况，Wireshark 抓包特征截然不同。

第一种，端口无监听。浏览器按 `ProxyServer` 向 `127.0.0.1:7890` 发起 TCP SYN，内核直接回 RST（因为该端口没有 socket 在 listen）。浏览器立刻报 `ERR_PROXY_CONNECTION_FAILED`，页面秒挂。抓包过滤 `tcp.port==7890` 能看到 `SYN → RST, ACK` 的一来一回，干净利落。这种情况下 TLS 根本没开始，谈不上 TLS 1.3 的事。

第二种，TUN 半死锁。这是最恶心的一种。TUN 驱动还在、端口还在 listen，但驱动内部的工作队列卡死或路由表被污染，用户态代理进程收到 SYN 后 accept 了连接，却永远不回 `CONNECT` 的响应。浏览器发出 `CONNECT www.example.com:443 HTTP/1.1` 后进入等待，`ClientHello` 永远发不出去——因为 TLS 握手要等隧道建立。Wireshark 里表现为：三次握手完成，客户端发出 CONNECT 请求，然后……没有然后。你会看到客户端反复重传那个携带 CONNECT 的 PSH 包，或者干脆静默等到超时。过滤 `tcp.port==7890 && tcp.flags.syn==1` 能看到 SYN 重传（如果连 accept 都没完成），过滤 `tcp.port==7890 && http` 能看到 CONNECT 请求孤零零挂着没有 200 响应。

第三种，代理进程活着但上游不通。CONNECT 返回 `HTTP/1.1 502 Bad Gateway` 或 `504`，浏览器报 `ERR_TUNNEL_CONNECTION_FAILED`。这种至少 TLS 层没被污染，问题在上游节点。

从 RFC 8446 的视角看这三种情况，关键要分清"TLS 握手失败"和"TLS 握手根本没启动"。TLS 1.3 的握手从 ClientHello 开始（RFC 8446 §4.1.2），ClientHello 之前必须先有可靠的传输通道。走 HTTP 代理时，这个通道是 CONNECT 隧道；隧道没建起来，ClientHello 一个字节都不会出现在线路上。所以你在 Wireshark 里用 `tls.handshake.type==1` 过滤不到任何东西——不是握手失败，是握手没发生。

这跟证书错误有本质区别。证书错误发生在 TLS 握手进行到 ServerHello/Certificate 之后，客户端校验证书链失败，发出 `alert 42 (bad_certificate)` 或 `alert 48 (unknown_ca)`，Wireshark 能完整看到 ClientHello、ServerHello、Certificate、Alert 整个序列。而代理残留导致的失败，抓包里只有 TCP 层和 HTTP CONNECT 层的东西，TLS 记录层空空如也。排障时这个区分极其重要：看到 `alert 42` 去查证书和系统时间；看到 CONNECT 挂着没响应或 RST，去查代理注册表和 TUN 驱动状态。搞反了方向，能在证书链上白耗一整天。

顺带提一句 TLS 1.3 的 0-RTT。RFC 8446 允许客户端在恢复会话时用 early data，但走 CONNECT 隧道时这个优化同样依赖隧道先建立。代理半死锁状态下，0-RTT 的 ClientHello 一样发不出去。有些客户端库（比如某些版本的 BoringSSL）在隧道超时后会有重试逻辑，表现为对同一目标反复发 CONNECT，抓包里能看到多个 CONNECT 请求打到 7890 端口，每个都石沉大海。

### 4.3 清理动作与验证

清理要两边都动，顺序无所谓，但必须都做到位。

WinINET 侧：

```cmd
:: 关掉总开关
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyEnable /t REG_DWORD /d 0 /f

:: 清掉代理服务器地址（有些应用不看 ProxyEnable 只看这个值）
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyServer /f

:: 清掉 PAC 地址，这步最容易被漏
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v AutoConfigURL /f
```

WinHTTP 侧：

```cmd
netsh winhttp reset proxy
```

这条命令把 HKLM 下 `Connections\WinHttpSettings` 复位成直连。执行完再 `netsh winhttp show proxy` 确认输出是 `Direct access (no proxy server).`。

然后检查 AutoProxy 服务：

```cmd
sc query WinHttpAutoProxySvc
```

这个服务（显示名 `WinHTTP Web Proxy Auto-Discovery Service`）负责 PAC/WPAD 自动发现。如果它处于 `STOPPED` 且启动类型被改成 `Disabled`（某些"优化"脚本会干这事），即便注册表清干净了，依赖 WPAD 的应用仍可能行为异常。正常状态应是 `RUNNING` 或至少 `START_TYPE: DEMAND_START`。若被禁用：

```cmd
sc config WinHttpAutoProxySvc start= demand
sc start WinHttpAutoProxySvc
```

注意 `start=` 后面必须有空格，这是 `sc` 命令的坑。

验证阶段，别只看浏览器。分三层验：

```cmd
:: 1. 注册表复核
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyEnable
:: 期望 ProxyEnable REG_DWORD 0x0

:: 2. WinHTTP 复核
netsh winhttp show proxy
:: 期望 Direct access (no proxy server).

:: 3. 实际连通性，绕过应用层代理直连测试
curl -v --noproxy "*" https://www.example.com -o NUL
```

`curl --noproxy "*"` 强制忽略环境变量和系统代理，能通说明底层网络和 TLS 栈没问题，剩下的就是应用层配置。再用浏览器开一个 HTTPS 站点，F12 看 Network 面板里有没有 CONNECT 请求打到 7890——有的话说明还有别的地方（比如浏览器自己的代理扩展、PAC 缓存）在作祟。

最后补一个容易被忽略的点：WinINET 的设置在进程启动时读取并缓存，改完注册表后已经开着的浏览器不会立即生效，必须完全退出（包括后台进程）再启动。Chrome 系还有自己的代理设置层（`--proxy-server` 命令行参数、扩展 API），优先级高于系统设置，排查时要一并看。

整个清理流程可以用一张图概括：

```mermaid
flowchart TD
    A[症状: 浏览器 ERR_PROXY_CONNECTION_FAILED<br/>或系统服务静默超时] --> B{查 WinINET 注册表}
    B -->|ProxyEnable=1 且 ProxyServer 指向死端口| C[reg add ProxyEnable=0]
    B -->|AutoConfigURL 残留| D[reg delete AutoConfigURL]
    B -->|干净| E{查 WinHTTP}
    C --> E
    D --> E
    E -->|netsh winhttp show proxy 显示残留| F[netsh winhttp reset proxy]
    E -->|Direct access| G{查 WinHttpAutoProxySvc}
    F --> G
    G -->|STOPPED/Disabled| H[sc config start= demand<br/>sc start]
    G -->|RUNNING| I[验证阶段]
    H --> I
    I --> J[reg query 复核 ProxyEnable=0]
    J --> K[netsh winhttp show proxy 复核直连]
    K --> L[curl --noproxy 直连测试]
    L --> M[浏览器完全重启后复测]
    M --> N{仍失败?}
    N -->|是| O[Wireshark 抓 tcp.port==7890<br/>区分 RST / CONNECT 无响应 / 502]
    N -->|否| P[清理完成]
    O --> Q[回到 TUN 驱动与路由层排查]
```

这张图的走向反映一个原则：注册表清理是可逆、低风险的第一步，先做掉再谈驱动层。很多案例里，TUN 驱动其实已经卸干净了，纯粹是注册表残留让系统以为代理还在，清完就好。反过来，如果清完注册表、`curl --noproxy` 直连正常，但浏览器仍报代理错误，那才需要往 WFP 过滤层和 TUN 驱动残留方向深挖——那是下一章的事。

---

## 五、系统级急救清单与回归验证：从WFP状态快照到端到端RTT基线

TUN虚拟网卡出问题的时候，最怕的不是修不好，而是乱修。我见过太多人一上来就重装驱动、重置网络栈、把WFP过滤器全清一遍，结果本来只是路由Metric跳变的小毛病，硬是被折腾成驱动栈半残、代理链断流、DNS污染三重叠加。急救这件事，顺序比手段重要。下面这套四阶段检查表，是我在多次现场抢修里磨出来的固定套路，从WFP内核态快照一路查到端到端RTT基线，每一步都有明确的判据和退出条件，不满足就不要往下走。

### 5.1 四阶段急救检查表

#### 阶段一：WFP状态快照——先看清内核里到底挂了什么

WFP（Windows Filtering Platform）是整条链路上最不透明的部分。TUN驱动、代理客户端、杀软、VPN服务端都会往里面注册callout，冲突时表现为某个provider的classify回调卡住不放，或者activeClassifyCount异常偏高，导致Stream层的数据包被反复重入。第一步永远是抓快照，不要凭感觉猜。

```powershell
# 导出完整WFP状态到XML，包含所有provider、sublayer、filter、callout
netsh wfp show state file=C:\diag\wfp_state.xml

# 同时导出netevents，记录最近的内核过滤事件
netsh wfp show netevents file=C:\diag\wfp_netevents.xml
```

导出的XML体量通常几十MB，直接搜关键节点。重点看两处：`<callout>` 节点下的 `providerKey`（对应注册该callout的驱动或服务GUID），以及 `activeClassifyCount`（当前正在执行中的classify回调数量）。正常空闲状态下这个计数应该趋近于0；如果某个TUN相关provider的activeClassifyCount持续大于0且不回落，基本可以判定该callout内部有阻塞——要么在等锁，要么在等一个永远不会返回的I/O完成例程，这就是驱动死锁的典型指纹。

```powershell
# 解析快照，按provider聚合callout与活跃计数
[xml]$wfp = Get-Content C:\diag\wfp_state.xml
$wfp.wfpstate.callout |
    Group-Object providerKey |
    ForEach-Object {
        [pscustomobject]@{
            ProviderKey = $_.Name
            CalloutCount = $_.Count
            ActiveSum = ($_.Group | Measure-Object -Property activeClassifyCount -Sum).Sum
        }
    } | Sort-Object ActiveSum -Descending | Format-Table -AutoSize
```

把providerKey拿去和 `HKLM\SYSTEM\CurrentControlSet\Services` 下的驱动GUID比对，能立刻定位是哪个TUN miniport或哪个代理的WFP provider在捣乱。这一步不做，后面所有操作都是盲修。

#### 阶段二：路由表与接口状态核对——抓路由黑洞

WFP层面看起来干净，不代表数据能出去。TUN接口的Metric被系统自动调整、或者多条默认路由指向同一个TUN但下一跳失效，都会形成路由黑洞：包进了TUN就再也没出来。

```powershell
# 查看所有路由，重点看0.0.0.0/0的Metric与InterfaceIndex
Get-NetRoute -DestinationPrefix 0.0.0.0/0 | Sort-Object RouteMetric | Format-Table -AutoSize

# 核对TUN接口的链路状态、Metric与MTU
Get-NetIPInterface -AddressFamily IPv4 |
    Where-Object { $_.InterfaceAlias -like "*TUN*" -or $_.InterfaceDescription -like "*TAP*" } |
    Format-Table InterfaceAlias, InterfaceIndex, ConnectionState, InterfaceMetric, NlMtu -AutoSize
```

判据很直接：默认路由里指向TUN的那条，InterfaceMetric必须小于物理网卡，否则流量根本不会进隧道；ConnectionState必须是Connected，Disconnected状态下路由还挂着就是黑洞。MTU也要看，TUN侧MTU若大于底层物理链路可承载值，大包会被静默丢弃，表现为小包通、大包卡死，TLS握手恰好就是大包场景，极易误判成WFP问题。

#### 阶段三：代理键值与WinHTTP双查——清残留

代理残留是最阴的一类。用户态代理客户端退出时没清干净，注册表里 `ProxyServer`、`ProxyOverride` 还在，WinHTTP的代理配置又是独立一套，两边不一致时，curl走的路径和浏览器走的路径完全不同，排障时互相打架。

```powershell
# 查WinINET（IE/系统代理）键值
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' |
    Select-Object ProxyEnable, ProxyServer, ProxyOverride, AutoConfigURL

# 查WinHTTP代理（服务/命令行工具走这套）
netsh winhttp show proxy

# 若确认残留，分别清理
netsh winhttp reset proxy
Remove-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name ProxyServer -ErrorAction SilentlyContinue
```

两套配置必须交叉核对。常见故障是WinHTTP还指着一个已经下线的本地代理端口（比如7890），而TUN已经把流量接管，结果curl的请求先被WinHTTP塞进死代理，超时后又被TUN重定向，形成回环。这一步清完，代理残留导致的假性WFP故障基本排除。

#### 阶段四：TUN miniport重启与IRP队列确认

前三阶段都干净，问题还挂在驱动层，才动重启。重启TUN miniport不是禁用再启用网卡那么简单，要用devcon或pnputil做设备级restart，确保IRP队列被清空、pending的I/O请求全部回收。

```powershell
# 列出所有网络类设备，找到TUN miniport的实例ID
pnputil /enum-devices /class Net

# 设备级重启（替换为实际实例ID）
pnputil /restart-device "ROOT\NET\0001"

# 或用devcon（需自备devcon.exe）
devcon restart "ROOT\NET\0001"
```

重启后立刻回查阶段一的WFP快照，确认该provider的activeClassifyCount归零、callout不再堆积。IRP队列是否清空，最直观的旁证是接口Tx/Rx计数在重启后从零开始对称增长，且不再出现只增Tx不增Rx的单边堆积——单边堆积意味着发送路径的IRP完成例程没被调用，驱动内部还有未释放的引用。

### 5.2 回归验证：用RTT基线判定急救是否真正完成

修完不等于修好。必须用可量化的端到端指标做回归，否则下次复发时你连基线都没有。

#### TLS 1.3握手RTT

```bash
# 测量TCP连接建立与应用层（TLS）握手耗时
curl -w 'time_connect=%{time_connect}s time_appconnect=%{time_appconnect}s\n' \
     -o /dev/null -s https://目标域名/
```

判据：局域网RTT正常小于5ms时，`time_appconnect` 应在50ms以内（TLS 1.3的1-RTT握手）。如果 `time_connect` 正常（几十毫秒内）而 `time_appconnect` 超时或飙到秒级，问题几乎锁定在WFP Stream层callout阻塞或代理残留——TCP三次握手走的是网络层，TLS握手要过Stream层的ALE（Application Layer Enforcement）过滤，callout卡在这里，握手就永远等不到ServerHello。

#### QUIC Initial往返

QUIC走UDP 443，绕过TCP但同样受WFP的UDP层过滤影响。用Wireshark抓包验证：

```text
过滤表达式：udp.port == 443 && quic
```

观察客户端发出的QUIC Initial包与服务端返回的Initial/Handshake包之间的往返间隔。正常1-RTT内应看到服务端响应；若Initial发出后长时间无响应、或只看到客户端重传Initial，说明UDP方向的WFP过滤把包吞了，或者TUN的UDP转发路径有丢包。

#### 最终判定

```powershell
# 回查WFP快照，确认activeClassifyCount归零
netsh wfp show state file=C:\diag\wfp_after.xml
# 比对前后快照中问题provider的ActiveSum是否为0

# 确认TUN接口Tx/Rx对称增长
Get-NetAdapterStatistics -Name "TUN*" |
    Format-Table Name, ReceivedBytes, SentBytes, ReceivedPackets, SentPackets -AutoSize
```

两个条件同时满足——WFP快照中activeClassifyCount归零、TUN接口Tx/Rx计数对称增长——才判定急救完成。任何一项不达标，回到对应阶段重查，不要跳步。

### 5.3 急救流程总览

```mermaid
flowchart TD
    A[故障现象确认] --> B[阶段一: WFP快照]
    B --> C{activeClassifyCount异常?}
    C -->|是| D[定位providerKey, 关联驱动GUID]
    C -->|否| E[阶段二: 路由与接口]
    D --> E
    E --> F{Metric/ConnectionState异常?}
    F -->|是| G[修正Metric, 清理失效路由]
    F -->|否| H[阶段三: 代理键值双查]
    G --> H
    H --> I{WinINET/WinHTTP残留?}
    I -->|是| J[reset proxy, 清注册表键值]
    I -->|否| K[阶段四: TUN miniport重启]
    J --> K
    K --> L[pnputil/devcon restart-device]
    L --> M[回查WFP快照 + IRP队列]
    M --> N[回归验证: TLS/QUIC RTT]
    N --> O{time_appconnect<50ms 且 QUIC 1-RTT?}
    O -->|否| B
    O -->|是| P[Tx/Rx对称增长 + activeClassifyCount归零]
    P --> Q[急救完成]
```

这套流程的价值在于每一步都有硬判据和回退路径。WFP快照是唯一能看到内核态真实状态的手段，路由和代理是用户态最常见的两处污染源，miniport重启是驱动层的最后手段。回归验证把主观的“感觉好了”换成可复现的RTT基线，下次再出问题，直接拿基线对比，一眼就能看出是WFP层还是路由层退化。

---

<FaqSection title="常见技术疑难解答 (FAQ)" />

---

## 相关主题与延伸阅读

- 选型基准：[2026年机场怎么选？避坑与选型指南](/guides/how-to-choose/)
- 底层线路：[IPLC 与 IEPL 专线有什么区别？](/network/iplc-vs-iepl/)
- 协议科普：[VLESS 协议深度科普与实测](/network/vless/)
- 全景资料：[16家主流机场品牌横向横评与实测档案](/brands/)
