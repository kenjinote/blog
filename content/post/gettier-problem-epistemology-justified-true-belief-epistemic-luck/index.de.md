---
title: "Aus guten Gründen geglaubt und recht behalten – und doch kein Wissen?：Das Gettier-Problem und die Natur der Erkenntnis"
slug: "gettier-problem-epistemology-justified-true-belief-epistemic-luck"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags: ["Philosophie", "Erkenntnistheorie", "Gettier-Problem", "Wahre gerechtfertigte Meinung", "Epistemischer Zufall", "Moderne Philosophie", "KI-Erkenntnistheorie"]
categories: ["Philosophie"]
description: "Wie kann eine Überzeugung gut begründet und wahr sein, ohne Wissen zu sein? 1963 stellte Edmund Gettier in einem dreiseitigen Aufsatz die hinreichende Bedingung der Analyse des gerechtfertigten wahren Glaubens (JTB) infrage. Eine Analyse epistemischen Glücks, kausaler Theorien, Nozicks Wahrheitstracking und KI-Halluzinationen."
---

## Einleitung: Ein dreiseitiger Aufsatz stellt eine Wissensanalyse infrage

Im Alltag verwenden wir das Wort „Wissen“ mit unerschütterlicher Selbstverständlichkeit:
- „Ich weiß, dass es regnet“ (weil ich die Tropfen am Fenster sehe);
- „Ich weiß, dass Berlin die Hauptstadt Deutschlands ist“ (weil es eine verifizierte historische Tatsache ist);
- „Ich weiß, dass $2 + 2 = 4$ ist“ (weil es den Gesetzen der Arithmetik folgt).

Doch was bedeutet es philosophisch, wenn ein Subjekt $S$ eine Proposition $P$ wirklich <strong>weiß</strong>?
Platons *Theaitetos* prüft den Vorschlag, Wissen sei wahre Meinung mit einer Erklärung (logos); der *Menon* behandelt, wie wahre Meinungen durch Erklärung zu stabilem Wissen werden können. Das sind wichtige Vorläufer, aber nicht dieselbe moderne JTB-Formel, die 2.300 Jahre lang als Lehrsatz galt. Die JTB-Analyse wurde Mitte des 20. Jahrhunderts in Debatten über notwendige und hinreichende Wissensbedingungen ausgearbeitet; 1963 stellte Gettier ihre Hinlänglichkeit infrage.

Drei Bedingungen galten als notwendig und hinreichend:
1. <strong>Meinungsbedingung (Belief)</strong>: $S$ glaubt, dass $P$;
2. <strong>Wahrheitsbedingung (Truth)</strong>: $P$ ist objektiv wahr;
3. <strong>Rechtfertigungsbedingung (Justification)</strong>: $S$ verfügt über adäquate rationale Gründe oder Belege für $P$.

```mermaid
flowchart TD
    subgraph JTB ["Klassische Erkenntnisdefinition (JTB)"]
        direction LR
        J["Rechtfertigung (Justification)<br/>Vernünftige Gründe & Belege"] --- T["Wahrheit (Truth)<br/>Objektive Tatsache"]
        T --- B["Glaube (Belief)<br/>Subjektive Überzeugung"]
    end
    JTB ==>|Schnittmenge aller drei| K["Wissen (Knowledge)<br/>S weiß, dass P"]
```

Die JTB-Analyse wurde Mitte des 20. Jahrhunderts in Debatten über Wissensbedingungen erörtert. Im <strong>Juni 1963</strong> veröffentlichte der US-Philosoph <strong>Edmund L. Gettier (1927–2021)</strong> den Aufsatz *„Is Justified True Belief Knowledge?“*. Gettier zeigte anhand von Gegenbeispielen, dass eine Überzeugung gerechtfertigt und wahr sein kann, ohne Wissen zu sein.

---

## 1. Gettiers klassische Gegenbeispiele

### Fall 1: Smith, Jones und die zehn Münzen
Smith und Jones bewerben sich um dieselbe Stelle. Der Firmenchef versichert Smith, dass Jones die Stelle bekommen werde. Smith hatte zehn Minuten zuvor die zehn Münzen in Jones’ Tasche gezählt. Smith schließt logisch vollkommen korrekt:
> *(e) Der Mann, der den Job bekommt, hat zehn Münzen in der Tasche.*

Doch ohne Smiths Wissen bekommt er selbst die Stelle, nicht Jones. Außerdem hat Smith unbemerkt <strong>ebenfalls genau zehn Münzen</strong> in seiner Tasche.
Smiths Überzeugung *(e)* ist wahr, fest geglaubt und durch Zeugnis und Wahrnehmung gerechtfertigt. Doch wusste er es? <strong>Nein!</strong> Es war ein reiner Zufallstreffer.

---

### Fall 2: Der Ford und Brown in Barcelona

Smith hat starke Belege für die Annahme $(f)$, Jones besitze einen Ford: Soweit Smith sich erinnern kann, fuhr Jones stets einen Ford und bot ihm gerade erst eine Mitfahrt in einem Ford an. Smith weiß jedoch nicht, wo sich sein Freund Brown aufhält. Ausgehend von $(f)$ schließt Smith auf:
> <strong>$(h)$ Jones besitzt einen Ford, oder Brown ist in Barcelona.</strong>

Der Schluss von $(f)$ auf $(h)$ ist logisch gültig, daher ist Smiths Überzeugung von $(h)$ gerechtfertigt. Jones besitzt das Auto, das er gerade fährt, jedoch nicht; es ist ein Mietwagen. Und rein zufällig ist Brown tatsächlich in Barcelona, ohne dass Smith davon weiß. Somit ist $(h)$ wahr, von Smith geglaubt und gerechtfertigt. Trotzdem weiß Smith nicht, dass $(h)$ wahr ist: Die Wahrheit hängt von Browns unbekanntem Aufenthaltsort ab, nicht von Smiths Belegen zu Jones’ Autobesitz.

---
## 2. Eine einflussreiche Deutung: epistemischer Zufall (Epistemic Luck)

Gettiers klassischer Münzfall lässt sich als Zusammenspiel von <strong>Pech und Glück</strong> erklären:
1. <strong>Pech</strong>: Die Rechtfertigungsbasis schlägt heimlich fehl (Jones bekommt den Job nicht);
2. <strong>Glück</strong>: Ein unabhängiger Umstand macht die Aussage dennoch wahr (Smith hat zehn Münzen).
Nach dieser Deutung beruht die Wahrheit der Überzeugung auf einem Zufall und ist von ihrer Rechtfertigungsgrundlage entkoppelt. In manchen Analysen gilt diese Art von Zufall als Bedrohung für Wissen; welche Arten von Zufall mit Wissen unvereinbar sind, bleibt umstritten.

---

## 3. Debatten um eine vierte Bedingung

- <strong>Keine falschen Prämissen (No False Lemmas)</strong>: Die Regel gerät durch direkte Wahrnehmungsfälle wie die <strong>stehen gebliebene Uhr</strong> unter Druck (man blickt zufällig genau um 8:20 Uhr auf eine Uhr, die seit 24 Stunden stillsteht).
- <strong>Goldmans Kausaltheorie</strong>: Verlangt eine geeignete Kausalverbindung zwischen Tatsache und Überzeugung. Das Gedankenexperiment <strong>Scheunen-Attrappen (Fake Barn Country)</strong> zeigt die Grenzen seiner früheren Analyse: Henry blickt zufällig auf eine echte Scheune in einer Gegend mit vielen Attrappen.
- <strong>Nozicks Wahrheitstracking (Truth-Tracking)</strong>: Verlangt kontrafaktische Sensitivität: „Wäre $P$ falsch, würde $S$ nicht glauben, dass $P$.“

---

### 3.4 Internalismus und Externalismus

<strong>Internalismus</strong> und <strong>Externalismus</strong> sind Familien unterschiedlicher Ansätze dazu, was für Rechtfertigung und Wissen maßgeblich ist, keine zwei einheitlichen Lehrsätze. Einige internalistische Ansätze verlangen, dass die für eine Rechtfertigung relevanten Gründe oder Belege der Person durch Nachdenken oder Vernunft zugänglich sind. Einige externalistische Ansätze lassen Faktoren wie die Zuverlässigkeit eines Überzeugungsbildungsprozesses zählen, auch wenn die Person diese Faktoren nicht vollständig durch Selbstreflexion erfassen kann.

Der Gegensatz entstand nicht allein durch das Gettier-Problem; beide Familien umfassen verschiedene Varianten. [Überblick zu internalistischen und externalistischen Unterscheidungen](https://academic.oup.com/edited-volume/28233/chapter-abstract/213291819)

### 3.5 Knowledge First bei Timothy Williamson

Timothy Williamson schlägt in *Knowledge and Its Limits* (2000) einen alternativen Erklärungsansatz vor: Wissen soll nicht aus Überzeugung, Wahrheit und Rechtfertigung zusammengesetzt werden; vielmehr ist Wissen selbst ein grundlegender Begriff der Erkenntnistheorie. Wissen ist zudem faktiv: Wer etwas weiß, kann sich nicht irren. Überzeugung und Rechtfertigung werden von diesem Ausgangspunkt aus verstanden. Knowledge First ist eine einflussreiche Alternative, aber keine allgemein anerkannte Lösung des Gettier-Problems. [Williamsons Darstellung von Knowledge First](https://academic.oup.com/book/12538/chapter-abstract/162294855)

### 3.6 Duncan Pritchards Anti-Luck-Ansatz

Duncan Pritchard verteidigt einen Anti-Luck-Ansatz, dem zufolge Wissen <strong>Sicherheit (Safety)</strong> voraussetzt. Vereinfacht gesagt: In nahen möglichen Situationen, in denen eine Person auf ähnliche Weise dieselbe Überzeugung bildet, wäre diese Überzeugung nicht leicht falsch. Das unterscheidet sich von Nozicks Bedingung der <strong>Sensitivität</strong>, die fragt, ob die Person $P$ nicht geglaubt hätte, falls $P$ falsch wäre.

Pritchard verteidigt Sicherheit als <strong>notwendige, aber nicht hinreichende Bedingung</strong> für Wissen. Sicherheit allein ist also keine vollständige Definition; auch bleibt umstritten, welche möglichen Situationen als „nah“ gelten. Sein bescheidener Anti-Luck-Ansatz ist ein theoretischer Vorschlag, keine allgemein akzeptierte Definition. [Pritchards Verteidigung der Sicherheit](https://www.cambridge.org/core/books/abs/sensitivity-principle-in-epistemology/in-defence-of-modest-antiluck-epistemology/4BADF2C07E0A6B97E41C6C64F4952466)

## 4. Tugenderkenntnistheorie und KI-Erkenntnis

- <strong>Ernest Sosas AAA-Modell</strong>: Wahres Wissen ist wie ein meisterhafter Bogenschuss: nicht nur *treffend* (Accurate) und *gekonnt* (Adroit), sondern *adäquat* (Apt) – der Treffer muss dem eigenen Können geschuldet sein, nicht einer Windböe oder einer plötzlichen Änderung der Windrichtung. Das ist eine Antwort innerhalb der Tugenderkenntnistheorie, kein allgemein akzeptierter Abschluss der Debatte. Auf Überzeugungen übertragen heißt das: Genauigkeit bedeutet Wahrheit, Geschicklichkeit das Wirken einer kognitiven Kompetenz und Aptheit, dass die Überzeugung gerade dank dieser Kompetenz wahr ist. Sosa unterscheidet tierisches Wissen als apten Glauben von reflektivem Wissen, bei dem die Person diese Aptheit auch angemessen erkennen und verteidigen kann. [Sosas Aufsatz](https://media.philosophy.ox.ac.uk/assets/pdf_file/0018/909/A_VIRTUE_EPISTEMOLOGY.pdf)
- <strong>Große Sprachmodelle (LLMs)</strong>: Der Gettier-Vergleich ist eine Analogie, keine Diagnose aller Sprachmodelle: Eine richtige Antwort allein zeigt weder, ob das System Wissen besitzt, noch ob die Grundlage zuverlässig ist.

### Edward Craigs genealogischer Ansatz zum Wissensbegriff

In *Knowledge and the State of Nature* (1990) fragt Edward Craig nach der möglichen sozialen Funktion des Wissensbegriffs, statt zunächst nach notwendigen und hinreichenden Bedingungen zu suchen. In einem Gedankenexperiment über einen hypothetischen Naturzustand untersucht er, wie Menschen für Informationen auf andere angewiesen sein könnten. Craigs Hypothese zufolge hilft der Begriff „Wissen“, <strong>zuverlässige Informanten</strong> zu erkennen und weiterzuempfehlen. Wer zufällig richtig rät, bietet damit noch keine Gewähr für zuverlässige Auskünfte in anderen Fällen. Das ist eine philosophische Erklärung einer möglichen Funktion des Begriffs, keine belegte Geschichte seiner tatsächlichen Entstehung. [OUP-Buchbeschreibung](https://academic.oup.com/book/2660)

## 5. Das Gettier-Problem im Zeitalter der KI: Können Sprachmodelle wissen?

Sprachmodell-Ausgaben mit Gettier-Fällen zu vergleichen, ist eine Analogie und kein abschließendes Urteil darüber, ob Modelle Überzeugungen, Rechtfertigung oder Wissen haben. Eine richtige Antwort allein belegt nicht, dass ihre Grundlage zuverlässig ist.

Experimente zeigen, dass Erklärungen in Form einer „Gedankenkette“ einflussreiche Faktoren für eine Antwort auslassen oder sie nachträglich plausibel begründen können. Wie zuverlässig solche Erklärungen sind, variiert je nach Aufgabe und Bedingungen ([Turpin et al., 2023](https://arxiv.org/abs/2305.04388); [Lanham et al., 2023](https://arxiv.org/abs/2307.13702)). Deshalb sollten Quellen und Belege geprüft, Antworten bei veränderter Fragestellung getestet und bei risikoreichen Anwendungen unabhängig kontrolliert und menschlich überwacht werden. Die Befunde sind auf bestimmte Aufgaben und Modelle begrenzt und entscheiden nicht, ob Maschinen wissen können.

## Fazit

Gettiers Gegenbeispiele zeigen, dass gerechtfertigte wahre Überzeugung nicht für Wissen ausreicht. Welche zusätzlichen Bedingungen eine Wissensanalyse erfüllen muss, ist weiterhin umstritten; eine allgemein anerkannte Lösung gibt es nicht.
