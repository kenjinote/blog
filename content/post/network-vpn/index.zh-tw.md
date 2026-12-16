---
title: "VPN：加密通道如何運作，以及它能保護什麼"
description: "介紹 VPN 隧道、封裝與加密，並說明 HTTPS、業者可能看見的資訊，以及 VPN 保護範圍的限制。"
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
---

## 1. 公用 Wi-Fi 與 VPN 保護

公用 Wi-Fi 上的流量並不會自動讓所有人讀取。如今 HTTPS 已廣泛使用，可加密裝置與網站之間的內容；但偽造熱點、未加密連線及裝置遭入侵等風險仍然存在。VPN（虛擬私人網路）會在裝置與 VPN 伺服器之間建立加密通道。它可以保護到該伺服器為止的鏈路，但不會讓所有通訊都不可見。

## 2. 實現 VPN 的 3 個魔法

VPN 顧名思義，就是在「網際網路這個公共場所，建立虛擬的 (Virtual) 專屬 (Private) 網路 (Network)」。為了實現這點，主要使用了以下 3 種技術。

### ① 隧道技術（確保路徑）
VPN 隧道是裝置與 VPN 伺服器之間的邏輯連線，並非對所有觀察者都不可見的路徑。沿途網路通常可看見 VPN 伺服器及部分中繼資料。

### ② 封裝（隱藏資料）
封裝會把原始封包放進另一個封包，外層目的地是 VPN 伺服器。這可能讓中間網路看不到內層目的地，但 VPN 伺服器會收到流量。VPN 業者可能將連線與存取目標關聯；實際可見範圍取決於 VPN、HTTPS、DNS 及業者政策。VPN 端點、時間和流量大小等中繼資料仍可能曝光。

### ③ 加密（保護內容）
VPN 協定提供加密與完整性檢查，但保護效果取決於設定、金鑰管理、實作和更新。加密保護內容，不會隱藏所有中繼資料。HTTPS 仍然重要。

```mermaid
graph LR
    User["您的電腦"] -- "加密的隧道" --> VPN_Server["公司的 VPN 伺服器"]
    VPN_Server -- "一般通訊" --> Internal_Network["公司內部網路"]
    Observer["網路觀察者"] -. "內容已加密；部分中繼資料仍可能可見" .-> User
```

## 3. VPN 的 2 種主要類型

1. **遠端存取 VPN** 透過 VPN 閘道將使用者裝置連接到組織網路。
2. **據點間 VPN** 透過中間網路連接不同地點的網路。相較專線可能較省成本，但取決於容量、服務和維運需求。

## 4. 協定（通訊規則）的進化

IPsec 是用於據點互連和遠端存取的協定組。OpenVPN 是使用 TLS 的開源 VPN 實作。WireGuard 是設計相對簡潔的 VPN 協定。安全性和效能取決於設定、驗證、維護和存取控制，不能只看名稱。

## 5. 總結

VPN 是保護網路存取的一種方式，是否需要取決於使用情境。它無法防止裝置遭入侵、網路釣魚、權限過大，或 VPN 服務及設定有缺陷。組織應及時更新系統，並結合 MFA、最小權限和網路分段。使用個人 VPN 時，請查看流量路徑與業者的隱私政策。

參考：[FTC：公用 Wi-Fi 安全](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know) / [CISA：VPN 的限制](https://www.cisa.gov/sites/default/files/2024-06/joint-guide-modern-approaches-to-secure-network-access-security-508c.pdf#page=4) / [WireGuard 協定](https://www.wireguard.com/protocol/)
