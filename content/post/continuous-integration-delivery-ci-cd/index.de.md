---
title: "Die Evolution von CI/CD: Der Weg von Jenkins über GitHub Actions zu GitOps"
description: "Technologien, die Software-Releases zu einer 'langweiligen Aufgabe' machen. Eine Erkundung der Geschichte und Praxis von der Angst vor manuellen Deployments bis hin zu GitOps."
date: "2026-09-27T18:56:58+09:00"
slug: "continuous-integration-delivery-ci-cd"
categories: ["software-development", "devops"]
tags: ["tech", "devops", "ci-cd", "gitops", "automation"]
image: "eyecatch.jpg"
---

## Einleitung: Die "Angst" namens Deployment und Toil

Früher war ein Software-Release gleichbedeutend mit "Angst". Ingenieure versammelten sich nachts oder an Wochenenden, bedienten manuelle FTP-Clients und luden Dateien auf Server hoch. Lange Excel-Dateien namens "Handbücher" enthielten unzählige Prüfpunkte, und schon ein einziger Fehler konnte das System zum Stillstand bringen, was eine ganze Nacht Arbeit (Death March) für den Rollback bedeutete.

Dieses manuelle Deployment war das beste Beispiel für sogenannten "Toil" (unproduktive, sich wiederholende Arbeit). Toil verringert die Motivation der Ingenieure und raubt Zeit für Innovationen. In diesem Artikel werden wir die epische Reise vertiefen, wie CI/CD (Continuous Integration / Continuous Delivery) von den dunklen Zeiten des manuellen Deployments bis zum modernen GitOps gewachsen ist und die Welt der Softwareentwicklung grundlegend verändert hat.

## Kapitel 1: Extreme Programming (XP) und die Geburt von Continuous Integration

Continuous Integration (CI) ist eine Entwicklungspraxis, bei der Änderungen häufig integriert und jeweils durch Builds und Tests geprüft werden. Extreme Programming (XP), das Kent Beck und andere Ende der 1990er Jahre vorschlugen, ist ein bekanntes Beispiel, das diese Praxis für Teams verbreitete und formalisierte. Die Geschichte von CI lässt sich nicht allein XP zuschreiben.

Zu dieser Zeit war die sogenannte "Big Bang Integration" die vorherrschende Methode. Jeder Entwickler schrieb unabhängig voneinander über Wochen oder Monate hinweg Code, um schließlich am Ende den gesamten Code zusammenzuführen (zu integrieren). In diesem Moment brach jedoch fast immer ein "Sturm von Merge-Konflikten" aus. Allein die Identifizierung, wessen Änderung das System beschädigt hatte, verschwendete enorm viel Zeit.

XP versuchte dieses Problem durch "häufiges Integrieren" zu lösen. Entwickler mergen ihren Code mehrmals täglich in den Main-Branch und führen jedes Mal automatisierte Tests aus. Die Philosophie lautete: "Wenn etwas kaputt ist, bemerke es sofort und repariere es". Um dies in die Praxis umzusetzen, war jedoch ein Mechanismus unerlässlich, der Builds und Tests automatisierte und von jedem einfach ausgeführt werden konnte.

## Kapitel 2: Demokratisierung der Automatisierung durch Hudson (Jenkins)

Mitte der 2000er Jahre wurde "Hudson", später als "Jenkins" bekannt, als Werkzeug zur CI-Automatisierung weit verbreitet.

Hudson, entwickelt von Kohsuke Kawaguchi, erlangte als Java-basierter Open-Source-CI-Server explosive Beliebtheit. Das Bahnbrechende an Jenkins war sein starkes Plugin-Ökosystem. Es ermöglichte die nahtlose Integration aller möglichen Tools, wie Versionskontrollsysteme (Subversion oder Git), Build-Tools (Ant, Maven, Gradle), Test-Frameworks und sogar Benachrichtigungs-Tools (wie E-Mail und Slack).

```mermaid
graph TD
    A["Entwickler"] -- "Code committen" --> B["Git Repository"]
    B -- "Webhook" --> C["Jenkins Server"]
    C -- "Build ausführen" --> D["Kompilieren"]
    D -- "Erfolg" --> E["Automatisierte Tests"]
    E -- "Erfolg" --> F["Deployment vorbereiten"]
    E -- "Fehlschlag" --> G["Fehlermeldung"]
```

Jenkins verband über Plugins viele Werkzeuge und erleichterte Teams die Einführung automatisierter Builds und Tests. Gemeinsam sichtbare Build-Ergebnisse halfen außerdem, Fehler früher zu erkennen und zu beheben.

Allerdings hatte Jenkins auch seine Probleme. Server-Wartung und -Betrieb waren notwendig, und man konnte leicht in eine "Plugin-Hölle" geraten, in der Plugin-Abhängigkeiten immer komplexer wurden. Zudem wurden Konfigurationen oft über die GUI vorgenommen, was aus der Perspektive von Infrastructure as Code (IaC) unzureichend war.

## Kapitel 3: Fusion mit Containertechnologie (Docker)

Als Docker 2013 erschien, veränderte sich das Paradigma der Softwareentwicklung dramatisch. Die alte Ausrede "Auf meiner Maschine funktioniert es (It works on my machine)" gehörte durch die Containertechnologie der Vergangenheit an.

Die Kombination von CI/CD und Containern kann Umgebungen besser aufeinander abstimmen und die Reproduzierbarkeit von Auslieferungen verbessern. Das Verpacken einer Anwendung samt Bibliotheken und Laufzeitumgebungen in ein Image beseitigt nicht alle Unterschiede bei Host-Kernel, Hardware, Konfiguration oder externen Diensten. Container allein können Unterschiede zwischen Entwicklung, Test und Produktion nicht vollständig ausschließen.

Teams, die Container verwenden, können neben ausführbaren Dateien auch Container-Images als CI-Artefakte erstellen. Sie können die Images in einer Registry speichern und mit einem CD-Prozess in verschiedene Umgebungen verteilen und dort bereitstellen. Artefakte und Release-Verfahren unterscheiden sich je nach Projekt.

## Kapitel 4: GitHub Actions und verwaltete CI/CD-Runner

Cloudbasierte CI/CD-Dienste wie Travis CI und CircleCI verbreiteten sich als Alternativen, um den Aufwand für den Betrieb von Jenkins-Servern zu verringern. Später führte GitHub GitHub Actions ein. Die Wahl hängt von vorhandener Entwicklungsplattform, Anforderungen, Kosten und Betriebsmodell ab.

GitHub Actions ermöglicht Workflows, die auf Ereignisse in einem GitHub-Repository reagieren. Üblicherweise werden sie als YAML-Dateien in `.github/workflows` gespeichert. Jobs können auf GitHub-gehosteten oder selbstverwalteten Runnern laufen; Berechtigungen, Netzwerkzugriff und Umgebungsverwaltung hängen von der Konfiguration ab.

GitHub-gehostete Runner verringern den Bedarf, eigene Runner-Hosts zu warten. Bei selbstverwalteten Runnern bleiben Betrieb und Sicherheit der Hosts Aufgabe des Teams. Wiederverwendbare Actions lassen sich zu Pipelines kombinieren; zugleich sollten Teams Berechtigungen und Vertrauenswürdigkeit von Actions Dritter prüfen.

```mermaid
graph LR
    A["Pull Request"] -- "Auslöser" --> B["GitHub Actions"]
    B -- "Lint / Test" --> C["Status-Check"]
    C -- "Bestanden" --> D["Merge erlauben"]
    D -- "Merge" --> E["Produktions-Container bauen"]
```

## Kapitel 5: GitOps — Zustandsverwaltung mit einem Pull-Ansatz

GitOps ist eine Betriebspraxis, bei der der gewünschte Zustand verwalteter Systeme deklariert, von Agenten aus einer versionierten Quelle abgerufen und fortlaufend mit dem tatsächlichen Zustand abgeglichen wird. OpenGitOps beschreibt die Prinzipien als deklarativ, versioniert und unveränderlich, automatisch abgerufen sowie kontinuierlich abgeglichen. Ein Git-Repository kann die Quelle des gewünschten Zustands verwalteter Ressourcen sein; daraus folgt nicht, dass alle Systemdaten oder Geheimnisse in einem einzigen Git-Repository liegen müssen.

Deployments ohne GitOps-Agent können Änderungen von einer CI/CD-Pipeline aus auf die Zielumgebung anwenden. Eine solche Pipeline kann Zugangsdaten für die Umgebung enthalten; ihre Berechtigungen müssen daher verwaltet werden. Bei jedem Modell können manuelle Änderungen in Produktion eine Abweichung (Drift) zwischen deklarierter Konfiguration und tatsächlichem Zustand verursachen.

GitOps-Werkzeuge wie Argo CD und Flux können ein Pull-Modell umsetzen, bei dem Agenten den gewünschten Zustand abrufen und abgleichen.

1. **Deklarative Definition**: Deklarieren Sie den gewünschten Zustand verwalteter Infrastruktur und Anwendungen mit Kubernetes-Manifesten, Helm-Charts oder ähnlicher Konfiguration.
2. **Automatischer Abruf**: Ein GitOps-Agent ruft den gewünschten Zustand aus einer Quelle wie einem Git-Repository ab. Abrufintervall und Benachrichtigungsverfahren hängen von der Werkzeugkonfiguration ab.
3. **Kontinuierlicher Abgleich**: Wenn deklarierter und tatsächlicher Zustand voneinander abweichen, erkennt der Agent dies und versucht gemäß seiner konfigurierten Richtlinie, den gewünschten Zustand herzustellen. Die Synchronisierung kann fehlschlagen oder zusätzliche Freigaben oder Konfiguration erfordern.

```mermaid
graph TD
    A["Anwendungscode Git"] -- "CI Pipeline" --> B["Container Registry"]
    B -- "Image-Update" --> C["Manifest Git Repository"]
    D["Entwickler"] -- "Konfigurationsänderung Committen" --> C
    C -- "Überwachung (Pull)" --> E["ArgoCD (im Kubernetes Cluster)"]
    E -- "Zustand anwenden" --> F["Produktionsumgebung"]
    E -- "Selbstheilung" --> F
```

Mit GitOps können Teams Änderungen am gewünschten Zustand in Git prüfen und dokumentieren und sie anschließend durch den Abgleich der Agenten ausrollen. Zum Zurücksetzen können sie die gewünschte Konfiguration in Git auf einen früheren Zustand zurückstellen und erneut abgleichen. Das geschieht nicht zwingend sofort; Synchronisierungsfehler oder Datenbankänderungen können bedeuten, dass ein Git-Revert allein keine sichere Wiederherstellung ist.

## Fazit: Wie man Releases "langweilig" macht

Ausgereifte CI/CD- und GitOps-Praktiken sollen Releases durch überprüfbare und wiederholbare Verfahren planbarer machen.

Von manuellen FTP-Uploads und XP-Praktiken über Jenkins-Plugins und die Standardisierung von Umgebungen mit Docker bis zu verwalteten GitHub-Actions-Runnern und dem kontinuierlichen Abgleich durch GitOps-Agenten: Diese Veränderungen sollen manuelle Arbeit reduzieren und Entwicklern helfen, sich auf wertvolle Aufgaben zu konzentrieren.

Technologie und Betriebspraktiken werden sich weiter verändern. Wiederkehrende Arbeit zu automatisieren und unter Qualitätsprüfung Werte auszuliefern, bleiben nützliche Grundsätze für CI/CD.

## Referenzen

- [Docker Docs: Continuous integration with Docker](https://docs.docker.com/build/ci/)
- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [OpenGitOps: GitOps Principles](https://opengitops.dev/)
- [Argo CD: Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
