---
title: "VPN：加密隧道如何工作，以及它能保护什么"
description: "介绍 VPN 隧道、封装和加密，并说明 HTTPS、服务商可能看到的信息及 VPN 保护的局限。"
slug: "network-vpn"
date: "2026-09-23T10:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "network"
    - "vpn"
    - "security"
    - "remote"
    - "远程"
---

## 1. 公共 Wi-Fi 与 VPN 保护

公共 Wi-Fi 上的流量并不会自动对所有人可读。如今 HTTPS 已广泛使用，可加密设备与网站之间的内容；但伪造热点、未加密连接和设备被入侵等风险仍然存在。VPN（虚拟专用网络）会在设备与 VPN 服务器之间建立加密通道。它可以保护到该服务器为止的链路，但不会让所有通信都不可见。

## 2. 实现 VPN 的 3 个魔法

VPN 顾名思义，就是在“互联网这个公共场所中，构建一个虚拟的（Virtual）自己专用的（Private）网络（Network）”。为了实现这一点，主要使用了以下 3 种技术。

### ① 隧道技术（确保路径）
VPN 隧道是设备与 VPN 服务器之间的逻辑连接，并非对所有观察者都不可见的路径。沿途网络通常可以看到 VPN 服务器及部分元数据。

### ② 封装（隐藏数据）
封装会把原始数据包放入另一个数据包，外层目的地是 VPN 服务器。这可能让中间网络看不到内层目的地，但 VPN 服务器会收到流量。VPN 服务商可能将连接与访问目标关联起来；具体可见范围取决于 VPN、HTTPS、DNS 和服务商政策。VPN 端点、时间和流量大小等元数据仍可能暴露。

### ③ 加密（保护内容）
VPN 协议提供加密和完整性校验，但保护效果取决于配置、密钥管理、实现和更新。加密保护内容，不会隐藏所有元数据。HTTPS 仍然重要。

```mermaid
graph LR
    User["您的电脑"] -->|"加密的隧道"| VPN_Server["公司的 VPN 服务器"]
    VPN_Server -->|"普通的通信"| Internal_Network["公司内部网络"]
    Observer["网络观察者"] -. "内容已加密；部分元数据仍可能可见" .-> User
```

## 3. VPN 的 2 种主要类型

1. **远程访问 VPN** 通过 VPN 网关将用户设备连接到组织网络。
2. **站点间 VPN** 通过中间网络连接不同地点的网络。与专线相比可能更省成本，但取决于容量、服务和运维要求。

## 4. 协议（通信规则）的演进

IPsec 是用于站点互联和远程访问的一组协议。OpenVPN 是使用 TLS 的开源 VPN 实现。WireGuard 是设计相对简洁的 VPN 协议。安全性和性能取决于配置、认证、维护和访问控制，不能只看名称。

## 5. 总结

VPN 是保护网络访问的一种方式，是否需要取决于使用场景。它无法防止设备被入侵、网络钓鱼、权限过大或 VPN 服务及配置存在缺陷。组织应及时更新系统，并结合 MFA、最小权限和网络分段。使用个人 VPN 时，请查看流量路径和服务商的隐私政策。

参考：[FTC：公共 Wi-Fi 安全](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know) / [CISA：VPN 的局限](https://www.cisa.gov/sites/default/files/2024-06/joint-guide-modern-approaches-to-secure-network-access-security-508c.pdf#page=4) / [WireGuard 协议](https://www.wireguard.com/protocol/)
