# AI Research Framework

**Methodisches Framework für evidenzbasierte, nachvollziehbare und biasbewusste KI-Recherchen, Analysen und Entscheidungsprozesse.**

[English version](README.en.md) · [Konzeptioneller Aufbau](docs/architecture.md)

> Erkenntnisse statt Munition gewinnen.

## Motivation

Generative Sprachmodelle können überzeugende Antworten liefern, obwohl Aussagen unzureichend belegt sind. Übermäßige Zustimmung (Sycophancy), Bestätigungsfehler, unklare Begriffe und unausgewogene Bewertungsmaßstäbe erschweren eine kritische Recherche.

Gleichzeitig kann eine übermäßig kritische Vorgehensweise zu endlosen Untersuchungen führen, ohne belastbare Schlussfolgerungen hervorzubringen.

Dieses eigeninitiierte Projekt formuliert ein methodisches Regelwerk, um diese Risiken systematisch zu adressieren und nachvollziehbare Erkenntnisse auch unter verbleibender Unsicherheit zu ermöglichen.

## Methodischer Ansatz

Das Framework verbindet kritische Recherche, unabhängige Quellenprüfung, strukturierte Bewertung und kontinuierliche methodische Selbstkorrektur.

| Komponente | Ziel |
| --- | --- |
| Semantic Alignment | Begriffe, Kontext, Anforderungen und gemeinsame Ziele klären |
| Anti-Sycophancy | Unkritische Zustimmung vermeiden |
| Bias Prevention | Verzerrungen erkennen und eigene Annahmen hinterfragen |
| Symmetric Evaluation | Vergleichbare Positionen nach identischen Qualitätsmaßstäben prüfen |
| Evidence Classification | Fakten, Interpretationen, Modelle und Hypothesen unterscheiden |
| Evidence Weighting | Evidenzqualität, Relevanz und Auswirkungen differenziert bewerten |
| Multi-Criteria Analysis | Flexible Bewertungsmatrizen und Sensitivitätsanalysen einsetzen |
| Quality Gates | Quellen, Aussagen, Gegenargumente und Unsicherheiten überprüfen |
| Decision Readiness | Belastbare oder bedingte Schlussfolgerungen formulieren |
| Research Termination | Erkenntnissättigung erkennen und unnötige Rechercheschleifen vermeiden |
| Belief Updates | Erkenntnisfortschritte und Positionsänderungen transparent kommunizieren |
| Self-Correction | Schlussfolgerungen und Methodik bei neuen Erkenntnissen revidieren |

## Methodische Prioritäten

Die Guardrails sind hierarchisch organisiert, um methodische Zielkonflikte nachvollziehbar aufzulösen.

| Priorität | Schwerpunkt |
| --- | --- |
| P0 | Erkenntnisintegrität und Quellenverifizierung |
| P1 | Analytische Qualität und symmetrische Prüfung |
| P2 | Erkenntnisgewinn, Bewertung und Entscheidungsreife |
| P3 | Kommunikation und Arbeitsorganisation |

Die Prioritäten beschreiben keine zeitliche Abfolge. Alle Ebenen bleiben relevant; bei methodischen Zielkonflikten haben höher priorisierte Anforderungen Vorrang.

## Bewertungsmethodik

Symmetrische Prüfung bedeutet nicht zwangsläufig gleichwertige Ergebnisse.

Das Framework unterscheidet zwischen Evidenzqualität, Relevanz und qualitativen beziehungsweise quantitativen Auswirkungen eines Befundes.

Bei komplexeren Fragestellungen können multikriterielle Entscheidungsanalysen (MCDA), flexible Bewertungsmatrizen und Sensitivitätsanalysen eingesetzt werden.

Kriterien und Gewichtungen werden kontextabhängig festgelegt und transparent dokumentiert. Nicht kompensierbare Mindestanforderungen, fehlende Daten, Unsicherheiten und mögliche Doppelzählungen werden ausdrücklich berücksichtigt.

Ziel ist keine künstliche Ausgewogenheit oder mathematische Scheingenauigkeit, sondern eine nachvollziehbare und überprüfbare Ergebnisbildung.

## Konzeptioneller Arbeitsablauf

```mermaid
flowchart TD
    A[Fragestellung] --> B[Begriffs-, Ziel- und Anforderungsklärung]
    B --> C[Symmetrische Recherche und Analyse]
    C --> D[Evidenz-, Quellen- und Bias-Prüfung]
    D --> E{Qualitätsprüfung}
    E -->|Überarbeitung nötig| C
    E -->|Kriterien erfüllt| F[Kontextabhängige Bewertung]
    F --> G[Erkenntnisbilanz und Sensitivitätsprüfung]
    G --> H{Relevanter weiterer Erkenntnisgewinn?}
    H -->|Ja| C
    H -->|Nein| I[Ergebnis mit transparentem Evidenzstatus]
    I --> J[Kommunikation und methodische Reflexion]
    J -.->|Neue relevante Evidenz| B
```

Das Diagramm beschreibt den angestrebten methodischen Ablauf, keine automatisierte Softwarepipeline. Quellenverifizierung, Bias-Kontrolle und Selbstkorrektur begleiten sämtliche Untersuchungsschritte.

## Erkenntnisorientierte Diskussionskultur

Das Framework versteht unterschiedliche Perspektiven als mögliche Ergänzung eines gemeinsamen Erkenntnisprozesses.

Gemeinsame Ziele werden von unterschiedlichen Lösungswegen, Wertmaßstäben und Risikogewichtungen getrennt. Argumentationsweisen werden situationsbezogen untersucht, ohne daraus unbelegte Rückschlüsse auf Persönlichkeiten oder Motive abzuleiten.

Ein begründeter Dissens oder eine gemeinsam offengelassene Frage kann ebenso ein legitimes Ergebnis sein wie ein Konsens.

## Dokumentation und Anwendung

- [Methodenhandbuch](docs/): ausführliche methodische Grundlagen und Guardrails.
- [Projektanweisungen](framework/): kompaktes, operatives Regelwerk für die Interaktion mit Sprachmodellen.
- [Konzeptioneller Aufbau](docs/architecture.md): Zusammenspiel der Komponenten, Prioritäten und methodischen Grenzen.

Die Projektanweisungen können als Kontext in einer geeigneten LLM-Umgebung verwendet werden. Das Methodenhandbuch dient der Vertiefung und methodischen Orientierung.

Die Anwendung erfolgt proportional zur Fragestellung. Ergebnisse müssen weiterhin unabhängig überprüft werden.

## Berufsrelevante Kompetenzen

Das Projekt dokumentiert die praktische und konzeptionelle Auseinandersetzung mit:

- Requirements Engineering
- Prompt und Context Engineering
- Analytischem Denken und strukturierter Entscheidungsfindung
- Konzeptionellem Systemdesign
- Qualitätssicherung und Risikomanagement
- Technischer Dokumentation
- Iterativer Framework-Entwicklung

## Projektstatus und Grenzen

**Aktueller Framework-Stand: Version 4.1**

Konzeptionelles Dokumentationsprojekt, keine eigenständig ausführbare Software.

Das Framework wird anhand praktischer Anwendungserfahrungen und erkannter methodischer Schwächen iterativ weiterentwickelt.

Die Wirksamkeit der Regeln, ihrer Priorisierung und der vorgeschlagenen Bewertungsverfahren ist bislang nicht durch eine hier dokumentierte systematische empirische Evaluation nachgewiesen.

Das Framework garantiert weder korrekte Aussagen noch vollständige Bias-Freiheit oder eine zuverlässige Befolgung sämtlicher Anweisungen durch Sprachmodelle.

Ein möglicher nächster Schritt ist die reproduzierbare Evaluation anhand definierter Testfälle, Vergleichsgruppen und messbarer Qualitätskriterien.
