# AI Research Framework

**Methodisches Framework für evidenzbasierte, nachvollziehbare und biasbewusste KI-Recherchen.**

[English version](README.en.md) · [Konzeptioneller Aufbau](docs/architecture.md)

> Erkenntnisse statt Munition gewinnen.

## Motivation

Generative Sprachmodelle können überzeugende Antworten liefern, obwohl Aussagen unzureichend belegt sind. Übermäßige Zustimmung (Sycophancy), Bestätigungsfehler und unklare Begriffe erschweren eine kritische Recherche.

Dieses eigeninitiierte Projekt formuliert ein methodisches Regelwerk, um solche Risiken bei der KI-gestützten Recherche systematisch zu adressieren.

## Methodischer Ansatz

| Komponente | Ziel |
| --- | --- |
| Semantic Alignment | Begriffe, Kontext und Anforderungen klären |
| Anti-Sycophancy | Unkritische Zustimmung vermeiden |
| Bias Prevention | Verzerrungen erkennen und hinterfragen |
| Evidence Classification | Fakten, Interpretationen und Hypothesen unterscheiden |
| Quality Gates | Aussagen, Gegenargumente und Unsicherheiten prüfen |
| Self-Correction | Schlussfolgerungen bei neuer Evidenz revidieren |

```mermaid
flowchart TD
    A[Fragestellung] --> B[Begriffs- und Anforderungsklärung]
    B --> C[Recherche und Analyse]
    C --> D[Evidenz- und Bias-Prüfung]
    D --> E{Qualitätsprüfung}
    E -->|Überarbeitung nötig| C
    E -->|Kriterien erfüllt| F[Ergebnis mit transparentem Evidenzstatus]
```

Das Diagramm beschreibt den angestrebten Ablauf, keine automatisierte Softwarepipeline.

## Dokumentation und Anwendung

- [Methodenhandbuch](docs/): ausführliche methodische Grundlagen.
- [Projektanweisungen](framework/): operatives Regelwerk für die Interaktion mit Sprachmodellen.
- [Konzeptioneller Aufbau](docs/architecture.md): Zusammenspiel der Komponenten und Grenzen.

Die Projektanweisungen können als Kontext in einer geeigneten LLM-Umgebung verwendet werden. Das Methodenhandbuch dient der Vertiefung. Ergebnisse müssen weiterhin unabhängig überprüft werden.

## Berufsrelevante Kompetenzen

Das Projekt dokumentiert die Auseinandersetzung mit Requirements Engineering, Prompt Engineering, analytischem Denken, konzeptionellem Systemdesign, Qualitätssicherung und technischer Dokumentation.

## Projektstatus und Grenzen

Konzeptionelles Dokumentationsprojekt, keine eigenständig ausführbare Software. Die Wirksamkeit der Regeln ist bislang nicht durch eine hier dokumentierte systematische empirische Evaluation nachgewiesen. Das Framework garantiert weder korrekte Aussagen noch vollständige Bias-Freiheit.

Ein möglicher nächster Schritt ist die reproduzierbare Evaluation anhand definierter Testfälle.
