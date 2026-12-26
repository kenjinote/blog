---
title: "Über Systemsicherheitsarchitektur: Entwurf einer robusten Architektur"
description: "Infrastrukturdesign, das defensive Programmierung und Zero Trust voraussetzt."
date: 2026-10-01T21:58:09+09:00
slug: system-architecture-security
categories:
  - technology
  - security
tags:
  - tech
  - security
  - architecture
  - software-development
image: eyecatch.jpg
---

In der modernen Systementwicklung ist Sicherheit kein nachträglicher Zusatz, sondern ein zentrales Element, das von der Anfangsphase des Entwurfs an integriert werden sollte. In diesem Artikel befassen wir uns eingehend mit den Best Practices für den Aufbau einer robusten Architektur, ausgehend von den Konzepten der defensiven Programmierung und "Zero Trust" bis hin zur Netzwerkisolation mit VPC, Edge-Schutz mit WAF, dem Prinzip der geringsten Privilegien (PoLP) mit IAM und der Datenverschlüsselung mit KMS.

## 1. Grundkonzepte der Zero-Trust-Architektur

Zero Trust gewährt allein aufgrund des Netzwerkstandorts kein Vertrauen. Authentifizierung und Autorisierung berücksichtigen Identität, Gerät, Ressource und Kontext. Die laufende Prüfung hängt von der Umsetzung ab.

## 2. Netzwerkisolation und mehrschichtige Verteidigung

### Logische Trennung durch VPC (Virtual Private Cloud)

Subnetze und Routen nach Aufgabe trennen und Verkehr mit Sicherheitsgruppen beschränken. Ein öffentlicher ALB empfängt Clientanfragen. Ein öffentlicher NAT-Gateway ermöglicht ausgehende Verbindungen privater Subnetze. Datenbankzugriff auf benötigte Anwendungen begrenzen.

### Edge-Schutz durch WAF (Web Application Firewall)

AWS WAF wird einer unterstützten Ressource wie ALB oder CloudFront zugeordnet und prüft HTTP(S)-Anfragen anhand konfigurierter Regeln. Ratenbasierte Regeln begrenzen übermäßige Anfragen. Anwendungsschutz und DDoS-Schutz erfordern weitere Maßnahmen.

## 3. IAM und das Prinzip der geringsten Privilegien (PoLP)

Für Workloads temporäre Zugangsdaten über IAM-Rollen verwenden. Langfristige Schlüssel gehören nicht in den Code. GetObject und PutObject nur für den benötigten S3-Präfix erlauben. Vertrauens- und Berechtigungsrichtlinien prüfen.

## 4. Datenschutz: Data at Rest und Data in Transit

Um die Vertraulichkeit und Integrität von Daten zu wahren, muss sowohl im Ruhezustand (Data at Rest) als auch während der Übertragung (Data in Transit) eine angemessene Verschlüsselung angewendet werden.

### Data at Rest (Verschlüsselung gespeicherter Daten)

Verschlüsselung gespeicherter Daten nach Dienst und Anforderungen konfigurieren. Bei der Umschlagverschlüsselung schützt ein Datenschlüssel die Daten und ein KMS-Schlüssel den Datenschlüssel. Die Rotation des KMS-Schlüssels ersetzt bestehende Datenschlüssel nicht automatisch.

### Data in Transit (Verschlüsselung von Kommunikationsdaten)

Datenverkehr mit TLS schützen und Zertifikate prüfen. Wenn unterstützt, TLS 1.3 bevorzugen, bei Bedarf sicheres TLS 1.2 nutzen. Auch Verkehr im VPC nach Anforderungen verschlüsseln.

## 5. Visualisierung der Architektur

```mermaid
flowchart TD
    Client["Client"]
    WAF["AWS WAF"]
    subgraph VPC["VPC"]
        ALB["Application Load Balancer"]
        App["Application / private subnet"]
        DB["Database / restricted subnet"]
        ALB -->|Route| App
        App -->|TLS| DB
    end
    Client -->|HTTPS| ALB
    WAF -.->|Web ACL association| ALB
    App -->|Temporary credentials| STS["AWS STS / IAM role"]
    App -->|Key operations| KMS["AWS KMS"]
```

## 6. Konsequente defensive Programmierung

Neben den Sicherheitseinstellungen der Infrastruktur muss auch der Anwendungscode selbst den Prinzipien der defensiven Programmierung folgen.

1.  **Eingabevalidierung**: Alle externen Eingaben (Benutzereingaben, API-Antworten, das Lesen von Dateien) werden als nicht vertrauenswürdig behandelt, und es wird eine strikte Validierung in Form einer Whitelist durchgeführt.
2.  **Sichere Standardwerte**: Anfangswerte für Systemeinstellungen und Variablen beginnen im sichersten Zustand (z. B. Zugriff verweigert, Funktion deaktiviert) und erweitern Berechtigungen nur, wenn sie ausdrücklich gewährt werden.
3.  **Angemessene Fehlerbehandlung**: Fehlermeldungen dürfen keine Stack-Traces oder Informationen enthalten, die auf interne Strukturen schließen lassen (z. B. Datenbankschema-Informationen). Dem Benutzer wird eine generische Fehlermeldung zurückgegeben, und detaillierte Protokolle werden nur in einer sicheren zentralen Protokollinfrastruktur aufgezeichnet.

Zusätzlich zur Validierung parametrisierte SQL-Abfragen und kontextgerechte HTML-Ausgabekodierung verwenden. Keine Geheimnisse protokollieren.

## Fazit

Eine robuste Systemarchitektur ist nicht einfach durch die Einführung eines einzelnen Sicherheitstools abgeschlossen. Sie wird erst durch die Kombination einer mehrschichtigen Verteidigung (Defense in Depth) realisiert, wie z. B. Netzwerkkontrolle mit VPC, Perimeter-Verteidigung mit WAF, Durchsetzung von minimalen Privilegien mit IAM, Datenverschlüsselung mit KMS und defensiver Programmierung.

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
