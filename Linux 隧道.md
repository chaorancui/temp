[TOC]

# 计算机网络中的隧道技术（Tunneling）——原理、协议与实践

隧道（Tunneling）是计算机网络中非常重要的一项技术。无论是 VPN、科学上网、跨数据中心组网、Docker 网络、Kubernetes 网络，还是企业内网互联，都能看到隧道技术的应用。

学习隧道，建议不要一开始就陷入某个具体协议（例如 GRE、IPIP、VXLAN、WireGuard），而是先理解一个核心问题：

**为什么需要把一种网络协议的数据，再封装到另一种网络协议中传输？**

理解这个问题之后，再学习不同隧道协议的封装格式、工作原理和配置命令，就会容易很多。

本文按照 Wiki 的组织方式展开，分为：

1. 隧道的概念、产生背景及解决的问题。
2. 隧道的基本工作原理和协议分层。
3. 主流隧道技术分类及原理。
4. Linux 环境下的搭建方法和命令。
5. 不同隧道技术的对比及选型。
6. 实际网络环境中的典型应用。

# 一、隧道技术的概念

## 1.1 什么是隧道？

隧道（Tunneling），本质上是一种**数据封装与转发技术**。

它将一种网络协议的数据包作为另一种网络协议的载荷（Payload），然后通过底层网络进行传输。

举个例子：

假设有两台计算机：

- A：`192.168.1.10`
- B：`192.168.2.10`

A 和 B 分别处于两个不同的局域网，中间通过 Internet 通信。

A 想要向 B 发送一个 IP 数据包：

```log
源 IP：192.168.1.10
目的 IP：192.168.2.10
```

但是，Internet 中的路由设备并不一定能够直接访问这两个私有 IP 地址。

此时，我们可以采用隧道技术：

1. 将原始 IP 数据包保留下来。
2. 在原始 IP 数据包外面增加一个新的 IP 头。
3. 新 IP 头的源地址和目的地址使用两端隧道设备的公网地址。
4. 通过 Internet 将封装后的数据包发送到另一端。
5. 接收端去掉外层 IP 头，恢复原始 IP 数据包。
6. 将原始数据包继续转发到目标网络。

![CCNP/JNCIS EN ESPAÑOL: Capítulo 14: IP Tunneling](https://images.openai.com/static-rsc-4/661XbwTzs0psj89oExMdp3VWN902yXqAnOC4yxFFMzyRmw016IeC-LtrjXUnnB4FzP3vCPh5o06gyceqkMcerT63Ck0ualoLxhKUZehAQTEkNslKqGyR5XyStGtJMKB4tQzD8wA4GKGvQtUA65AEIoe9x4AjomFu8Dsa62Qk3mQ?purpose=inline)

[ccnp-jncis-en-espanol.blogspot.com](https://ccnp-jncis-en-espanol.blogspot.com/2016/03/capitulo-14-ip-tunneling.html?utm_source=chatgpt.com)

从数据包结构上看：

**封装前：**

```log
+-------------------+-------------------+
|    原始 IP Header  |    Original Data  |
+-------------------+-------------------+
```

**封装后：**

```log
+-------------------+-------------------+-------------------+
|    外层 IP Header  |    原始 IP Header  |    Original Data  |
+-------------------+-------------------+-------------------+
       外层网络              内层网络
```

这里有两个非常重要的概念：

- **Underlay（底层网络）**：负责实际传输封装数据的网络。
- **Overlay（覆盖网络）**：建立在底层网络之上的逻辑网络。

隧道就是一种构建 Overlay 网络的常见手段。

## 1.2 隧道技术为什么会出现？

隧道并不是为了实现某一种特定功能而发明的，而是为了解决网络互联过程中不同协议、不同地址空间和不同网络边界带来的问题。

主要有以下几个背景。

**1.2.1 不同网络之间的互联**

早期网络环境中，不同组织、不同运营商可能采用不同的网络协议。

例如：

- 网络 A 使用 IPv6。
- 网络 B 之间的中间网络只支持 IPv4。
- 两端希望直接进行 IPv6 通信。

如果中间网络无法识别 IPv6 数据包，就不能直接完成转发。

解决方法：

将 IPv6 数据包封装在 IPv4 数据包中。

```log
IPv6 原始数据包
       |
       v
+-------------------+
| IPv4 Header       |
+-------------------+
| IPv6 Header       |
+-------------------+
| IPv6 Payload      |
+-------------------+
       |
       v
     IPv4 网络
       |
       v
   解封装 IPv6
```

这就是 IPv6 over IPv4 隧道。

**1.2.2 私有网络跨越公网**

假设某企业有两个办公地点：

```log
总部局域网                         分部局域网

192.168.1.0/24                    192.168.2.0/24
       |                                |
       v                                v
   路由器 A                           路由器 B
  203.0.113.1                       198.51.100.2
       |                                |
       +----------- Internet -----------+
```

总部希望访问分部的服务器。

直接通过 Internet 传输私有 IP 地址存在问题：

- RFC 1918 私有地址不会在公网中进行全局路由。
- 两个局域网可能存在相同的私有地址段。
- 公网路由器通常不知道如何到达对端私有网络。

通过 VPN 隧道，可以在两端建立逻辑网络连接，让两个局域网像通过专用链路连接一样通信。

这里要注意：

**VPN 和隧道不是同一个概念。**

- 隧道：解决数据如何**封装、传输**的问题。
- VPN：解决如何**通过共享**网络**构建逻辑私有**网络的问题。

VPN 经常使用隧道技术，但隧道不一定是 VPN。

例如 VXLAN 可以构建数据中心二层覆盖网络，但它本身并不提供加密。

**1.2.3 网络隔离与逻辑网络扩展**

在大型数据中心中，物理网络通常是共享的。

但是不同租户、不同业务之间需要逻辑隔离。

例如：

```log
                 物理 IP 网络
                      |
          +-----------+-----------+
          |                       |
       VXLAN 100                VXLAN 200
          |                       |
     租户 A 网络               租户 B 网络
          |                       |
       VM A1                    VM B1
       VM A2                    VM B2
```

可以通过 VXLAN 等隧道协议，在同一个物理网络上构建多个逻辑二层网络。

这样就实现了：

- 不同租户的网络隔离。
- 二层网络跨越三层物理网络。
- 虚拟机在不同物理主机之间迁移。
- 大规模数据中心网络扩展。

**1.2.4 网络通信的安全性**

公共网络本身并不可信。

企业希望通过公网传输内部数据，同时保证：

- 数据机密性。
- 数据完整性。
- 身份认证。
- 防止数据被篡改或窃听。

因此出现了 IPsec VPN、OpenVPN、WireGuard 等技术。

它们可以通过隧道机制承载数据，并结合加密、认证等机制保护通信。

需要注意：**封装不等于加密。**

GRE、IPIP、VXLAN 默认都不提供数据加密。

## 1.3 隧道技术解决的问题总结

| 问题                     | 隧道技术的作用               | 典型方案                  |
| ------------------------ | ---------------------------- | ------------------------- |
| 不同网络协议无法直接互通 | 将一种协议封装在另一种协议中 | IPv6 over IPv4            |
| 私有网络跨越公网         | 构建逻辑网络连接             | IPsec、WireGuard          |
| 二层网络跨越三层网络     | 将以太网帧封装到 IP 网络     | VXLAN、GRE                |
| 多租户网络隔离           | 在物理网络上构建多个逻辑网络 | VXLAN、Geneve             |
| 公网传输安全             | 封装并结合加密认证           | IPsec、OpenVPN、WireGuard |
| 远程访问内部资源         | 建立远程访问隧道             | SSH、OpenVPN、WireGuard   |

# 二、隧道技术的基本工作原理

## 2.1 隧道的两个核心过程

任何隧道技术，通常都涉及两个核心过程：

- Encapsulation （封装）
- Decapsulation （解封装）

以 IPv4 over IPv4（IPIP）为例。

假设：

| 参数        | 隧道端 A       | 隧道端 B       |
| ----------- | -------------- | -------------- |
| 公网 IP     | 203.0.113.1    | 198.51.100.2   |
| 内部隧道 IP | 10.0.0.1       | 10.0.0.2       |
| 内部局域网  | 192.168.1.0/24 | 192.168.2.0/24 |

A 需要向 B 的局域网发送数据。

**第一步：产生原始数据包**

```log
+----------------------------------+
| Source IP:      192.168.1.10     |
| Destination IP: 192.168.2.10     |
+----------------------------------+
| TCP / UDP / ICMP Payload         |
+----------------------------------+
```

**第二步：隧道封装**

隧道端 A 将原始 IP 数据包作为 Payload，并添加一个新的 IP Header：

```log
+----------------------------------+
| Outer Source IP:      203.0.113.1|
| Outer Destination IP: 198.51.100.2|
+----------------------------------+
| Inner Source IP:      192.168.1.10|
| Inner Destination IP: 192.168.2.10|
+----------------------------------+
| TCP / UDP / ICMP Payload         |
+----------------------------------+
```

注意：外层 IP 头负责公网传输，内层 IP 头负责原始通信。

**第三步：公网路由**

公网路由器只需要根据外层 IP 头进行转发，不需要理解内部的私有 IP 地址。

**第四步：解封装**

隧道端 B 收到数据包后：

1. 检查外层 IP 目的地址。
2. 确认数据包属于自己的隧道。
3. 移除外层 IP Header。
4. 恢复原始 IP 数据包。
5. 根据内层目的 IP 进行路由转发。

## 2.2 隧道涉及的几个重要概念

| 概念             | 含义                             |
| ---------------- | -------------------------------- |
| Tunnel Endpoint  | 隧道端点，负责封装和解封装       |
| Underlay         | 承载隧道流量的底层网络           |
| Overlay          | 隧道建立的覆盖网络               |
| Encapsulation    | 封装                             |
| Decapsulation    | 解封装                           |
| Tunnel Interface | 隧道虚拟网卡                     |
| Tunnel ID        | 隧道标识，例如 VXLAN 的 VNI      |
| MTU              | 最大传输单元，需要考虑封装头开销 |
| Tunnel Mode      | 隧道模式，决定承载什么类型的数据 |

## 2.3 隧道为什么需要虚拟网卡？

在 Linux 中，很多隧道技术会创建一个虚拟网络接口。

例如：

```log
ip tunnel add tun0 mode gre \
    local 203.0.113.1 \
    remote 198.51.100.2
```

执行之后，系统会产生一个名为 `tun0` 的网络接口。

可以使用：

```log
ip link show
ip addr show tun0
ip -d link show tun0
```

查看接口信息。

这个接口可以像普通网卡一样配置 IP 地址：

```log
ip addr add 10.0.0.1/30 dev tun0
ip link set tun0 up
```

之后可以通过路由表决定哪些数据需要经过隧道：

```log
ip route add 192.168.2.0/24 dev tun0
```

这样，当系统需要访问 `192.168.2.0/24` 时，就会将数据包交给 `tun0`，由内核的隧道模块进行封装和发送。

这里需要建立一个认识：

**隧道接口并不是物理网卡，而是由操作系统网络协议栈提供的逻辑网络接口。**

# 三、隧道技术有哪些方案？

隧道技术的种类非常多，可以按照不同的维度分类。

我建议从以下三个维度理解：

1. 根据封装的数据类型分类。
2. 根据底层传输协议分类。
3. 根据是否提供安全保护分类。

## 3.1 按照封装的数据类型分类

这是最重要的一种分类方式。

**隧道技术分类**

1. **L2 隧道：数据链路层隧道**
   - 封装以太网帧，主要解决二层网络跨越三层网络的问题。
   - VXLAN、GRETAP、Geneve、L2TP

2. **L3 隧道：网络层隧道**
   - 封装 IP 数据包，主要解决不同 IP 网络之间的互联。
   - IPIP、GRE、SIT、IPsec、WireGuard

3. **L4 / 应用层隧道**
   - 使用 TCP、UDP 或应用层协议承载其他协议的数据。
   - SSH Port Forwarding、OpenVPN（用户态实现）、部分代理隧道

这里的 L2、L3、L4 是描述其承载数据及工作方式的简化分类，不代表所有协议都严格处于对应的 OSI 层。

### 3.1.2 L2 隧道

L2 隧道的特点：

- 可以承载完整的以太网帧。
- 可以保留源 MAC、目的 MAC 和 VLAN 等二层信息。
- 可以让两个原本不在同一个物理二层网络的节点处于同一个逻辑二层网络。

例如：

```log
原始 Ethernet Frame
       |
       v
+-------------------+
| Outer IP Header   |
+-------------------+
| UDP Header        |
+-------------------+
| VXLAN Header      |
+-------------------+
| Inner Ethernet    |
+-------------------+
| Inner IP Packet   |
+-------------------+
```

典型技术：

- VXLAN
- GRETAP
- Geneve
- L2TP

### 3.1.1 L3 隧道

L3 隧道的特点：

- 主要承载 IP 数据包。
- 不需要将原始以太网帧整体保留。
- 通常可以通过三层路由实现网络互通。

例如：

```log
原始 IP 数据包
       |
       v
+-------------------+
| Outer IP Header   |
+-------------------+
| Inner IP Header   |
+-------------------+
| Payload           |
+-------------------+
```

典型技术：

- IPIP
- GRE
- SIT
- IPsec
- WireGuard

## 3.2 主流隧道技术总览

下面是建议重点学习的协议。

| 技术       | 封装方式              | 传输协议             | 加密 | 典型场景           |
| ---------- | --------------------- | -------------------- | ---- | ------------------ |
| IPIP       | IPv4 in IPv4          | IP Protocol 4        | 否   | 简单 IPv4 网络互联 |
| SIT        | IPv6 in IPv4          | IP Protocol 41       | 否   | IPv6 网络穿越 IPv4 |
| GRE        | 各类网络层协议        | GRE / IP Protocol 47 | 否   | 通用三层隧道       |
| GRETAP     | Ethernet in GRE       | GRE / IP Protocol 47 | 否   | 二层网络互联       |
| VXLAN      | Ethernet in UDP       | UDP                  | 否   | 数据中心 Overlay   |
| Geneve     | Ethernet / 网络层数据 | UDP                  | 否   | 云平台 Overlay     |
| IPsec      | IP 数据包             | ESP / AH             | 是   | 企业 VPN           |
| WireGuard  | IP 数据包             | UDP                  | 是   | 现代 VPN           |
| OpenVPN    | IP / Ethernet 数据    | UDP / TCP            | 是   | 远程接入 VPN       |
| L2TP       | PPP 帧                | UDP                  | 否   | 传统远程接入 VPN   |
| SSH Tunnel | TCP 连接              | SSH/TCP              | 是   | 端口转发、远程访问 |

需要注意几个区别：

- IPIP、GRE、VXLAN 主要负责封装，不负责加密。
- IPsec 既提供安全保护，也可以工作在隧道模式。
- WireGuard 是基于 UDP 的加密三层 VPN。
- OpenVPN 是基于 TLS 的 VPN 方案，支持 TUN 和 TAP 两种模式。
- SSH 隧道更适合端口级别的转发，不等同于通用网络层隧道。

下面分别分析。

# 四、主流隧道技术原理

## 4.1 IPIP

（IP over IP）

入门推荐

三层隧道

IPIP 是最简单的隧道技术之一。

它的核心思想：

**将一个 IPv4 数据包完整地封装在另一个 IPv4 数据包中。**

协议定义可以参考 Linux 的 `ip tunnel` 文档。

wiki.linuxfoundation.org+1

**工作原理**

```log
原始数据包：

+-------------------+
| IPv4 Header       |
+-------------------+
| TCP / UDP Data    |
+-------------------+

封装之后：

+-------------------+
| Outer IPv4 Header |
+-------------------+
| Inner IPv4 Header |
+-------------------+
| TCP / UDP Data    |
+-------------------+
```

IPIP 的特点：

- 只能封装 IPv4 数据包。
- 外层使用 IPv4。
- IPIP 协议号为 4。
- 没有额外的加密能力。
- 协议头开销较小。

**使用场景**

例如：

- 两个 Linux 路由器之间建立简单的三层隧道。
- 两个私有网络通过公网互联。
- 作为理解隧道封装的入门实验。

## 4.2 GRE

（Generic Routing Encapsulation）

重点学习

三层隧道

GRE 是通用路由封装协议。

相比 IPIP，GRE 的灵活性更高。

IPIP 主要用于 IP over IP，而 GRE 可以封装多种网络层协议。

RFC 2784 对 GRE 进行了定义。

RFC 编辑器+1

**工作原理**

GRE 数据包结构：

```log
+-----------------------+
| Outer IP Header       |
+-----------------------+
| GRE Header            |
+-----------------------+
| Inner Packet          |
+-----------------------+
```

GRE Header 主要包含：

| 字段          | 作用                     |
| ------------- | ------------------------ |
| C             | 是否存在校验和字段       |
| K             | 是否存在 Key 字段        |
| S             | 是否存在 Sequence Number |
| Protocol Type | 指示内部承载的协议类型   |

GRE 使用 IP Protocol 47。注意：**GRE 的 47 是 IP 协议号，不是 TCP 47 端口，也不是 UDP 47 端口。**

GRE 的优势：

1. 可以封装不同类型的网络层协议。
2. 可以使用 Key 区分不同隧道。
3. 可以与动态路由协议结合使用。
4. 可以承载组播流量。
5. 相比 IPIP，扩展性更好。

GRE 本身不提供加密。如果需要安全传输，可以结合 IPsec：

```log
原始数据包
    |
    v
   GRE
    |
    v
  IPsec
    |
    v
 Internet
```

**GRE/GRETAP 区别**

这两个概念容易混淆。

- GRE：主要创建三层隧道，承载网络层数据包。
- GRETAP：在 GRE 中承载以太网帧，创建二层隧道接口。

因此：

```log
GRE：

IP Packet -> GRE -> IP Network

GRETAP：

Ethernet Frame -> GRE -> IP Network
```

GRETAP 可以配合 Linux Bridge 使用，实现二层网络互通。

## 4.3 SIT

（Simple Internet Transition）

三层隧道

IPv6 过渡技术

SIT 主要解决 IPv6 网络如何穿越 IPv4 网络的问题。

它的核心是：

**IPv6 over IPv4。**

封装结构：

```log
+-----------------------+
| Outer IPv4 Header     |
+-----------------------+
| Inner IPv6 Header     |
+-----------------------+
| IPv6 Payload          |
+-----------------------+
```

IPv6 数据包被封装在 IPv4 数据包内部。

外层 IPv4 使用 IP Protocol 41。

**使用场景**

- IPv6 网络需要经过 IPv4 网络。
- IPv6 网络部署过渡阶段。
- IPv6 实验环境。

SIT 与 IPIP 的区别：

| 对比      | IPIP          | SIT       |
| --------- | ------------- | --------- |
| 内层协议  | IPv4          | IPv6      |
| 外层协议  | IPv4          | IPv4      |
| IP 协议号 | 4             | 41        |
| 主要目的  | IPv4 网络互联 | IPv6 过渡 |

## 4.4 VXLAN

（Virtual eXtensible LAN）

重点学习

二层隧道

VXLAN 是数据中心网络中非常重要的 Overlay 技术。

它主要解决：

**如何在三层 IP 网络之上构建大规模的二层虚拟网络。**

VXLAN 定义于 RFC 7348。

RFC 编辑器+1

**为什么需要 VXLAN？**

先看一个传统 VLAN 的问题。

传统 VLAN 使用 12 bit VLAN ID：

\[ 2^{12}=4096 \]

也就是说，理论上最多有 4094 个可用 VLAN ID。

对于大规模云计算平台、多租户数据中心来说，4094 个 VLAN 往往不够用。

此外，传统 VLAN 依赖二层网络扩展，不利于大规模三层数据中心架构。

VXLAN 使用 24 bit 的 VNI：

\[ 2^{24}=16,777,216 \]

因此可以支持约 1677 万个逻辑 VXLAN 网络。

**工作原理**

VXLAN 通过 UDP 封装原始以太网帧。

数据包结构：

```log
+--------------------------+
| Outer Ethernet Header    |
+--------------------------+
| Outer IP Header          |
+--------------------------+
| UDP Header               |
+--------------------------+
| VXLAN Header (8 Bytes)   |
+--------------------------+
| Inner Ethernet Header    |
+--------------------------+
| Inner IP Header          |
+--------------------------+
| Payload                  |
+--------------------------+
```

重要参数：

| 参数                 | 含义                     |
| -------------------- | ------------------------ |
| VNI                  | VXLAN Network Identifier |
| VTEP                 | VXLAN Tunnel Endpoint    |
| UDP Destination Port | 标准 VXLAN 使用 4789     |
| VNI 长度             | 24 bit                   |
| VXLAN Header         | 8 Bytes                  |

**VTEP 是什么？**

VTEP 是 VXLAN 隧道的端点，负责：

- 接收原始以太网帧。
- 添加 VXLAN Header。
- 添加 UDP/IP 外层头。
- 将数据发送到远端 VTEP。
- 接收远端 VXLAN 数据。
- 解封装并恢复原始以太网帧。

```log
       服务器 A                         服务器 B

    VM-A1                               VM-B1
      |                                   |
      v                                   v
   Bridge A                            Bridge B
      |                                   |
      v                                   v
    VTEP-A                              VTEP-B
      |                                   |
      +----------- IP Network ------------+
```

VM-A1 和 VM-B1 即使位于不同物理服务器上，只要处于相同 VNI，就可以通过 VXLAN 实现二层通信。

**VXLAN 的典型场景**

- OpenStack 网络。
- Kubernetes 容器网络。
- 云计算多租户隔离。
- 虚拟机跨主机迁移。
- 大型数据中心 Overlay 网络。

## 4.5 Geneve

二层/Overlay 隧道

Geneve（Generic Network Virtualization Encapsulation）也是一种 Overlay 封装协议。

它和 VXLAN 的目的比较相似：

- 将二层网络封装到 UDP/IP 中。
- 在三层网络上构建逻辑二层网络。
- 支持多租户网络隔离。

两者主要区别在于扩展机制。

VXLAN 使用固定的 8 字节 VXLAN Header，主要通过 VNI 标识逻辑网络。

Geneve 则采用可扩展的 Option 机制，可以携带额外的元数据。

因此 Geneve 更适合需要丰富控制面信息和扩展属性的虚拟化网络。

常见应用：

- VMware NSX。
- 云平台 Overlay 网络。
- 支持 Geneve 的虚拟交换机和网络方案。

## 4.6 IPsec VPN

重点学习

安全隧道

IPsec 和前面的 IPIP、GRE 有一个重要区别：

**IPsec 不只是解决数据封装，还重点解决网络通信安全问题。**

它主要提供：

- 数据加密。
- 数据完整性校验。
- 身份认证。
- 防重放攻击。

IPsec 主要涉及以下协议：

| 协议        | 作用                             |
| ----------- | -------------------------------- |
| AH          | 提供认证和完整性保护，不提供加密 |
| ESP         | 提供加密，也支持完整性和认证保护 |
| IKE / IKEv2 | 负责密钥协商和安全关联建立       |

实际部署中，最常见的是 ESP。

**两种工作模式**

**Transport Mode（传输模式）**

主要保护 IP 数据包的载荷部分，原始 IP Header 保留。

```log
+-----------------------+
| Original IP Header    |
+-----------------------+
| ESP Header            |
+-----------------------+
| Encrypted Payload     |
+-----------------------+
| ESP Trailer           |
+-----------------------+
| ESP Authentication    |
+-----------------------+
```

**Tunnel Mode（隧道模式）**

将整个原始 IP 数据包封装起来，再增加新的外层 IP Header。

```log
+-----------------------+
| New Outer IP Header   |
+-----------------------+
| ESP Header            |
+-----------------------+
| Encrypted Inner IP    |
+-----------------------+
| ESP Trailer           |
+-----------------------+
| ESP Authentication    |
+-----------------------+
```

两种模式的主要区别：

| 对比                | Transport Mode | Tunnel Mode    |
| ------------------- | -------------- | -------------- |
| 原始 IP Header      | 保留在外层     | 被封装在内部   |
| 主要保护对象        | IP 载荷        | 完整原始 IP 包 |
| 常见场景            | 主机到主机     | 网关到网关 VPN |
| 是否增加新的外层 IP | 通常不增加     | 增加           |

**使用场景**

- 企业总部与分支机构互联。
- 两个路由器之间建立安全 VPN。
- 企业私有网络通过公网传输数据。
- 站点到站点 VPN。

## 4.7 WireGuard

重点学习

现代 VPN

WireGuard 是一种现代 VPN 协议。

它的设计目标是：

- 协议简单。
- 高性能。
- 现代密码学。
- 配置简单。
- 易于部署和维护。

它使用 UDP 传输加密后的 IP 数据包。

**工作原理**

```log
原始 IP Packet
      |
      v
WireGuard Interface
      |
      v
加密与认证
      |
      v
UDP Encapsulation
      |
      v
Internet
      |
      v
远端 UDP Endpoint
      |
      v
认证与解密
      |
      v
恢复原始 IP Packet
```

WireGuard 的主要特点：

1. 基于公钥和私钥进行身份认证。
2. 使用现代密码学算法。
3. 通过 UDP 进行传输。
4. 支持 Peer-to-Peer。
5. 支持 AllowedIPs 路由和对端选择。
6. 支持 NAT 环境下的 PersistentKeepalive。

与传统 IPsec 相比，WireGuard 的配置和管理相对简单。

**使用场景**

- 个人远程访问家庭网络。
- 家庭软路由与云服务器组网。
- 多个分支机构互联。
- Linux 服务器之间建立安全网络。
- 移动设备安全访问内网。

## 4.8 OpenVPN

OpenVPN 是另一种常见的 VPN 方案。

它主要基于 TLS/SSL 实现身份认证和密钥协商，使用加密通道承载网络数据。

OpenVPN 支持两种主要接口模式：

| 模式 | 接口         | 承载内容  |
| ---- | ------------ | --------- |
| TUN  | 三层虚拟网卡 | IP 数据包 |
| TAP  | 二层虚拟网卡 | 以太网帧  |

> Terminal Access Point（终端接入点）

**TUN 模式**

```log
IP Packet
    |
    v
TUN Interface
    |
    v
OpenVPN
    |
    v
TLS Protected UDP/TCP
```

**TAP 模式**

```log
Ethernet Frame
    |
    v
TAP Interface
    |
    v
OpenVPN
    |
    v
TLS Protected UDP/TCP
```

OpenVPN 的特点：

- 支持 UDP 和 TCP。
- 支持 TUN 和 TAP。
- 认证机制灵活。
- 生态成熟。
- 跨平台能力强。

适合远程办公、企业 VPN、需要兼容不同操作系统的场景。

## 4.9 SSH Tunnel

SSH 隧道与前面介绍的网络层隧道有一定区别。

它主要通过 SSH 加密连接转发 TCP 流量。

最常见的有三种：

- Local Port Forwarding。
- Remote Port Forwarding。
- Dynamic Port Forwarding。

**本地端口转发**

```bash
ssh -L 8080:192.168.1.100:80 user@203.0.113.1
```

含义：本机访问 `127.0.0.1:8080`，SSH 会把连接转发到 SSH 服务器可以访问的 `192.168.1.100:80`。

**远程端口转发**

```bash
ssh -R 8080:127.0.0.1:8080 user@203.0.113.1
```

含义：在远程 SSH 服务器上建立一个监听端口，将连接转发回本地的 `127.0.0.1:8080`。

**动态端口转发**

```bash
ssh -D 1080 user@203.0.113.1
```

本地创建 SOCKS 代理，应用程序可以通过 SOCKS5 代理使用 SSH 通道访问网络。

**SSH 隧道适合什么场景？**

- 远程访问内网服务。
- 临时转发数据库端口。
- 通过 SSH 访问内部 Web 服务。
- 创建 SOCKS 代理。
- 调试远程服务。

它不适合直接替代完整的站点到站点 VPN，因为它通常是以 TCP 连接为基础，而不是透明承载整个 IP 网络。

# 五、Linux 下搭建各种隧道

前面介绍了不同协议的原理，下面进入实践部分。

建议使用两台 Linux 虚拟机进行实验，例如 Ubuntu 22.04/24.04。

## 5.1 实验环境

我们统一使用下面的网络拓扑：

```log
**Linux A**
**203.0.113.1**
Tunnel IP: 10.0.0.1
LAN: 192.168.1.0/24

**Linux B**
**198.51.100.2**
Tunnel IP: 10.0.0.2
LAN: 192.168.2.0/24

**Internet / Underlay**
公网 IPv4 可达

示例地址使用 RFC 5737 文档保留地址段，实际实验时需要替换为真实可达的地址。
```

以下命令默认：

- 两台机器具有公网可达的 IPv4 地址。
- 两端有 root 权限。
- 已安装 iproute2。
- 防火墙允许相应的协议流量。
- 两端公网地址可以互相访问。

如果是在 NAT 后面，需要额外配置端口映射、NAT 穿透或其他连接方式。

## 5.2 IPIP 隧道搭建

**Linux A**

```bash
# 创建 IPIP 隧道
ip tunnel add tun_ipip mode ipip \
    local 203.0.113.1 \
    remote 198.51.100.2 \
    ttl 64

# 配置隧道 IP
ip addr add 10.0.0.1/30 dev tun_ipip

# 启动接口
ip link set tun_ipip up

# 添加远端局域网路由
ip route add 192.168.2.0/24 dev tun_ipip
```

**Linux B**

```bash
ip tunnel add tun_ipip mode ipip \
    local 198.51.100.2 \
    remote 203.0.113.1 \
    ttl 64

ip addr add 10.0.0.2/30 dev tun_ipip

ip link set tun_ipip up

ip route add 192.168.1.0/24 dev tun_ipip
```

**测试**

A 端执行：

```bash
ping 10.0.0.2
```

再测试远端局域网：

```bash
ping 192.168.2.10
```

注意，第二条命令要求远端真实存在该主机，并且两端已经正确开启 IP 转发、配置回程路由及防火墙规则。

**防火墙**

IPIP 使用 IP Protocol 4，需要允许：

```bash
IP Protocol 4
```

不是开放 TCP 4 或 UDP 4。

## 5.3 GRE 隧道搭建

**Linux A**

```bash
# 创建 GRE 隧道
ip tunnel add tun_gre mode gre \
    local 203.0.113.1 \
    remote 198.51.100.2 \
    ttl 64

# 配置隧道地址
ip addr add 10.0.0.1/30 dev tun_gre

# 启动接口
ip link set tun_gre up

# 添加路由
ip route add 192.168.2.0/24 dev tun_gre
```

**Linux B**

```bash
ip tunnel add tun_gre mode gre \
    local 198.51.100.2 \
    remote 203.0.113.1 \
    ttl 64

ip addr add 10.0.0.2/30 dev tun_gre

ip link set tun_gre up

ip route add 192.168.1.0/24 dev tun_gre
```

**测试**

```bash
ping 10.0.0.2

ip tunnel show

ip -d link show tun_gre

ip route show
```

GRE 使用 IP Protocol 47，需要在防火墙中放行。

注意不要将 GRE 和 TCP 47、UDP 47 混淆。

## 5.4 GRETAP 二层隧道搭建

GRETAP 和 GRE 的区别是，它可以承载完整的以太网帧。

因此，GRETAP 通常需要与 Linux Bridge 配合。

假设：

- A 的公网 IP：`203.0.113.1`
- B 的公网 IP：`198.51.100.2`
- 双方使用相同的二层网段：`192.168.100.0/24`

**Linux A**

```****
# 创建 GRETAP
ip link add gretap0 type gretap \
    local 203.0.113.1 \
    remote 198.51.100.2 \
    ttl 64

# 创建网桥
ip link add br0 type bridge

# 启动接口
ip link set gretap0 up
ip link set br0 up

# 将 GRETAP 加入网桥
ip link set gretap0 master br0

# 配置网桥 IP
ip addr add 192.168.100.1/24 dev br0
```

**Linux B**

```bash
ip link add gretap0 type gretap \
    local 198.51.100.2 \
    remote 203.0.113.1 \
    ttl 64

ip link add br0 type bridge

ip link set gretap0 up
ip link set br0 up

ip link set gretap0 master br0

ip addr add 192.168.100.2/24 dev br0
```

此时两个节点通过 GRETAP 建立了一个逻辑二层网络。

可以通过：

```bash
bridge link show
bridge fdb show
```

查看网桥端口和 MAC 地址转发表。

**注意：** 这只是两个网桥之间的基础实验。生产环境还需要考虑广播域扩张、环路、STP、MAC 学习、MTU 和二层安全等问题。若要让虚拟机加入这个二层网络，应将虚拟机的虚拟网卡接入对应的 Bridge。

## 5.5 SIT 隧道搭建

SIT 用于 IPv6 over IPv4。

**Linux A**

```bash
ip tunnel add tun_sit mode sit \
    local 203.0.113.1 \
    remote 198.51.100.2 \
    ttl 64

ip -6 addr add 2001:db8:1::1/64 dev tun_sit

ip link set tun_sit up

ip -6 route add 2001:db8:2::/64 dev tun_sit
```

**Linux B**

```bash
ip tunnel add tun_sit mode sit \
    local 198.51.100.2 \
    remote 203.0.113.1 \
    ttl 64

ip -6 addr add 2001:db8:1::2/64 dev tun_sit

ip link set tun_sit up

ip -6 route add 2001:db8:1::/64 dev tun_sit
```

这里示例的远端 IPv6 网络路由需要根据实际部署调整，避免把隧道接口所在的链路前缀与业务网段混淆。

防火墙需要放行 IP Protocol 41。

## 5.6 VXLAN 隧道搭建

VXLAN 与前面的 IPIP、GRE 不太一样。

它不仅需要创建隧道，还需要考虑 VNI 和二层网桥。

实验环境：

| 参数        | Linux A       | Linux B       |
| ----------- | ------------- | ------------- |
| Underlay IP | 203.0.113.1   | 198.51.100.2  |
| VNI         | 100           | 100           |
| UDP Port    | 4789          | 4789          |
| Overlay IP  | 192.168.100.1 | 192.168.100.2 |

这里采用静态单播 FDB 的方式，方便理解 VXLAN 的基本机制。

**Linux A**

```bash
# 创建 VXLAN 接口
ip link add vxlan100 type vxlan \
    id 100 \
    local 203.0.113.1 \
    remote 198.51.100.2 \
    dstport 4789 \
    nolearning

# 创建 Bridge
ip link add br0 type bridge

# 启动接口
ip link set vxlan100 up
ip link set br0 up

# 将 VXLAN 接口加入 Bridge
ip link set vxlan100 master br0

# 配置 Bridge IP
ip addr add 192.168.100.1/24 dev br0

# 配置远端 MAC 到 VTEP 的映射
bridge fdb append 00:00:00:00:00:00 \
    dev vxlan100 dst 198.51.100.2
```

**Linux B**

```bash
ip link add vxlan100 type vxlan \
    id 100 \
    local 198.51.100.2 \
    remote 203.0.113.1 \
    dstport 4789 \
    nolearning

ip link add br0 type bridge

ip link set vxlan100 up
ip link set br0 up

ip link set vxlan100 master br0

ip addr add 192.168.100.2/24 dev br0

bridge fdb append 00:00:00:00:00:00 \
    dev vxlan100 dst 203.0.113.1
```

这里的：

- `id 100`: 表示 VNI 为 100。
- `dstport 4789`: 表示 VXLAN 使用 UDP 4789 端口。
- `nolearning`: 表示关闭 VXLAN 自动学习，由我们通过 FDB 静态配置远端 VTEP 映射。

**测试**

Linux A：

```bash
ping 192.168.100.2
```

查看 VXLAN：

```bash
ip -d link show vxlan100

bridge fdb show

bridge link show
```

**VXLAN 实际部署还需要什么？**

上面的例子是最简单的静态单播 VXLAN。

生产环境还会涉及：

- MAC 地址学习。
- ARP / ND 抑制。
- BUM 流量（Broadcast、Unknown Unicast、Multicast）处理。
- EVPN 控制平面。
- 多 VTEP 管理。
- MTU 调整。

大规模数据中心通常会结合 BGP EVPN 管理 VXLAN 网络，而不是手工维护大量静态 FDB。

## 5.7 WireGuard 隧道搭建

WireGuard 非常适合两台 Linux 服务器之间建立安全隧道。

下面给出一个完整的基本流程。

**第一步：安装**

```bash
apt update

apt install wireguard -y
```

**第二步：生成密钥**

Linux A：

```bash
umask 077

wg genkey | tee private.key | wg pubkey > public.key
```

Linux B 同样执行。

分别查看：

```bash
cat private.key

cat public.key
```

注意：私钥不能泄露，公钥可以交给通信对端。

**第三步：配置 Linux A**

创建：

```bash
vim /etc/wireguard/wg0.conf
```

配置：

```bash
[Interface]
Address = 10.10.0.1/24
ListenPort = 51820
PrivateKey = A_PRIVATE_KEY

[Peer]
PublicKey = B_PUBLIC_KEY
Endpoint = 198.51.100.2:51820
AllowedIPs = 10.10.0.2/32, 192.168.2.0/24
PersistentKeepalive = 25
```

**第四步：配置 Linux B**

```bash
[Interface]
Address = 10.10.0.2/24
ListenPort = 51820
PrivateKey = B_PRIVATE_KEY

[Peer]
PublicKey = A_PUBLIC_KEY
Endpoint = 203.0.113.1:51820
AllowedIPs = 10.10.0.1/32, 192.168.1.0/24
PersistentKeepalive = 25
```

注意替换密钥占位符。

**第五步：启动隧道**

两端分别执行：

```bash
systemctl enable --now wg-quick@wg0
```

或者：

```bash
wg-quick up wg0
```

查看状态：

```bash
wg show

ip addr show wg0

ip route show
```

**第六步：测试**

A 端：

```bash
ping 10.10.0.2
```

B 端：

```bash
ping 10.10.0.1
```

还需要注意：

- 防火墙允许 UDP 51820。
- 两端开启必要的 IP 转发。
- 如果访问对端 LAN，需要确保路由和回程路由正确。
- 如果一端位于 NAT 后面，通常需要合理设置 Endpoint 和 PersistentKeepalive。

WireGuard 官方文档提供了原生 `ip link` 和 `wg` 的配置方法，也提供了 `wg-quick` 简化管理方式。

WireGuard

## 5.8 OpenVPN 隧道搭建

OpenVPN 的配置相对复杂，因为需要先准备 CA、服务器证书和客户端证书，或者使用其他受支持的认证机制。

这里先看最典型的 TUN 模式。

**服务端配置示例**

`server.conf`：

```bash
port 1194
proto udp

dev tun

server 10.8.0.0 255.255.255.0

ca ca.crt
cert server.crt
key server.key
dh none

tls-crypt ta.key

data-ciphers AES-256-GCM:CHACHA20-POLY1305

keepalive 10 120

persist-key
persist-tun

verb 3
```

证书、密钥文件需要提前通过 Easy-RSA 等工具生成，不能直接使用示例名称代替真实证书。

**客户端配置示例**

`client.ovpn`：

```bash
client

dev tun
proto udp

remote 203.0.113.1 1194

nobind

persist-key
persist-tun

remote-cert-tls server

ca ca.crt
cert client.crt
key client.key

tls-crypt ta.key

data-ciphers AES-256-GCM:CHACHA20-POLY1305

verb 3
```

**启动**

服务端：

```bash
openvpn --config server.conf
```

客户端：

```bash
openvpn --config client.ovpn
```

查看：

```bash
ip addr show tun0
```

服务端还需要：

- 开启 IP 转发。
- 配置防火墙。
- 配置客户端路由。
- 必要时配置 NAT。

OpenVPN 官方手册可进一步查阅 TUN/TAP、TLS 和路由配置细节。

## 5.9 IPsec 隧道搭建

Linux 下推荐通过 strongSwan 实现 IPsec VPN。

安装：

```bash
apt update

apt install strongswan -y
```

实际配置涉及：

- IKE SA。
- CHILD SA。
- IKEv2。
- ESP 加密算法。
- 认证方式。
- 两端的本地和远端子网。

例如，典型的站点到站点配置逻辑：

```bash
总部 LAN                  分部 LAN

192.168.1.0/24            192.168.2.0/24
      |                         |
      v                         v
  Gateway A                 Gateway B
      |                         |
      +-------- IPsec ----------+
```

可以采用 IKEv2 + ESP Tunnel Mode。

由于 strongSwan 的配置文件格式、认证方式和版本存在差异，建议把它作为一个独立实践章节学习，而不是直接套用一个未配置证书、身份和路由的简化命令。

## 5.10 SSH Tunnel 搭建

SSH 不需要额外安装 VPN 软件，通常只要 SSH 服务可用即可。

**本地端口转发**

```bash
ssh -L 3307:192.168.1.100:3306 \
    user@203.0.113.1
```

本地连接：

```bash
mysql -h 127.0.0.1 -P 3307
```

数据传输路径：

```bash
本地 MySQL Client
       |
       v
127.0.0.1:3307
       |
       v
SSH 加密连接
       |
       v
远端 SSH Server
       |
       v
192.168.1.100:3306
```

**远程端口转发**

```bash
ssh -R 8080:127.0.0.1:8080 \
    user@203.0.113.1
```

**SOCKS5 动态代理**

```bash
ssh -D 1080 user@203.0.113.1
```

配置浏览器或其他应用程序使用：

```bash
SOCKS5
127.0.0.1:1080
```

# 六、不同隧道技术的对比与选型

前面介绍了很多技术，实际使用时不应该只看协议名称，而应该先明确自己要解决什么问题。

## 6.1 核心技术对比

| 技术      | 网络层次   | 加密 | 配置复杂度 | 主要优势         |
| --------- | ---------- | ---- | ---------- | ---------------- |
| IPIP      | L3         | 无   | 低         | 简单、开销小     |
| GRE       | L3         | 无   | 低         | 通用封装、灵活   |
| GRETAP    | L2         | 无   | 中         | 二层透传         |
| SIT       | L3         | 无   | 低         | IPv6 过渡        |
| VXLAN     | L2 Overlay | 无   | 中高       | 大规模多租户     |
| Geneve    | Overlay    | 无   | 中高       | 扩展能力强       |
| IPsec     | L3         | 有   | 高         | 标准化安全 VPN   |
| WireGuard | L3         | 有   | 低         | 简洁、高性能     |
| OpenVPN   | L3/L2      | 有   | 中         | 跨平台、兼容性好 |
| SSH       | TCP 转发   | 有   | 低         | 端口级远程访问   |

## 6.2 根据需求选择

**场景一：两台 Linux 机器之间建立简单三层隧道**

推荐：GRE / IPIP

- 只需要 IPv4：IPIP。

- 需要更通用的网络层封装：GRE。

- 需要加密：考虑 WireGuard 或 GRE over IPsec。

**场景二：两个局域网通过公网安全互联**

推荐：WireGuard / IPsec

- 配置简单：WireGuard。

- 企业传统站点到站点 VPN：IPsec。

- 需要成熟的 TLS VPN 体系：OpenVPN。

**场景三：两个物理网络需要二层互通**

推荐：VXLAN / GRETAP

- 简单实验：GRETAP。

- 数据中心、大规模多租户：VXLAN。

**场景四：云计算、虚拟机跨主机通信**

推荐：VXLAN + EVPN

- Overlay 网络：VXLAN。

- 控制平面：BGP EVPN。

- 底层网络：三层 IP Underlay。

**场景五：只需要访问远程机器上的某个服务**

推荐：SSH Tunnel

不需要创建完整 VPN，只需要转发特定 TCP 端口。

**场景六：IPv6 需要穿越 IPv4 网络**

推荐：SIT

通过 IPv4 承载 IPv6 数据包。

## 6.3 代理/VPN/隧道区别

这几个概念在日常使用中经常混在一起，但实际上它们解决的问题不同。

| 技术 | 主要作用           | 工作对象         |
| ---- | ------------------ | ---------------- |
| 隧道 | 封装和承载数据     | 网络数据包或帧   |
| VPN  | 建立逻辑私有网络   | 网络连接         |
| 代理 | 代替客户端发起请求 | 应用层请求或连接 |
| NAT  | 修改 IP 地址和端口 | IP 数据包        |
| 路由 | 决定数据包的下一跳 | IP 数据包        |

举个例子：

假设你在家里使用软路由，希望访问一台位于云服务器上的内网机器。

可以采用不同方案：

**方案 A：WireGuard**

```log
家庭设备
   |
   v
ImmortalWrt
   |
   v
WireGuard
   |
   v
云服务器
   |
   v
目标内网
```

建立的是三层加密隧道。

**方案 B：SOCKS5 代理**

```log
浏览器
   |
   v
SOCKS5 代理
   |
   v
远端代理服务器
   |
   v
目标网站
```

主要是代理应用程序的网络请求。

**方案 C：SSH Tunnel**

```log
本地应用程序
   |
   v
本地端口
   |
   v
SSH 加密连接
   |
   v
远程服务
```

主要是 TCP 端口转发。

所以，虽然三者最终都可能表现为流量经过远端服务器，但底层工作方式完全不同。

# 七、实际搭建时必须注意的问题

这部分非常重要。很多时候隧道接口创建成功了，但是数据仍然无法正常通信，问题并不在隧道协议本身，而在网络转发和路由配置。

## 7.1 开启 Linux IP 转发

如果 Linux 机器只是自己使用隧道接口进行通信，不一定需要开启 IP 转发。

但是，如果它作为路由器，需要帮助其他设备转发数据，就必须开启：

```log
# 临时开启 IPv4 转发
sysctl -w net.ipv4.ip_forward=1

# 永久开启
echo "net.ipv4.ip_forward=1" \
    > /etc/sysctl.d/99-ip-forward.conf

sysctl --system
```

IPv6 转发：

```log
sysctl -w net.ipv6.conf.all.forwarding=1
```

## 7.2 MTU 问题

隧道封装会增加额外的协议头，导致实际可承载的原始数据长度变小。

例如：

普通以太网 MTU：

```log
1500 Bytes
```

IPIP：

```log
Outer IPv4 Header: 20 Bytes
Inner IP Packet:   1480 Bytes
```

GRE：

```log
Outer IPv4 Header: 20 Bytes
GRE Header:         4 Bytes
Inner Packet:    1476 Bytes
```

VXLAN over IPv4：

```log
Outer Ethernet: 14 Bytes
Outer IPv4:     20 Bytes
UDP:             8 Bytes
VXLAN:           8 Bytes
Inner Ethernet: 14 Bytes
```

其中，真正占用底层 IP MTU 的额外开销是：

\[ 20+8+8=36\text{ Bytes} \]

如果 Underlay MTU 为 1500，内层以太网帧的 IP MTU 通常需要考虑 1450 左右的限制。

实际值还需要考虑 VLAN、IPv6 外层头以及底层网络的其他封装。

可以使用：

```bash
ip link show

ip link set dev tun0 mtu 1400
```

排查 MTU 问题：

```bash
ping -M do -s 1400 10.0.0.2
```

这里 `-M do` 表示禁止 IPv4 分片，`-s` 指定 ICMP Payload 长度。还需要加上 IP 和 ICMP 头部计算完整报文长度。

## 7.3 路由与回程路由

隧道建立成功不代表两端网络已经互通。

例如：

```log
192.168.1.0/24
       |
       v
   Router A
       |
       v
    Tunnel
       |
       v
   Router B
       |
       v
192.168.2.0/24
```

A 端需要知道：

```log
192.168.2.0/24 -> Tunnel
```

B 端需要知道：

```log
192.168.1.0/24 -> Tunnel
```

而且两端都需要开启转发，并且 LAN 设备的默认网关或回程路由必须正确。

如果回程路由不正确，就可能出现：

- A 可以发送数据。
- B 能够收到数据。
- B 回复的数据无法正确返回 A。

## 7.4 NAT 环境问题

如果隧道端点处于 NAT 后面，需要额外考虑：

- 公网 UDP/TCP 端口映射。
- NAT 状态超时。
- NAT 穿透。
- 对端公网地址变化。
- Keepalive。

尤其是 GRE、IPIP 这种没有 TCP/UDP 端口的协议，普通家庭路由器的端口映射功能不一定支持，需要确认设备是否支持相应的 IP 协议转发。

WireGuard 使用 UDP，在 NAT 环境下通常更容易部署。

## 7.5 常用排查命令

建议整理到 Wiki 的一个独立小节。

| 命令               | 作用                |
| ------------------ | ------------------- |
| `ip link show`     | 查看网络接口        |
| `ip addr show`     | 查看 IP 地址        |
| `ip route show`    | 查看 IPv4 路由      |
| `ip -6 route show` | 查看 IPv6 路由      |
| `ip tunnel show`   | 查看 IPIP/GRE/SIT   |
| `ip -d link show`  | 查看隧道详细配置    |
| `ip neigh show`    | 查看邻居表          |
| `bridge fdb show`  | 查看二层 MAC 转发表 |
| `wg show`          | 查看 WireGuard 状态 |
| `tcpdump -ni eth0` | 抓取物理网卡流量    |
| `tcpdump -ni tun0` | 抓取隧道接口流量    |

特别推荐使用 tcpdump 观察封装过程：

```log
# 观察公网物理接口
tcpdump -ni eth0 'ip proto 47'

# 观察 IPIP
tcpdump -ni eth0 'ip proto 4'

# 观察 SIT
tcpdump -ni eth0 'ip proto 41'

# 观察 VXLAN
tcpdump -ni eth0 'udp port 4789'

# 观察 WireGuard
tcpdump -ni eth0 'udp port 51820'
```

通过同时抓取物理接口和隧道接口，可以直观理解封装和解封装过程。

# 八、建议的学习路线

如果你的目的是系统理解网络隧道，而不只是会使用某个 VPN 软件，我建议按照以下顺序学习。

1. **第一阶段：理解隧道的基本原理**

   学习：
   - OSI 七层模型。
   - IP 数据包结构。
   - 网络封装与解封装。
   - 路由表和下一跳。
   - Underlay 与 Overlay。

   实验：使用 tcpdump 观察普通 IP 数据包。

2. **第二阶段：学习三层隧道**

   学习：
   - IPIP。
   - GRE。
   - SIT。
   - Linux `ip tunnel`。

   实验：两台 Ubuntu 建立 IPIP 和 GRE 隧道，配置路由并互 ping。

3. **第三阶段：学习二层隧道**

   学习：
   - Ethernet Frame。
   - Linux Bridge。
   - VXLAN。
   - GRETAP。
   - FDB。
   - VTEP。

   实验：两台 Linux 通过 VXLAN 建立同一个二层网络。

4. **第四阶段：学习安全隧道**

   学习：
   - IPsec。
   - IKEv2。
   - WireGuard。
   - OpenVPN。
   - 密钥协商与加密认证。

   实验：使用 WireGuard 实现两台 Linux 的安全互联。

5. **第五阶段：学习实际网络架构**

   学习：
   - VXLAN + EVPN。
   - Kubernetes CNI。
   - OpenStack Neutron。
   - Site-to-Site VPN。
   - NAT 穿透。
   - MTU 与 MSS。

   实验：使用 VXLAN + Linux Bridge 构建一个简单的 Overlay 网络。

# 九、推荐参考资料

以下资料适合放在 Wiki 最后作为延伸阅读。

| 资料                                                                                                                                   | 重点内容                  |
| -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| [Linux ip-tunnel 手册](https://man7.org/linux/man-pages/man8/ip-tunnel.8.html?utm_source=chatgpt.com)                                  | IPIP、GRE、SIT 等隧道命令 |
| [Linux Foundation - Tunneling](https://wiki.linuxfoundation.org/networking/tunneling?utm_source=chatgpt.com)                           | Linux 隧道基础实践        |
| [RFC 2784 - GRE](https://www.rfc-editor.org/info/rfc2784/?utm_source=chatgpt.com)                                                      | GRE 协议格式和工作原理    |
| [RFC 7348 - VXLAN](https://www.rfc-editor.org/info/rfc7348/?utm_source=chatgpt.com)                                                    | VXLAN 协议格式、VNI、VTEP |
| [WireGuard Quick Start](https://www.wireguard.com/quickstart/?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com) | WireGuard 安装与配置      |
| [WireGuard Protocol](https://www.wireguard.com/protocol/?utm_source=chatgpt.com)                                                       | WireGuard 协议设计        |
| [OpenVPN 2.6 Reference Manual](https://openvpn.net/community-resources/reference-manual-for-openvpn-2-6/?utm_source=chatgpt.com)       | OpenVPN 配置手册          |
| [strongSwan Documentation](https://docs.strongswan.org/?utm_source=chatgpt.com)                                                        | IPsec/IKEv2 实践          |

# 十、最终总结：建立一张隧道技术知识地图

我认为学习隧道，最重要的是掌握下面这张知识关系图。

**隧道技术（Tunneling）**

通过封装和解封装构建逻辑网络

**L3 网络隧道**

- IPIP
- GRE
- SIT
- IPsec
- WireGuard

**L2 网络隧道**

- VXLAN
- GRETAP
- Geneve
- L2TP

**安全隧道**

- IPsec
- WireGuard
- OpenVPN
- SSH

**应用场景**

- VPN
- 数据中心
- 云计算
- 远程访问
- 网络互联

**Linux 实践**

iproute2 / ip link / ip tunnel / bridge / wg / tcpdump

**最后强调三个最值得记住的结论：**

1. 隧道的本质是封装，核心过程是 Encapsulation 和 Decapsulation。
2. IPIP、GRE 主要解决三层数据封装；VXLAN、GRETAP 主要解决二层网络扩展；WireGuard、IPsec、OpenVPN 重点解决安全通信。
3. 隧道只是构建网络连接的一种手段，真正实现业务互通，还需要正确配置路由、转发、防火墙、MTU 和回程路径。

# SSH 隧道详解

（SSH Tunneling）

SSH 隧道是 Linux 网络管理、远程开发、内网穿透中非常实用的一项技术。

它最核心的作用是：

**利用 SSH 已经建立的加密连接，将本地或远程机器的网络流量转发到另一台机器的指定端口，从而实现对原本无法直接访问的网络服务的访问。**

例如，你在 Windows 电脑上工作，远程 Linux 服务器上部署了一个 `dsh-web` 服务：

- Windows 电脑：无法直接访问服务器上的 `dsh-web`。
- Linux 服务器：可以通过 `127.0.0.1:8080` 访问 `dsh-web`。
- 服务器开放了 SSH 服务（22 端口）。
- 你希望在 Windows 浏览器中直接访问这个 Web 服务。

这时不需要额外开放 `dsh-web` 的端口，也不需要部署 VPN，只需要建立一条 SSH 隧道：

```log
Windows 浏览器
    |
    | http://127.0.0.1:18080
    |
    v
Windows 本地 18080 端口
    |
    | SSH 加密隧道
    |
    v
Linux SSH 服务（22）
    |
    | 转发到 127.0.0.1:8080
    |
    v
Linux dsh-web 服务
```

最终，你在 Windows 浏览器中访问：

```log
http://127.0.0.1:18080
```

实际上访问的就是远程 Linux 服务器上的 `dsh-web`。

下面从使用场景、工作原理、三种隧道类型、具体操作和常见问题几个方面介绍。

## 一、SSH 隧道主要解决什么问题？

**1.1 为什么需要 SSH 隧道？**

假设网络环境如下：

```log
**本地电脑（Windows）**
192.168.1.100
可以访问 SSH 服务器

**网络边界 / 防火墙**
只允许访问服务器 SSH 端口 22

**远程 Linux 服务器**
192.168.2.66
SSH 服务, 22 端口开放
dsh-web, 8080 端口不对外开放, 127.0.0.1:8080
```

这里存在一个问题：

虽然 Windows 可以 SSH 登录 Linux，但无法直接访问 Linux 的 `8080` 端口。

例如：

```bash
# SSH 登录成功
ssh root@192.168.2.66

# 但是本地无法直接访问
curl http://192.168.2.66:8080
```

原因可能是：

1. Linux 防火墙没有开放 8080 端口。
2. 云服务器安全组没有开放 8080 端口。
3. `dsh-web` 只监听 `127.0.0.1`，没有监听外部网卡。
4. 两台机器之间存在网络隔离。

SSH 隧道可以解决这个问题。

它不要求你直接开放 Web 服务端口，只需要能够建立 SSH 连接。

**1.2 SSH 隧道的主要使用场景**

| 使用场景          | 典型例子                   | 作用                       |
| ----------------- | -------------------------- | -------------------------- |
| 远程访问 Web 服务 | dsh-web、Jupyter、Grafana  | 将远程 Web 映射到本地      |
| 远程访问数据库    | MySQL、Redis、PostgreSQL   | 安全访问内网数据库         |
| 内网穿透          | 访问没有公网 IP 的服务器   | 通过 SSH 中转访问内网服务  |
| 反向访问本地服务  | 远程服务器访问本地开发服务 | 将本地端口映射到远程服务器 |
| 网络跳板          | 通过跳板机访问内网机器     | 穿越网络边界               |

尤其是在远程开发环境中，SSH 隧道很常见：

- Windows 访问 Linux 上的 Jupyter Notebook。
- 本地浏览器访问远程 TensorBoard。
- 本地数据库客户端访问远程 MySQL。
- 通过跳板机访问内网服务器上的 Web 服务。

## 二、SSH 隧道有哪几种类型？

SSH 隧道主要有三种：

1. 本地端口转发（Local Forwarding）：`-L`
2. 远程端口转发（Remote Forwarding）：`-R`
3. 动态端口转发（Dynamic Forwarding）：`-D`

它们都是通过 SSH 连接传输流量，但流量的发起方向、监听端口和转发目标不同。

**三种方式的核心区别**

1. 本地端口转发 **-L** (最常用)

   本地监听一个端口，访问这个端口的流量通过 SSH 转发到远程目标。
   `本地电脑 → SSH 服务器 → 目标服务`

2. 远程端口转发 **-R**

   远程 SSH 服务器监听一个端口，访问这个端口的流量通过 SSH 转发到本地目标。
   `远程机器 → SSH 隧道 → 本地服务`

3. 动态端口转发 **-D**

   本地启动 SOCKS 代理，应用程序可以通过它访问不同的远程目标。
   `本地应用 → SOCKS 代理 → SSH 服务器 → 目标地址`

先记住一个原则：

- 想把远程服务映射到本地：用 `-L`。
- 想把本地服务映射到远程：用 `-R`。
- 想让本地电脑通过远程服务器访问多个目标：用 `-D`。

接下来全部使用 `dsh-web` 举例。

## 三、本地端口转发（Local Forwarding，-L）

这是访问远程 `dsh-web` 最推荐的方式，也是 SSH 隧道最常见的使用方式。

**3.1 工作原理**

假设网络环境如下：

| 参数         | 地址           |
| ------------ | -------------- |
| 本地 Windows | 192.168.1.100  |
| 远程 Linux   | 192.168.2.66   |
| SSH 端口     | 22             |
| dsh-web 地址 | 127.0.0.1:8080 |
| 本地映射端口 | 18080          |

我们希望实现：

```log
Windows:18080  --->  Linux:127.0.0.1:8080
```

具体转发过程：

```log
**① Windows 浏览器**
# **127.0.0.1:18080**
发起 HTTP 请求

**② Windows SSH 客户端**
监听本地 18080 端口
本地端口转发入口
SSH 加密通道（TCP）

**③ Linux SSH Server**
解密并建立目标 TCP 连接

**④ Linux dsh-web**
# **127.0.0.1:8080**
处理 HTTP 请求并返回响应
```

这里有一个非常重要的知识点：

`-L` **后面指定的目标地址，是由远程 SSH 服务器所在一侧去访问的，而不是由 Windows 直接访问的。**

所以：`127.0.0.1:8080` 表示 Linux 服务器自身的 8080 端口。

**3.2 命令格式**

```log
ssh -L [本地监听地址:]本地端口:目标地址:目标端口 用户名@SSH服务器地址
```

例如：

```bash
ssh -L 18080:127.0.0.1:8080 root@192.168.2.66
```

参数解释：

| 参数           | 含义                          |
| -------------- | ----------------------------- |
| `-L`           | 启用本地端口转发              |
| `18080`        | Windows 本地监听端口          |
| `127.0.0.1`    | 远程 SSH 服务器一侧的目标地址 |
| `8080`         | dsh-web 服务端口              |
| `root`         | SSH 登录用户名                |
| `192.168.2.66` | SSH 服务器 IP                 |

执行后，SSH 会话保持运行。

此时打开 Windows 浏览器：

```bash
http://127.0.0.1:18080
```

就可以访问远程 `dsh-web`。

**3.3 实际操作步骤**

**第一步：确认远程 dsh-web 正常运行**

登录 Linux：

```bash
ssh root@192.168.2.66
```

检查服务端口：

```bash
ss -lntp | grep 8080
```

可能得到：

```bash
LISTEN 0 128 127.0.0.1:8080 0.0.0.0:*
```

也可以直接测试：

```bash
curl http://127.0.0.1:8080
```

如果返回正常的 HTTP 响应，说明 Web 服务正常。

**第二步：在 Windows 上建立 SSH 隧道**

打开 PowerShell、Windows Terminal 或 Git Bash：

```bash
ssh -N -L 18080:127.0.0.1:8080 root@192.168.2.66
```

这里多了一个 `-N` 参数。

它的作用是：

- 不执行远程 Shell 命令。
- 不进入远程交互式终端。
- 只建立 SSH 连接并维持端口转发。

**第三步：访问 Web 服务**

打开浏览器：

```bash
http://127.0.0.1:18080
```

**第四步：关闭 SSH 隧道**

回到运行 SSH 命令的终端，按：

```bash
Ctrl + C
```

隧道关闭，本地 18080 端口不再转发。

**3.4 几种常用变体**

**方式 A：后台运行**

Linux、macOS、Windows 自带 OpenSSH 的环境下，可以使用：

```bash
ssh -f -N \
    -L 18080:127.0.0.1:8080 \
    root@192.168.2.66
```

其中：

- `-f`：认证成功后转入后台。
- `-N`：不执行远程命令。
- 建议增加：`-o ExitOnForwardFailure=yes`

完整命令：

```bash
ssh -f -N \
    -o ExitOnForwardFailure=yes \
    -L 18080:127.0.0.1:8080 \
    root@192.168.2.66
```

注意：`ExitOnForwardFailure` 只能保证转发监听建立失败时退出，并不保证最终的 dsh-web 目标端口一定可用。

**方式 B：指定本地监听地址**

默认情况下，SSH 的本地转发端口只允许本机访问。

例如：

```bash
ssh -N \
    -L 0.0.0.0:18080:127.0.0.1:8080 \
    root@192.168.2.66
```

这样 Windows 局域网中的其他电脑也可以通过：

```bash
http://192.168.1.100:18080
```

访问 dsh-web。

但这也意味着本地网络中的其他设备可能访问该服务。没有必要时，不要使用 `0.0.0.0`，默认的本机监听更加安全。

## 四、远程端口转发（Remote Forwarding，-R）

与 `-L` 相反，`-R` 是让远程 SSH 服务器监听端口，然后将访问该端口的流量转发到本地电脑。

**4.1 工作原理**

假设：

- Windows 电脑上运行了一个 Web 服务，端口为 3000。
- Linux 服务器 IP 为 `192.168.2.66`。
- Linux 服务器可以 SSH 访问 Windows。
- Windows 没有公网 IP，Linux 无法直接访问 Windows 的 3000 端口。
- 你希望 Linux 服务器能够访问 Windows 上的 Web 服务。

那么可以建立反向隧道：

```log
Linux:18080
    |
    | SSH 隧道
    |
    v
Windows:127.0.0.1:3000
```

```log
**Linux 服务器**
# **127.0.0.1:18080**
远程监听端口

SSH 加密通道

**Windows SSH 客户端**
接收转发请求

**Windows 本地 Web 服务**
# **127.0.0.1:3000**
```

**4.2 命令格式**

```bash
ssh -R [远程监听地址:]远程端口:本地目标地址:本地目标端口 用户名@SSH服务器地址
```

在 Windows 上执行：

```bash
ssh -N -R 18080:127.0.0.1:3000 root@192.168.2.66
```

此时，在 Linux 服务器上执行：

```bash
curl http://127.0.0.1:18080
```

实际上访问的是 Windows 上的：

```bash
127.0.0.1:3000
```

注意：这里的 `127.0.0.1:3000` 是由 SSH 客户端所在的 Windows 机器访问的。

这与 `-L` 中目标地址的含义正好相反。

**4.3 让其他机器也能访问反向转发端口**

默认情况下，`-R` 在远程服务器上创建的监听端口通常只绑定到 loopback 地址，也就是：

```log
127.0.0.1:18080
```

如果希望 Linux 服务器的其他网卡也能访问，需要：

**第一步：修改 Linux 的 SSH 服务端配置**

编辑：

```bash
sudo vim /etc/ssh/sshd_config
```

设置：

```bash
GatewayPorts clientspecified
AllowTcpForwarding yes
```

检查配置并重启 SSH 服务：

```bash
sudo sshd -t
sudo systemctl reload sshd
```

不同 Linux 发行版的服务名可能是 `ssh` 而不是 `sshd`。

**第二步：建立反向隧道**

在 Windows 上执行：

```bash
ssh -N \
    -R 0.0.0.0:18080:127.0.0.1:3000 \
    root@192.168.2.66
```

这样远程服务器可以在所有接口上监听 18080 端口。

需要注意：

- `GatewayPorts` 必须允许客户端指定监听地址。
- 服务器防火墙也必须允许对应端口。
- 不建议无必要地把服务暴露给整个网络。

**4.4 典型使用场景**

`-R` 适合以下情况：

1. 本地开发电脑没有公网 IP，但是需要提供服务。
2. 远程服务器有公网 IP 或其他机器能够访问它。
3. 希望远程服务器访问本地开发服务。
4. 通过一台有公网访问能力的跳板机，向外提供本地服务的访问入口。

例如，本地运行了一个前端开发服务器：

```bash
npm run dev -- --host 127.0.0.1 --port 3000
```

使用 `-R` 就可以让远程服务器访问它。

## 五、动态端口转发（Dynamic Forwarding，-D）

前面两种方式都有一个共同点：

**建立隧道时，就需要指定目标服务器 IP 和端口。**

例如：

```log
-L 18080:127.0.0.1:8080
```

如果远程服务器上有很多 Web 服务：

```log
127.0.0.1:8080  dsh-web
127.0.0.1:6006  TensorBoard
127.0.0.1:8888  Jupyter
127.0.0.1:3000  前端服务
```

是不是每一个服务都需要建立一个 `-L`？

实际上可以使用 `-D`。

**5.1 工作原理**

`-D` 会在本地启动一个 SOCKS 代理服务器。

本地应用程序将网络请求发送到 SOCKS 代理，SSH 客户端再通过隧道把请求交给远程 SSH 服务器，由远程服务器连接最终目标。

```log
                 Windows
    +--------------------------------+
    |                                |
    | 浏览器                         |
    |    |                           |
    |    v                           |
    | SOCKS5 代理                    |
    | 127.0.0.1:1080                 |
    +----|---------------------------+
         |
         | SSH 加密隧道
         |
         v
    +-------------------------------+
    | Linux SSH Server              |
    |                               |
    | 根据 SOCKS 请求连接目标地址   |
    |                               |
    | 127.0.0.1:8080  dsh-web       |
    | 127.0.0.1:6006  TensorBoard   |
    | 127.0.0.1:8888  Jupyter       |
    +-------------------------------+
```

**5.2 建立动态隧道**

在 Windows 上执行：

```bash
ssh -N -D 1080 root@192.168.2.66
```

参数含义：

| 参数                | 含义                |
| ------------------- | ------------------- |
| `-D`                | 开启动态端口转发    |
| `1080`              | 本地 SOCKS 代理端口 |
| `root@192.168.2.66` | 远程 SSH 服务器     |

此时 Windows 上就有了一个 SOCKS 代理：

```log
127.0.0.1:1080
```

**5.3 配置浏览器**

以支持 SOCKS5 的浏览器代理设置为例：

```log
代理类型：SOCKS5
代理地址：127.0.0.1
代理端口：1080
```

然后在浏览器中访问：

```log
http://127.0.0.1:8080
```

浏览器会通过 SOCKS 代理向远程 SSH 服务器请求这个地址。

同样可以访问：

```log
http://127.0.0.1:6006
http://127.0.0.1:8888
http://127.0.0.1:3000
```

这些请求都经过同一个 SSH 隧道。

**特别注意：** 这里浏览器访问的 `127.0.0.1` 是 SOCKS 请求交给远程服务器解释的目标地址，而不是 Windows 自己的 loopback 地址。需要让浏览器确实通过 SOCKS 代理发送这些请求，并注意浏览器的 localhost 代理绕过规则。

**5.4 典型使用场景**

- 远程访问多个 Web 服务。
- 通过远程服务器访问它所在网络内的其他机器。
- 在本地电脑上使用远程服务器作为 SOCKS5 网络出口。
- 需要动态访问多个不同 IP 和端口，不想逐个配置 `-L`。

## 六、三种方式的对比与选择

前面介绍了三种 SSH 隧道，下面从实际工程使用角度进行比较。

| 对比项               | `-L` 本地转发   | `-R` 远程转发    | `-D` 动态转发     |
| -------------------- | --------------- | ---------------- | ----------------- |
| 监听端口位置         | 本地            | 远程             | 本地              |
| 目标地址由谁访问     | 远程 SSH 服务器 | 本地 SSH 客户端  | 远程 SSH 服务器   |
| 是否需要提前指定目标 | 是              | 是               | 否                |
| 转发协议             | TCP             | TCP              | SOCKS4/5 over TCP |
| 典型用途             | 访问远程服务    | 暴露本地服务入口 | 代理访问多个目标  |

**6.1 如何选择？**

结合 `dsh-web` 的例子：

推荐

**情况一：本地访问远程 dsh-web**

Windows 浏览器访问 Linux 上的 dsh-web。

```bash
ssh -N -L 18080:127.0.0.1:8080 root@192.168.2.66
```

浏览器访问 `http://127.0.0.1:18080`。

**情况二：远程访问本地 dsh-web**

Windows 上运行 Web 服务，希望 Linux 服务器访问。

```bash
ssh -N -R 18080:127.0.0.1:8080 root@192.168.2.66
```

Linux 访问 `http://127.0.0.1:18080`。

**情况三：本地访问远程多个服务**

需要同时访问 dsh-web、Jupyter、TensorBoard 等。

```bash
ssh -N -D 1080 root@192.168.2.66
```

浏览器或支持 SOCKS5 的客户端配置代理。

对你提出的远程访问 dsh-web 需求，我建议优先使用 `-L`。

## 七、SSH 隧道的其他实用操作

**创建方式（实用参数）**

```bash
ssh -N -f -L 18080:127.0.0.1:18080 user@server
- -N：不执行远程命令，只转发（隧道专用）
- -f：转到后台（配合 -N）
- -T：不分配伪终端
- -C：压缩（慢链路可选）
- -v：调试，看转发是否建立
- -o ExitOnForwardFailure=yes：转发失败就退出，避免“静默失效”
- -o ServerAliveInterval=30：每 30s 心跳，防 NAT/防火墙断链
- -o ServerAliveCountMax=3
```

**7.1 一个 SSH 连接转发多个端口**

如果你经常需要访问远程服务器上的多个服务，不需要为每个服务单独建立 SSH 连接。

例如：

```bash
ssh -N \
    -L 18080:127.0.0.1:8080 \
    -L 16006:127.0.0.1:6006 \
    -L 18888:127.0.0.1:8888 \
    root@192.168.2.66
```

这样就同时建立了三个映射：

| 本地地址          | 远程地址         | 服务        |
| ----------------- | ---------------- | ----------- |
| `127.0.0.1:18080` | `127.0.0.1:8080` | dsh-web     |
| `127.0.0.1:16006` | `127.0.0.1:6006` | TensorBoard |
| `127.0.0.1:18888` | `127.0.0.1:8888` | Jupyter     |

只需要维护一个 SSH 连接。

**7.2 配置 SSH config，简化命令**

如果经常使用 SSH 隧道，可以将参数写入 SSH 配置文件。

Windows 默认配置文件：

```log
C:\Users\你的用户名\.ssh\config
```

Linux 配置文件：

```log
~/.ssh/config
```

配置：

```log
Host dsh-web
    HostName 192.168.2.66
    User root
    Port 22

    LocalForward 18080 127.0.0.1:8080

    ServerAliveInterval 60
    ServerAliveCountMax 3
    ExitOnForwardFailure yes
```

之后只需要执行：

```bash
ssh -N dsh-web
```

就可以建立隧道。

其中：

- `Host`：自定义连接名称。
- `HostName`：远程服务器地址。
- `User`：登录用户。
- `Port`：SSH 端口。
- `LocalForward`：配置本地端口转发。候选：`LocalForward / RemoteForward / DynamicForward`
- `ServerAliveInterval`：每隔 60 秒发送一次保活消息。
- `ServerAliveCountMax`：连续三次未收到响应后断开。
- `ExitOnForwardFailure`：转发监听建立失败时退出。

如果需要多个端口，可以继续增加：

```bash
    LocalForward 16006 127.0.0.1:6006
    LocalForward 18888 127.0.0.1:8888
```

这种方式特别适合长期使用。

**7.3 通过跳板机建立 SSH 隧道**

实际工作中，可能存在这样的网络：

```log
Windows
   |
   | SSH
   v
跳板机（192.168.2.10）
   |
   | 内网访问
   v
目标服务器（10.10.10.20）
   |
   v
dsh-web（127.0.0.1:8080）
```

Windows 无法直接 SSH 登录目标服务器，但可以登录跳板机。

此时可以使用 `-J`：

```bash
ssh -N \
    -J root@192.168.2.10 \
    -L 18080:127.0.0.1:8080 \
    root@10.10.10.20
```

注意这里 `-L` 的目标 `127.0.0.1:8080` 是由最终目标服务器访问的，而不是跳板机访问的。

如果 dsh-web 实际运行在跳板机上，则应该调整最终 SSH 目标和转发目标，不能直接套用这条命令。

**7.4 如何检查 SSH 隧道是否建立成功？**

以 `-L` 为例：

```bash
ssh -N -L 18080:127.0.0.1:8080 root@192.168.2.66
```

在 Windows 上可以检查：

**方法一：检查本地监听端口**

PowerShell：

```bash
Get-NetTCPConnection -LocalPort 18080 -State Listen
```

或者：

```bash
netstat -ano | findstr :18080
```

**方法二：测试 HTTP 服务**

```bash
curl -v http://127.0.0.1:18080
```

如果返回正常的 HTTP 响应，说明整个转发链路工作正常。

**方法三：SSH 调试**

```bash
ssh -vvv -N \
    -L 18080:127.0.0.1:8080 \
    root@192.168.2.66
```

`-v` 可以输出调试信息，三个 `-v` 可以获得更详细的连接、认证和端口转发日志。

**7.5 常见问题**

| 现象                                      | 可能原因                       | 排查方式                            |
| ----------------------------------------- | ------------------------------ | ----------------------------------- |
| SSH 能连接，但浏览器无法访问              | dsh-web 没启动                 | 远程执行 `curl 127.0.0.1:8080`      |
| `Address already in use`                  | 本地映射端口被占用             | 更换 18081 等端口                   |
| `channel ... open failed: connect failed` | 远程目标端口无法连接           | 检查目标 IP、端口和服务状态         |
| SSH 连接断开后网页无法访问                | 隧道依赖 SSH 连接              | 保持 SSH 连接或配置自动重连         |
| `administratively prohibited`             | 服务端禁止 TCP 转发或用户受限  | 检查 `AllowTcpForwarding`、密钥限制 |
| `Connection refused`                      | 目标服务没有监听对应地址或端口 | 检查 `ss -lntp`                     |

特别注意一个容易混淆的地方：

```bash
ssh -L 18080:127.0.0.1:8080 root@192.168.2.66
```

即使 SSH 登录成功，也不代表远程 `127.0.0.1:8080` 一定能够连接。

SSH 连接建立和目标服务连接是两个不同阶段。

## 八、SSH 隧道的安全性和使用限制

**8.1 SSH 隧道是否加密？**

是的。

数据经过 SSH 通道时会进行加密，外部网络无法直接读取隧道中的 HTTP 请求内容。

但是要注意：

```log
浏览器
  |
  | HTTP 明文
  |
本地 SSH 客户端
  |
  | SSH 加密
  |
远程 SSH 服务端
  |
  | HTTP 明文
  |
dsh-web
```

也就是说，SSH 加密保护的是 SSH 客户端和 SSH 服务端之间的传输链路。

如果有更高的端到端安全要求，可以在 SSH 隧道之上再使用 HTTPS。

**8.2 SSH 隧道不是 VPN**

这是一个很重要的区别。

| 对比                 | SSH 端口转发          | VPN                  |
| -------------------- | --------------------- | -------------------- |
| 工作层面             | 主要是 TCP 端口转发   | 通常是 IP 层网络隧道 |
| 访问方式             | 指定端口或 SOCKS 代理 | 可以访问整个目标网络 |
| 是否需要配置虚拟网卡 | 通常不需要            | 通常需要             |
| 典型应用             | Web、数据库、开发服务 | 整个内网的网络访问   |
| 配置复杂度           | 较低                  | 相对较高             |

SSH 还支持 `-w` TUN/TAP 设备转发，但它和常见的 `-L`、`-R`、`-D` 端口转发不是同一种使用模式。

**8.3 需要注意的安全事项**

1. 不要随意使用 `0.0.0.0` 暴露本地转发端口。
2. 尽量使用 SSH 密钥认证，避免长期使用密码。
3. 不要将 SSH 私钥泄露给其他人。
4. 不要随意允许远程端口转发监听所有网卡。
5. 远程服务本身仍然需要做好身份认证和权限控制。

## 九、总结：建议掌握的命令

把下面这些命令整理到 Wiki 中，基本就覆盖了日常 SSH 隧道的主要使用方式。

| 需求              | 命令                                            |
| ----------------- | ----------------------------------------------- |
| 本地访问远程 Web  | `ssh -N -L 18080:127.0.0.1:8080 user@server`    |
| 远程访问本地 Web  | `ssh -N -R 18080:127.0.0.1:8080 user@server`    |
| 创建 SOCKS5 代理  | `ssh -N -D 1080 user@server`                    |
| 后台运行本地转发  | `ssh -f -N -L 18080:127.0.0.1:8080 user@server` |
| 同时转发多个端口  | 多次指定 `-L`                                   |
| 通过跳板机连接    | `ssh -J jump_user@jump_host ...`                |
| 查看 SSH 调试信息 | `ssh -vvv ...`                                  |

**官方参考资料**

- [OpenBSD SSH 手册](https://man.openbsd.org/ssh?utm_source=chatgpt.com)：SSH 命令参数、端口转发和动态代理。
- [OpenSSH ssh_config 配置手册](https://manpages.debian.org/unstable/openssh-client/ssh_config.5.en.html?utm_source=chatgpt.com)：SSH 客户端配置、连接保活和转发失败处理。
- [Oracle Linux：Setting Up Port Forwarding Over SSH](https://docs.oracle.com/en/operating-systems/oracle-linux/openssh/OL-OPENSSH.pdf?utm_source=chatgpt.com#page=30)：SSH 本地转发、动态转发的配置示例。

## 十、`-L/-R` 理解

SSH 隧道中一个很容易混淆的地方：

`-L` **和** `-R` **中的 Local、Remote，并不是按照「服务在哪里」来命名的，而是按照「SSH 连接的两端，端口监听发生在哪里」来命名的。**

另外，你说的「远端」实际上有两种含义：

1. 相对于你当前操作的电脑，另一台电脑是远端。
2. 相对于 SSH 连接，SSH Server 所在的机器是远端。

这两个概念不一定相同。

我们重新建立一套模型，逐步解释。

### 一、理解本地监听和远端监听

**1.1 先不考虑 SSH，只看端口监听**

假设有两台机器：

- Windows：你的个人电脑。
- Linux：远程开发服务器。

Windows 上启动一个 Web 服务：`Windows:3000`
Linux 上启动一个 Web 服务：`Linux:8080`

所谓端口监听，就是某台机器上的某个进程，在自己的网络协议栈上绑定一个 IP 和端口，等待其他程序建立 TCP 连接。

例如：

```log
# Windows 上
127.0.0.1:3000

# Linux 上
127.0.0.1:8080
```

它们分别在自己的机器上监听。

这里有个关键点：

**监听端口属于某一台具体的机器，而不是属于一条网络通道。**

例如：
Windows 上监听 18080 `Windows:18080`。那么 Linux 上即使能够访问 Windows，也不会自动拥有一个 `Linux:18080` 监听端口。

反过来也一样。

**1.2 SSH 隧道的本地监听和远端监听**

假设 Windows 主动 SSH 登录 Linux：

```bash
ssh root@192.168.2.66
```

我们约定：

```log
**Windows**
SSH Client
发起 SSH 连接的一端

SSH 连接

**Linux**
SSH Server
接受 SSH 连接的一端
```

此时：

- Windows 是 SSH 连接的本地端（Local）。
- Linux 是 SSH 连接的远端（Remote）。

因此：

| 命令 | 监听发生在哪里         |
| ---- | ---------------------- |
| `-L` | Windows，即 SSH Client |
| `-R` | Linux，即 SSH Server   |

这就是 Local 和 Remote 的真正含义。

**它们描述的是监听端口的位置，而不是目标服务的位置，也不是用户从哪台机器输入网址。**

**1.3 为什么监听在不同机器上？**

因为 SSH 隧道本质上就是在 SSH 连接两端建立 TCP 端口转发入口。

例如：

```bash
ssh -N -L 18080:127.0.0.1:8080 root@192.168.2.66
```

执行这条命令后：

Windows 上产生一个监听：

```bash
Windows:18080
```

当 Windows 上的程序访问：

```bash
127.0.0.1:18080
```

SSH 客户端接管这个连接，通过 SSH 隧道通知 Linux 端建立一个新的 TCP 连接：

```bash
Linux:127.0.0.1:8080
```

而 `-R` 则相反：

```bash
ssh -N -R 18080:127.0.0.1:3000 root@192.168.2.66
```

Linux 上产生一个监听：

```log
Linux:18080
```

当 Linux 上的程序访问：

```log
127.0.0.1:18080
```

SSH 服务端通过隧道通知 Windows 端建立连接：

```log
Windows:127.0.0.1:3000
```

所以，监听位置决定了哪台机器可以直接连接这个转发入口。

当然，如果将监听地址配置成 `0.0.0.0` 或其他网卡地址，其他有网络可达性的机器也可以访问这个入口。

### 二、用一个更直观的例子理解 -L 和 -R

我们暂时不考虑 dsh-web，而是使用两个更简单的场景。

假设：

- Windows 是你的办公电脑。
- Linux 是公司的远程开发服务器。
- Windows 上有一个文件服务。
- Linux 上有一个 Web 服务。

两台机器各有自己的服务。

```log
**Windows（你的电脑）**
192.168.1.100
**Windows 文件服务**
127.0.0.1:3000

SSH 连接

**Linux（远程服务器）**
192.168.2.66
**Linux Web 服务**
127.0.0.1:8080
```

我们分别看两种转发。

**2.1 -L：在 Windows 上开一个入口，访问 Linux 的服务**

执行：

```bash
# 在 Windows 上执行
ssh -N -L 18080:127.0.0.1:8080 root@192.168.2.66
```

此时：

```log
**Windows**
监听入口
# **127.0.0.1:18080**
你在 Windows 浏览器中输入这个地址

SSH 隧道

**Linux**
最终目标服务
# **127.0.0.1:8080**
```

你在 Windows 浏览器中输入：`http://127.0.0.1:18080`，就能访问 Linux 的 Web 服务。

为什么？

因为 Windows 的 18080 端口是 SSH 隧道的入口，访问这个入口的流量会通过 SSH 到达 Linux 的 8080 端口。

**2.2 -R：在 Linux 上开一个入口，访问 Windows 的服务**

现在换一个需求：

Windows 上运行了一个文件服务：

```log
Windows:127.0.0.1:3000
```

你希望 Linux 服务器能够访问它。

依然在 Windows 上执行 SSH 命令：

```bash
# 在 Windows 上执行
ssh -N -R 18080:127.0.0.1:3000 root@192.168.2.66
```

此时：

```log
**Windows**
最终目标服务
# **127.0.0.1:3000**

SSH 隧道

**Linux**
监听入口
# **127.0.0.1:18080**
```

在 Linux 上输入这个地址

现在你在 Linux 上执行：`curl http://127.0.0.1:18080`，就能访问 Windows 的文件服务。

这里特别注意：

- SSH 命令依然是在 Windows 上执行的。
- 但是监听端口在 Linux 上。
- 最终目标服务在 Windows 上。

所以 `-R` 的意思是：**在 SSH Server 一端创建监听入口。**

### 三、你提出的 dsh-web 场景，究竟混淆了什么？

我们回到你的例子。

假设：

```log
Windows：你的电脑
Linux：远程开发服务器

Linux 上运行 dsh-web：
127.0.0.1:8080
```

正常情况下，你希望 Windows 浏览器访问 Linux 的 dsh-web。

**3.1 方案一：Windows 发起 SSH，使用 -L**

这是最常见的方式。

```bash
# Windows 上执行
ssh -N -L 18080:127.0.0.1:8080 root@192.168.2.66
```

访问：

```log
Windows 浏览器：
http://127.0.0.1:18080
```

对应关系：

| 项目       | 所在机器       |
| ---------- | -------------- |
| SSH Client | Windows        |
| SSH Server | Linux          |
| 监听端口   | Windows:18080  |
| 最终服务   | Linux:8080     |
| 输入网址   | Windows 浏览器 |

**3.2 方案二：Linux 发起 SSH，使用 -R**

你提到的「在 Linux 上使用 -R，然后在 Windows 上输入也能工作」，实际上很可能是这个场景。

现在假设：

- Linux 上运行 dsh-web。
- Windows 上开启了 SSH Server。
- Linux 可以 SSH 登录 Windows。

注意，此时 SSH 连接方向反过来了！

```log
**Linux**
SSH Client
运行 dsh-web:8080

Linux 主动 SSH 连接 Windows

**Windows**
SSH Server
开启 SSH 服务
```

在 Linux 上执行：

```bash
ssh -N -R 18080:127.0.0.1:8080 user@192.168.1.100
```

这里：

- SSH Client：Linux。
- SSH Server：Windows。
- `-R`：在 Windows 上监听 18080。
- `127.0.0.1:8080`：由 Linux 访问，也就是 Linux 自己的 dsh-web。

于是：

```log
Windows 浏览器：
http://127.0.0.1:18080
```

就可以访问 Linux 上的 dsh-web。

```lob
## **这个场景的实际转发过程**

**Windows 浏览器**
127.0.0.1:18080
监听入口

**Windows SSH Server**
接收远程转发请求

SSH 加密通道

**Linux SSH Client**
负责连接最终目标

**Linux dsh-web**
127.0.0.1:8080
```

所以你之前的理解确实有一点混淆：**你把 SSH 连接中的 Local/Remote，理解成了你日常使用电脑时的本地/远程。**

当 SSH 连接方向反过来时，这两个概念也就反过来了。

### 四、你的第三个问题：-L 和 -R 能不能互换？

答案是：**可以实现相同的访问目标，但不是简单地把** `-L` **改成** `-R` **就行。**

我们用一个矩阵来彻底说明。

假设：

- A：Windows。
- B：Linux。
- A 和 B 都有 SSH 服务。
- 两台机器都可以访问自己的本地 Web 服务。
- 每次都允许选择合适的 SSH 连接发起方向。

**4.1 四种组合**

下面的命令都以 dsh-web 在 Linux:8080 为例，或者 Windows 服务在 Windows:3000 为例。

| 服务位置 | SSH 发起方向    | 使用方式 | 最终效果                |
| -------- | --------------- | -------- | ----------------------- |
| Linux    | Windows → Linux | `-L`     | Windows 访问 Linux 服务 |
| Linux    | Linux → Windows | `-R`     | Windows 访问 Linux 服务 |
| Windows  | Windows → Linux | `-R`     | Linux 访问 Windows 服务 |
| Windows  | Linux → Windows | `-L`     | Linux 访问 Windows 服务 |

注意：这里的「SSH 发起方向」非常重要。

我们逐个看。

1. **情况 A：服务在 Linux，使用 -L**

   ```bash
   # Windows 上执行
   ssh -L 18080:127.0.0.1:8080 root@Linux
   ```

   Windows 访问：`127.0.0.1:18080`

2. **情况 B：服务在 Linux，使用 -R**

   ```bash
   # Linux 上执行
   ssh -R 18080:127.0.0.1:8080 user@Windows
   ```

   Windows 访问：`127.0.0.1:18080`

   这两种都能实现 Windows 访问 Linux 服务，但 SSH 连接的发起方向不同。

3. **情况 C：服务在 Windows，使用 -R**

   ```bash
   # Windows 上执行
   ssh -R 18080:127.0.0.1:3000 root@Linux
   ```

   Linux 访问：`127.0.0.1:18080`

4. **情况 D：服务在 Windows，使用 -L**

   ```bash
   # Linux 上执行
   ssh -L 18080:127.0.0.1:3000 user@Windows
   ```

   Linux 访问：`127.0.0.1:18080`

可以看到，确实可以互换。
但是要记住：互换时，SSH 连接方向也要跟着改变。

### 五、最后总结：建立一个正确的思维模型

**SSH 隧道分析三步法**

1. **第一步：谁发起 SSH 连接？**

   确定 SSH Client 和 SSH Server。

   ```log
   SSH Client  --->  SSH Server
   ```

2. **第二步：希望在哪台机器上创建监听入口？**
   - SSH Client 上监听：使用 `-L`。
   - SSH Server 上监听：使用 `-R`。

3. **第三步：最终服务在哪里？**
   - 使用 `-L`：目标地址由 SSH Server 一侧访问。
   - 使用 `-R`：目标地址由 SSH Client 一侧访问。

**核心规律**

- **-L：Client 监听 → Server 访问目标**
- **-R：Server 监听 → Client 访问目标**

再强调一个容易忽略的细节：`-L` 和 `-R` 的目标地址，都是由负责访问目标的那一端去解析和连接的。因此，目标写 `127.0.0.1` 时，指的是对应机器自己的 loopback，而不是命令执行者一定是本机。
