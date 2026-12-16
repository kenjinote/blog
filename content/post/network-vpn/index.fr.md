---
title: "VPN : fonctionnement des tunnels chiffrés et protection réelle"
description: "Présentation du tunneling, de l’encapsulation et du chiffrement VPN, avec HTTPS, les informations visibles par le fournisseur et les limites de protection."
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
    - "à distance"
---

## 1. Wi-Fi public et protection VPN

Le trafic d’un Wi-Fi public n’est pas automatiquement lisible par tous. HTTPS est aujourd’hui largement utilisé et chiffre le contenu entre l’appareil et le site, mais des risques subsistent : faux points d’accès, connexions non chiffrées ou appareils compromis. Un VPN (réseau privé virtuel) crée un chemin chiffré entre l’appareil et un serveur VPN. Il peut protéger le segment jusqu’à ce serveur, sans rendre toutes les communications invisibles.

## 2. Les 3 magies qui rendent le VPN possible

Le VPN construit littéralement un « réseau virtuel (Virtual) dédié à vous-même (Private) dans le lieu public qu'est Internet (Network) ». Pour y parvenir, les trois technologies suivantes sont principalement utilisées.

### ① Le tunneling (sécurisation du chemin)
Un tunnel VPN est une connexion logique entre l’appareil et un serveur VPN, et non un chemin invisible pour tous les observateurs. Les réseaux traversés peuvent généralement voir le serveur VPN et certaines métadonnées.

### ② L'encapsulation (dissimulation des données)
L’encapsulation place le paquet d’origine dans un autre paquet dont la destination externe est le serveur VPN. Le réseau intermédiaire peut ainsi ne pas voir la destination interne, mais le serveur VPN reçoit le trafic. Le fournisseur peut relier la connexion à ses destinations ; ce qu’il voit dépend du VPN, de HTTPS, du DNS et de ses règles. Des métadonnées telles que le point de terminaison, l’heure et le volume peuvent rester visibles.

### ③ Le cryptage (protection du contenu)
Les protocoles VPN assurent chiffrement et contrôle d’intégrité, mais la protection dépend de la configuration, des clés, de l’implémentation et des mises à jour. Le chiffrement protège le contenu, pas toutes les métadonnées. HTTPS reste important.

```mermaid
graph LR
    User["Votre ordinateur"] -->|"Tunnel crypté"| VPN_Server["Serveur VPN de l'entreprise"]
    VPN_Server -->|"Communication normale"| Internal_Network["Réseau interne"]
    Observateur["Observateur du réseau"] -. "Contenu chiffré ; certaines métadonnées peuvent rester visibles" .-> User
```

## 3. Les 2 principaux types de VPN

1. **VPN à accès distant** relie un appareil au réseau d’une organisation via une passerelle VPN.
2. **VPN intersites** relie les réseaux de plusieurs sites via un réseau intermédiaire. Il peut coûter moins cher qu’une liaison dédiée selon la capacité, le service et l’exploitation.

## 4. L'évolution des protocoles (règles de communication)

IPsec est une famille de protocoles utilisée pour relier des sites et pour l’accès distant. OpenVPN est une implémentation VPN libre utilisant TLS. WireGuard est un protocole VPN de conception relativement simple. La sécurité et les performances dépendent de la configuration, de l’authentification, de la maintenance et des contrôles d’accès, pas du nom seul.

## 5. Résumé

Un VPN est un moyen de protéger l’accès réseau ; son utilité dépend du contexte. Il ne protège ni contre un appareil compromis, ni contre l’hameçonnage, des privilèges excessifs ou des failles du service et de sa configuration. Les organisations doivent appliquer les mises à jour et associer MFA, moindre privilège et segmentation réseau. Pour un VPN grand public, vérifiez le trajet du trafic et la politique de confidentialité du fournisseur.

Références : [FTC : sécurité du Wi-Fi public](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know) / [CISA : limites des VPN](https://www.cisa.gov/sites/default/files/2024-06/joint-guide-modern-approaches-to-secure-network-access-security-508c.pdf#page=4) / [Protocole WireGuard](https://www.wireguard.com/protocol/)
