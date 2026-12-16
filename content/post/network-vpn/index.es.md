---
title: "VPN: cómo funcionan los túneles cifrados y qué protegen"
description: "Guía sobre tunelización, encapsulación y cifrado VPN, HTTPS, la información visible para el proveedor y los límites de protección."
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

## 1. Wi-Fi público y protección VPN

El tráfico de una red Wi-Fi pública no es automáticamente legible para cualquiera. HTTPS se usa ampliamente y cifra el contenido entre el dispositivo y el sitio web, aunque siguen existiendo riesgos como puntos de acceso falsos, conexiones sin cifrar y dispositivos comprometidos. Una VPN (red privada virtual) crea un trayecto cifrado entre el dispositivo y un servidor VPN. Puede proteger el tramo hasta ese servidor, pero no vuelve invisible toda comunicación.

## 2. Las 3 magias que hacen posible una VPN

Una VPN, como su nombre indica, construye "una red (Network) privada (Private) y virtual (Virtual) de uso exclusivo en un espacio público como Internet". Para lograr esto, se utilizan principalmente las siguientes tres tecnologías.

### ① Tunelización (Asegurando la ruta)
Un túnel VPN es una conexión lógica entre el dispositivo y un servidor VPN, no una ruta invisible para todos. Las redes del trayecto suelen poder ver el servidor VPN y ciertos metadatos.

### ② Encapsulación (Ocultando los datos)
La encapsulación introduce el paquete original dentro de otro cuyo destino exterior es el servidor VPN. Esto puede ocultar el destino interno a las redes intermedias, pero el servidor VPN recibe el tráfico. El proveedor puede relacionar la conexión con sus destinos; lo que puede observar depende de la VPN, HTTPS, DNS y sus políticas. Pueden seguir visibles metadatos como el servidor VPN, la hora y el volumen del tráfico.

### ③ Cifrado (Protegiendo el contenido)
Los protocolos VPN proporcionan cifrado y comprobaciones de integridad, pero la protección depende de la configuración, las claves, la implementación y las actualizaciones. El cifrado protege el contenido, no todos los metadatos. HTTPS sigue siendo importante.

```mermaid
graph LR
    User["Tu computadora"] -->|"Túnel cifrado"| VPN_Server["Servidor VPN de la empresa"]
    VPN_Server -->|"Comunicación normal"| Internal_Network["Red interna"]
    Observador["Observador de red"] -. "Contenido cifrado; algunos metadatos pueden quedar visibles" .-> User
```

## 3. Los 2 tipos principales de VPN

1. **VPN de acceso remoto** conecta un dispositivo con la red de una organización mediante una pasarela VPN.
2. **VPN entre sedes** conecta redes de distintas ubicaciones a través de una red intermedia. Puede costar menos que un circuito dedicado, según la capacidad, el servicio y la operación.

## 4. Evolución de los protocolos (Reglas de comunicación)

IPsec es una familia de protocolos usada para conectar sedes y dar acceso remoto. OpenVPN es una implementación VPN de código abierto que usa TLS. WireGuard es un protocolo VPN de diseño relativamente sencillo. La seguridad y el rendimiento dependen de la configuración, la autenticación, el mantenimiento y los controles de acceso, no solo del nombre.

## 5. Resumen

Una VPN es una forma de proteger el acceso a la red; su necesidad depende del caso. No protege frente a dispositivos comprometidos, phishing, permisos excesivos ni fallos del servicio o de su configuración. Las organizaciones deben actualizar los sistemas y combinar MFA, privilegio mínimo y segmentación de red. En las VPN de consumo, revise la ruta del tráfico y la política de privacidad del proveedor.

Referencias: [FTC: seguridad del Wi-Fi público](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know) / [CISA: límites de las VPN](https://www.cisa.gov/sites/default/files/2024-06/joint-guide-modern-approaches-to-secure-network-access-security-508c.pdf#page=4) / [Protocolo WireGuard](https://www.wireguard.com/protocol/)
