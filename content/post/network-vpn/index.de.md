---
title: "VPN: So funktionieren verschlüsselte Tunnel und was sie schützen"
description: "Ein verständlicher Überblick über VPN-Tunneling, Kapselung und Verschlüsselung sowie HTTPS, Einblicksmöglichkeiten des Anbieters und Schutzgrenzen."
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

## 1. Öffentliches WLAN und VPN-Schutz

Daten in öffentlichen WLANs sind nicht automatisch für alle lesbar. HTTPS ist heute weit verbreitet und verschlüsselt Inhalte zwischen Gerät und Website. Risiken wie gefälschte Hotspots, unverschlüsselte Verbindungen oder kompromittierte Geräte bleiben jedoch. Ein VPN (Virtual Private Network) baut einen verschlüsselten Weg zwischen Gerät und VPN-Server auf. Es kann den Abschnitt bis zu diesem Server schützen, macht aber nicht jede Kommunikation unsichtbar.

## 2. Die drei magischen Techniken zur Realisierung eines VPNs

Ein VPN baut, wie der Name schon sagt, "virtuell ein eigenes privates Netzwerk innerhalb des öffentlichen Raums des Internets" auf. Um dies zu erreichen, werden hauptsächlich die folgenden drei Technologien verwendet:

### ① Tunneling (Sicherung des Pfades)
Ein VPN-Tunnel ist eine logische Verbindung zwischen Gerät und VPN-Server, kein für alle Beobachter unsichtbarer Weg. Netze entlang der Route können normalerweise den VPN-Endpunkt und Metadaten sehen.

### ② Kapselung (Verbergen der Daten)
Die Kapselung verpackt ein ursprüngliches Paket in ein weiteres Paket mit dem VPN-Server als äußerem Ziel. Dadurch bleibt das interne Ziel für Zwischenstationen möglicherweise verborgen; der VPN-Server erhält den Datenverkehr jedoch. Ein VPN-Anbieter kann Verbindungen und Ziele einander zuordnen. Was sichtbar ist, hängt von VPN-Verfahren, HTTPS, DNS und den Richtlinien des Anbieters ab. Metadaten wie VPN-Endpunkt, Zeitpunkt und Datenmenge können sichtbar bleiben.

### ③ Verschlüsselung (Schutz des Inhalts)
VPN-Protokolle bieten Verschlüsselung und Integritätsprüfungen. Der Schutz hängt aber von Konfiguration, Schlüsselverwaltung, Implementierung und Aktualisierungen ab. Verschlüsselung schützt Inhalte, nicht sämtliche Metadaten. HTTPS bleibt wichtig.

```mermaid
graph LR
    User["Ihr Computer"] -->|"Verschlüsselter Tunnel"| VPN_Server["VPN-Server des Unternehmens"]
    VPN_Server -->|"Normale Kommunikation"| Internal_Network["Internes Netzwerk"]
    Beobachter["Beobachter im Netzwerk"] -. "Inhalte verschlüsselt; Metadaten können sichtbar bleiben" .-> User
```

## 3. Zwei Hauptarten von VPNs

1. **VPN mit Fernzugriff** verbindet ein Gerät über ein VPN-Gateway mit dem Unternehmensnetz.
2. **Standortvernetzungs-VPN** verbindet Netze verschiedener Standorte über ein dazwischenliegendes Netz. Je nach Kapazität, Dienst und Betrieb kann es günstiger als eine Standleitung sein.

## 4. Die Evolution der Protokolle (Kommunikationsregeln)

IPsec ist eine Protokollfamilie für Standortvernetzung und Fernzugriff. OpenVPN ist eine quelloffene VPN-Implementierung mit TLS. WireGuard ist ein vergleichsweise einfach gestaltetes VPN-Protokoll. Sicherheit und Leistung hängen von Konfiguration, Authentifizierung, Wartung und Zugriffskontrollen ab, nicht allein vom Namen.

## 5. Fazit

Ein VPN ist eine Möglichkeit, Netzwerkzugriffe abzusichern; ob es nötig ist, hängt vom Anwendungsfall ab. Es schützt nicht vor kompromittierten Geräten, Phishing, zu weitreichenden Berechtigungen oder Fehlern im VPN-Dienst und seiner Konfiguration. Unternehmen sollten Systeme aktualisieren und MFA, minimale Berechtigungen und Netzwerksegmentierung kombinieren. Bei Verbraucher-VPNs sollten Sie Datenweg und Datenschutzrichtlinien prüfen.

Quellen: [FTC: Sicherheit öffentlicher WLANs](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know) / [CISA: Grenzen von VPNs](https://www.cisa.gov/sites/default/files/2024-06/joint-guide-modern-approaches-to-secure-network-access-security-508c.pdf#page=4) / [WireGuard-Protokoll](https://www.wireguard.com/protocol/)
