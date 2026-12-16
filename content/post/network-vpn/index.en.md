---
title: "VPNs: How Encrypted Tunnels Work and What They Protect"
description: "A guide to VPN tunneling, encapsulation, and encryption, including HTTPS, provider visibility, and the limits of VPN protection."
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

## 1. Public Wi-Fi and VPN protection

Public Wi-Fi traffic is not automatically readable by everyone. HTTPS is widely used today and encrypts content between your device and a website, though risks such as fake hotspots, unencrypted connections, and compromised devices remain. A VPN (Virtual Private Network) creates an encrypted path between your device and a VPN server. It can protect the network segment up to that server; it does not make all communications invisible.

## 2. Three Magics That Make VPN Possible

A VPN literally builds a "virtual, private network in the public space of the internet". To achieve this, the following three main technologies are used.

### ① Tunneling (Securing the Path)
A VPN tunnel is a logical connection between your device and a VPN server, not a path that is invisible to every observer. Networks along the route can generally see the VPN endpoint and traffic metadata.

### ② Encapsulation (Hiding the Data)
Encapsulation wraps an original packet inside another packet addressed to the VPN server. This can hide the inner destination from intermediate networks, but the VPN server receives the traffic. A VPN provider may be able to associate your connection with destinations; what it can see depends on the VPN setup, HTTPS, DNS, and its policies. Outer metadata such as the VPN endpoint, timing, and traffic volume may remain visible.

### ③ Encryption (Protecting the Contents)
VPN protocols provide encryption and integrity checks, but protection depends on sound configuration, key management, implementation, and updates. Encryption protects content; it does not hide all metadata. HTTPS remains important.

```mermaid
graph LR
    User["Your computer"] -- "Encrypted tunnel" --> VPN_Server["Company's VPN server"]
    VPN_Server -- "Normal communication" --> Internal_Network["Internal network"]
    Observer["Network observer"] -. "Content encrypted; some metadata may remain visible" .-> User
```

## 3. Two Main Types of VPN

1. **Remote-access VPN** connects a user device to an organization’s network through a VPN gateway.
2. **Site-to-site VPN** connects networks at separate locations over an intervening network. It may cost less than a dedicated circuit, depending on capacity, service, and operating requirements.

## 4. Evolution of Protocols (Communication Rules)

Protocols differ in design and deployment. IPsec is a family of protocols used for site-to-site and remote access. OpenVPN is an open-source VPN implementation using TLS. WireGuard is a comparatively simple VPN protocol. Security and performance depend on configuration, authentication, maintenance, and access controls, not the name alone.

## 5. Conclusion

A VPN is one way to protect network access, and whether it is needed depends on the use case. It does not protect against a compromised device, phishing, excessive privileges, or flaws in the VPN service or configuration. Organizations should patch systems and combine MFA, least privilege, and network segmentation. For consumer VPNs, review the route your traffic takes and the provider’s privacy policy.

References: [FTC: Public Wi-Fi safety](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know) / [CISA: VPN limitations](https://www.cisa.gov/sites/default/files/2024-06/joint-guide-modern-approaches-to-secure-network-access-security-508c.pdf#page=4) / [WireGuard protocol](https://www.wireguard.com/protocol/)
