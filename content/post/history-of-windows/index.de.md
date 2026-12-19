---
title: "Die Geschichte von Windows: von MS-DOS zur NT-Architektur"
description: "Wie sich Windows von der Kommandozeile zu einem modernen Betriebssystem auf NT-Basis entwickelte"
slug: "history-of-windows"
date: "2026-09-23T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "windows"
    - "microsoft"
    - "os"
    - "history"
---

Windows hat die Entwicklung des Personal Computing entscheidend geprägt. Weltweit wird es für Büroarbeit, PC-Spiele und Softwareentwicklung eingesetzt. Dieser Artikel zeichnet den Weg von der Kommandozeile über grafische Benutzeroberflächen bis zur NT-Architektur nach, auf der das moderne Windows aufbaut.

## 1. Die Anfänge: MS-DOS und die Entstehung von Windows

Um Windows zu verstehen, muss man mit MS-DOS beginnen. Anfang der 1980er-Jahre bediente man Personal Computer meist über eine zeichenbasierte Benutzeroberfläche (CUI), indem man Befehle über die Tastatur eingab. IBM bat Microsoft um ein Betriebssystem für den IBM PC. Microsoft lizenzierte 86-DOS, das von Seattle Computer Products entwickelt worden war, und arbeitete mit IBM an der Anpassung zu PC DOS 1.0. Später erwarb Microsoft die Rechte und lizenzierte das System als MS-DOS auch an Hersteller IBM-kompatibler PCs. Mit der Verbreitung dieser Rechner wurde MS-DOS zu einem weit verbreiteten PC-Betriebssystem.

Apple Lisa (1983) und Macintosh (1984) zeigten das Potenzial mausgesteuerter grafischer Benutzeroberflächen auf PCs. Microsoft hatte Windows jedoch bereits 1983 angekündigt; der Wettbewerb um grafische Oberflächen begann also vor dem Macintosh-Start.

### Windows 1.0 (1985)

Windows 1.0 erschien 1985 als grafische Betriebsumgebung, die auf MS-DOS lief. Fenster konnten nicht überlappen, sondern wurden nebeneinander angeordnet. Die Umgebung bot eine mausgesteuerte Oberfläche und begrenztes Multitasking für vorhandene MS-DOS-Programme; ihre Möglichkeiten waren jedoch gegenüber späteren Windows-Versionen eingeschränkt.

### Windows 2.0 (1987) und Windows 3.0 (1990)

Windows 2.0 ermöglichte überlappende Fenster und verbesserte damit die Bedienung der grafischen Oberfläche. Excel für Windows erschien 1987, Word für Windows folgte 1989. Diese Anwendungen trugen dazu bei, Windows auch für geschäftliche Aufgaben nutzbar zu machen.

Windows 3.0 unterstützte bei seiner Veröffentlichung 1990 VGA-Grafik und bot eine ausgefeiltere Benutzeroberfläche. Das Computer History Museum bezeichnet es als die erste kommerziell erfolgreiche Windows-Version. Seine Verbreitung trug dazu bei, Windows als grafische PC-Umgebung zu etablieren.

### Windows 3.1 (1992)

Windows 3.1 führte TrueType-Schriftarten ein. In Japan waren das Aufkommen von DOS/V und die Verbreitung von Windows Teil eines umfassenderen Wechsels zu gemeinsamen Plattformen. Auch im heimischen Markt, in dem NECs PC-9800-Serie mit ihrer eigenen Spezifikation stark positioniert war, deuteten sich Veränderungen an.

## 2. Eine Revolution: Windows 95 und der Beginn des Internetzeitalters

1995 gilt als eines der aufregendsten Jahre der Technologiebranche. Windows 95 stand im Mittelpunkt dieser Begeisterung.

### Eine völlig neue Benutzeroberfläche

Windows 95 ersetzte Programm- und Dateimanager durch Konzepte, die bis heute vertraut sind: Start-Schaltfläche, Taskleiste und Desktop. Dadurch konnten auch Einsteiger leichter Programme starten und Dateien verwalten.

### Plug and Play und der Wechsel zu 32 Bit

Windows 95 erweiterte die Unterstützung für Plug and Play (PnP). Die Technik sollte kompatible Geräte erkennen, Ressourcen konfigurieren und verfügbare Treiber automatisch laden. Das erleichterte das Hinzufügen unterstützter Peripheriegeräte, setzte aber kompatible Hardware und passende Treiber voraus. Außerdem baute Windows 95 die 32-Bit-Unterstützung aus und bot 32-Bit-Anwendungen präemptives Multitasking. Die Kompatibilität mit 16-Bit-Anwendungen blieb erhalten, sodass nicht alle Programme nach demselben Modell liefen.

### Verbindung mit dem Internet

Internet Explorer 1 lag der ersten Windows-95-OEM-Version bei; Internet Explorer 2 wurde anschließend mit OSR1 gebündelt. Die Browser-Bündelung trug dazu bei, den Webzugang auf PCs auszuweiten.

```mermaid
graph TD
    DOS["MS-DOS"] --> W95["Windows 95 (9x-Kernel)"]
    W95 --> W98["Windows 98"]
    W98 --> WME["Windows Me (letzte 9x-Version)"]
    VMS["VMS-OS-Konzepte"] --> NT["Windows NT (NT-Kernel)"]
    NT --> W2K["Windows 2000"]
    W2K --> WXP["Windows XP (Zusammenführung auf NT-Basis)"]
```

## 3. Das Ende der 9x-Reihe und der Aufstieg von NT

Nach dem Erfolg von Windows 95 entwickelte Microsoft zwei Produktfamilien parallel: die 9x-Reihe für Privatanwender und die NT-Reihe für Unternehmen.

### Windows 98 (1998) und Windows Me (2000)

Windows 98 baute Windows 95 aus, bot eine umfassendere USB-Unterstützung und band das Internet stärker ein, unter anderem über Active Desktop. Windows Me (Millennium Edition) ergänzte Funktionen für Privatanwender, etwa die Systemwiederherstellung und einen verbesserten Media Player.

Die 9x-Reihe führte die Kompatibilität mit bestehender Software einschließlich MS-DOS- und 16-Bit-Windows-Code fort. Windows 95 war stabiler als Windows 3.1, doch 16-Bit-Anwendungen teilten weiterhin denselben Adressraum und wurden kooperativ ausgeführt; 32-Bit-Anwendungen nutzten dagegen getrennte Adressräume und präemptive Planung. Fehler in Anwendungen oder Treibern konnten das gesamte System beeinträchtigen, sodass Stabilität eine Herausforderung blieb.

### Die Entwicklung von Windows NT

Windows NT (New Technology), erstmals 1993 veröffentlicht, folgte einem anderen Entwurf als die 9x-Reihe. Microsoft stellte David Cutler ein, der an der Entwicklung von DEC VMS beteiligt gewesen war, damit er die Entwicklung eines neuen portablen Betriebssystems leitete. Aus dieser Arbeit entstand Windows NT.

NT wurde als 32-Bit-Betriebssystem mit Speicherschutz, Sicherheitsfunktionen und Multiprozessor-Unterstützung entworfen; zugleich war es auf Portabilität zwischen verschiedenen Hardwareplattformen ausgelegt. Die Hardware-Anforderungen waren anfangs hoch und begrenzten den Einsatz auf Heim-PCs. Windows NT 4.0 erhielt eine Oberfläche ähnlich der von Windows 95. Im Februar 2000 stellte Microsoft Windows 2000 Professional, Server und Advanced Server weltweit bereit und deckte damit geschäftliche PCs und Server ab.

## 4. Windows XP und der Wechsel zur NT-Basis

2001 veröffentlichte Microsoft Windows XP in den Editionen Home Edition für Privatanwender und Professional für Unternehmen. Microsoft beschrieb das System damals als eine Möglichkeit, die Grundlage von Windows 2000 auf Heim-PCs zu bringen.

Als Produkt für Privatanwender folgte XP auf Windows Me. Technisch beruhte es jedoch wie Windows 2000 auf der NT-Familie und übernahm nicht den Me-Kernel. Sowohl Home Edition als auch Professional basierten auf NT und brachten diese Plattform auf Heim-PCs.

Windows XP bot die Oberfläche „Luna“, erweiterte Multimedia-Funktionen und Unterstützung für Digitalkameras und WLAN. Der erweiterte Microsoft-Support für Windows XP endete am 8. April 2014.

## 5. Sicherheit und Modernisierung: von Vista zu Windows 7

Während des Lebenszyklus von Windows XP arbeitete Microsoft weiter an der Sicherheit. Microsoft bezeichnete Service Pack 2 von 2004 als umfassende Maßnahme, um das standardmäßige Sicherheitsniveau von Windows zu erhöhen. Windows Vista ergänzte später Sicherheitsfunktionen wie UAC.

### Windows Vista (2006–2007)

Für Unternehmen wurde Windows Vista ab dem 30. November 2006 über Volumenlizenzen bereitgestellt; für Verbraucher erschien es am 30. Januar 2007.

Windows Vista sollte die Systemsicherheit unter anderem mit der Benutzerkontensteuerung (UAC) stärken und führte die durchscheinende Aero-Oberfläche ein. Manche Nutzer empfanden die UAC-Abfragen als störend; außerdem wurden die Hardware-Anforderungen kritisiert, weil sie einige damalige PCs ausbremsten. Vista pauschal als kommerziellen Misserfolg zu bezeichnen, wäre jedoch unzutreffend: Microsoft meldete, dass etwas mehr als ein Jahr nach dem Start über 140 Millionen Vista-Lizenzen installiert waren.

### Windows 7 (2009)

Windows 7 überarbeitete die Taskleiste und die Bedienung. Microsoft nannte schnellere Start-, Reaktivierungs- und Herunterfahrzeiten sowie ein verbessertes Energiemanagement als Schwerpunkte. Laut Microsoft waren bis Juli 2010 mehr als 175 Millionen Windows-7-Lizenzen verkauft; 2011 berichtete das Unternehmen zudem über Fortschritte bei der Einführung in Firmen.

## 6. Experimente mit Touch: von Windows 8 zu Windows 10

In den 2010er-Jahren machten Tablets wie Apples iPad und Smartphones die Touchbedienung zu einem wichtigen Trend.

### Windows 8 (2012) und Windows 8.1 (2013)

Windows 8 sollte Tablets und PCs näher zusammenbringen. Dafür entfiel die Start-Schaltfläche zugunsten einer kachelbasierten Vollbildoberfläche, die damals Modern UI hieß. Manche Nutzer klassischer PCs fanden diese Änderung verwirrend. Windows 8.1 brachte die Schaltfläche zurück und passte die Bedienung an; das konvergierte Design verlangte den Nutzern jedoch neue Interaktionsweisen ab.

### Windows 10 (2015)

Windows 10 behielt den klassischen Desktop bei und brachte das Startmenü zurück. Es unterstützte außerdem Touchfunktionen und integrierte virtuelle Desktops als Systemfunktion.

Microsoft kündigte an, Windows 10 als Dienst fortlaufend zu aktualisieren. Ursprünglich waren Funktionsupdates zweimal pro Jahr geplant; der Rhythmus änderte sich später. Der Support für Windows 10 Home und Pro endete am 14. Oktober 2025. Einige Editionen, etwa Long-Term-Servicing-Versionen, haben eigene Lebenszyklen.

WSL kam 2016 mit dem Anniversary Update zu Windows 10 und ermöglichte Linux-Befehlszeilenwerkzeuge unter Windows. Das spätere WSL 2 verwendet den Linux-Kernel. Funktionen und technische Umsetzung unterscheiden sich je nach Version. Entwickler können Windows- und Linux-Werkzeuge gemeinsam nutzen. Siehe den [WSL-Einrichtungsleitfaden](/de/p/wsl2-ultimate-development-setup-guide/).

## 7. Heute: Windows 11 und KI

Windows 11 wurde am 5. Oktober 2021 allgemein verfügbar. Viele Teile der Oberfläche, darunter Startmenü und Taskleiste, wurden überarbeitet; die Start-Schaltfläche befindet sich nun in der Mitte. Auch abgerundete Ecken kamen hinzu.

Microsoft ergänzt Windows 11 um KI-Funktionen. Die Copilot-App ist verfügbar; Copilot+ PCs bieten außerdem KI-Funktionen, die auf dem Gerät ausgeführt werden. Welche Funktionen verfügbar sind, hängt von Edition, Gerät, Region und Updates ab.

## Fazit

Windows begann als grafische Umgebung auf MS-DOS und entwickelte sich in mehr als drei Jahrzehnten zu einer umfangreichen Plattform, die weltweit eingesetzt wird.

Der Wechsel zur NT-Basis verbesserte viele der mit der 9x-Reihe verbundenen Stabilitätsprobleme und führte die Verbraucher- und Business-Editionen zusammen. Windows entwickelt sich mit Cloud-Diensten, KI und der Integration von Linux weiter.

Die Entwicklung von Windows spiegelt den Wandel der PC-Nutzung wider: Das System wurde angepasst und erweiterte seine Funktionen, während Kompatibilität erhalten blieb. Hinter alltäglichen Elementen wie der Start-Schaltfläche stehen die Entwürfe und die Arbeit vieler Entwickler, die sich mit den Herausforderungen ihrer Zeit befassten.
