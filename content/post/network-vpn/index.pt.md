---
title: "VPN: como funcionam os túneis criptografados e o que protegem"
description: "Um guia sobre tunelamento, encapsulamento e criptografia VPN, HTTPS, o que o provedor pode ver e os limites da proteção."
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

## 1. Wi-Fi público e proteção VPN

O tráfego em uma rede Wi-Fi pública não fica automaticamente legível para todos. HTTPS é amplamente usado e criptografa o conteúdo entre o dispositivo e o site, mas ainda há riscos, como pontos de acesso falsos, conexões sem criptografia e dispositivos comprometidos. Uma VPN (rede privada virtual) cria um caminho criptografado entre o dispositivo e um servidor VPN. Ela pode proteger o trecho até esse servidor, mas não torna toda comunicação invisível.

## 2. As 3 magias que tornam a VPN possível

A VPN constrói literalmente uma "rede (Network) virtual (Virtual) privada (Private) sua no espaço público da Internet". Para alcançar isso, as três principais tecnologias a seguir são usadas.

### ① Tunelamento (Garantindo o caminho)
Um túnel VPN é uma conexão lógica entre o dispositivo e um servidor VPN, não um caminho invisível para todos. As redes no percurso normalmente podem ver o endpoint VPN e alguns metadados.

### ② Encapsulamento (Ocultando os dados)
O encapsulamento coloca o pacote original dentro de outro, cujo destino externo é o servidor VPN. Isso pode ocultar o destino interno das redes intermediárias, mas o servidor VPN recebe o tráfego. O provedor pode associar a conexão aos destinos; o que ele consegue ver depende da VPN, de HTTPS, DNS e das políticas do provedor. Metadados como endpoint, horário e volume podem continuar visíveis.

### ③ Criptografia (Protegendo o conteúdo)
Protocolos VPN oferecem criptografia e verificações de integridade, mas a proteção depende da configuração, das chaves, da implementação e das atualizações. A criptografia protege o conteúdo, não todos os metadados. HTTPS continua importante.

```mermaid
graph LR
    User["O seu computador"] -- "Túnel criptografado" --> VPN_Server["Servidor VPN da empresa"]
    VPN_Server -- "Comunicação normal" --> Internal_Network["Rede interna"]
    Observador["Observador da rede"] -. "Conteúdo criptografado; alguns metadados podem permanecer visíveis" .-> User
```

## 3. Os 2 principais tipos de VPN

1. **VPN de acesso remoto** conecta um dispositivo à rede de uma organização por meio de um gateway VPN.
2. **VPN entre locais** conecta redes de locais distintos por uma rede intermediária. Pode custar menos que um circuito dedicado, dependendo da capacidade, do serviço e da operação.

## 4. A evolução dos protocolos (regras de comunicação)

IPsec é uma família de protocolos usada em conexões entre locais e acesso remoto. OpenVPN é uma implementação VPN de código aberto que usa TLS. WireGuard é um protocolo VPN de projeto relativamente simples. Segurança e desempenho dependem da configuração, autenticação, manutenção e controles de acesso, não apenas do nome.

## 5. Resumo

Uma VPN é uma forma de proteger o acesso à rede; a necessidade depende do caso de uso. Ela não protege contra dispositivos comprometidos, phishing, privilégios excessivos ou falhas no serviço e na configuração. Organizações devem atualizar os sistemas e combinar MFA, privilégio mínimo e segmentação de rede. Em VPNs para consumidores, verifique o trajeto do tráfego e a política de privacidade do provedor.

Referências: [FTC: segurança em Wi-Fi público](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know) / [CISA: limitações de VPN](https://www.cisa.gov/sites/default/files/2024-06/joint-guide-modern-approaches-to-secure-network-access-security-508c.pdf#page=4) / [Protocolo WireGuard](https://www.wireguard.com/protocol/)
