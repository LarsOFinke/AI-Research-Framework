# VERITAS

*Verification, Epistemic Research, Inquiry, Transparency and Self-Correction*

**Methodisches Framework für evidenzbasierte, nachvollziehbare und biasbewusste Mensch-KI-Recherche und Entscheidungsfindung.**

[English version](README.en.md) · [Architektur](framework/architecture.md)

> Wir wollen Erkenntnisse, keinen Sieg. Wir sammeln Wissen, keine Munition.

[DE / EN language status](framework/language-status.md)

## Schnellstart
**[Hier starten: Framework und Einrichtung](framework/README.md)**

1. Ein neues KI-Projekt oder einen Gem erstellen.
2. Die vollständigen [Projektanweisungen](framework/Projektanweisungen_v4.txt) in das Anweisungsfeld kopieren.
3. Das [Methodenhandbuch](framework/Forschungsmethodik_Guardrails_v4.md) als Projektwissen hochladen.
4. Einen neuen Chat starten und die [Einrichtung prüfen](framework/installation.md).

## Motivation
Sprachmodelle können überzeugende, aber unbelegte Aussagen erzeugen. Sycophancy, Bestätigungsfehler und asymmetrische Prüfmaßstäbe erschweren kritische Recherche. Umgekehrt können endlose Einwände belastbare Ergebnisse verhindern. Dieses eigeninitiierte Forschungs- und Entwicklungsprojekt adressiert beide Risiken.

## Methodik
| Komponente | Zweck |
|---|---|
| Semantic Alignment | Begriffe, Ziele und Anforderungen klären |
| Anti-Sycophancy / Bias Prevention | Eigene und fremde Annahmen kritisch prüfen |
| Symmetric Evaluation | Gleiche Prüfstandards, keine künstliche Gleichgewichtung |
| Evidence Classification | Fakten, Modelle, Interpretationen und Hypothesen trennen |
| Evidence Weighting | Qualität, Relevanz und Auswirkung getrennt bewerten |
| Multi-Criteria Analysis | Flexible MCDA und Sensitivitätsprüfung |
| Quality Gates | Quellen, Schlussfolgerungen und Grenzen überprüfen |
| Decision Readiness | Robuste oder bedingte Ergebnisse formulieren |
| Research Termination | Erkenntnissättigung und Abschluss prüfen |
| Belief Updates / Self-Correction | Erkenntnisfortschritt und Korrekturen sichtbar machen |

P0 Erkenntnisintegrität hat bei Zielkonflikten Vorrang vor P1 analytischer Qualität, P2 Ergebnisbildung und P3 Kommunikation. Alle Ebenen bleiben verbindlich; dies ist keine zeitliche Abfolge.

## Repository-Übersicht

| Bereich | Zweck | Einstieg |
|---|---|---|
| `framework/` | Alles für die Anwendung von VERITAS | [Framework](framework/README.md) · [Installation](framework/installation.md) · [Architektur](framework/architecture.md) · [Sprachstatus](framework/language-status.md) · [Kritischer Umgang mit KI-Antworten](framework/Kritischer_Umgang_mit_KI.md) |
| `development/` | Fallstudien, Entscheidungen und Begründungen | [Entwicklungsjournal](development/README.md) · [CS-001](development/case-studies/CS-001-energy-transition.md) · [CS-002](development/case-studies/CS-002-communicative-context.md) · [Entscheidungen](development/decisions/README.md) |
| `evaluation/` | Tests, Bewertung und Reproduzierbarkeit | [Übersicht](evaluation/README.md) · [Protokoll](evaluation/protocol.md) · [Rubrik](evaluation/rubric.md) · [Testfälle](evaluation/test-cases/README.md) · [Rückverfolgbarkeit](evaluation/traceability.md) · [Ergebnisse](evaluation/results/README.md) |
| `research/` | Wissenschaftliche Grundlagen und Literatur | [Forschung](research/README.md) · [Literaturvorlage](research/templates/literature.md) |
| Hauptverzeichnis | Projektziele, Arbeitsweise und Transparenz | [Roadmap](ROADMAP.md) · [Workflow](WORKFLOW.md) · [Changelog](CHANGELOG.md) · [Mitwirken](CONTRIBUTING.md) · [KI-Transparenz](AI_DISCLOSURE.md) · [Zitation](CITATION.cff) |

Die ergänzende [Nutzeranleitung zur kritischen Prüfung von KI-Antworten](framework/Kritischer_Umgang_mit_KI.md) zeigt, wie Menschen Auftragstreue, Vollständigkeit, Quellen und Schlussfolgerungen kontrollieren können. Sie ist kein zusätzliches Pflichtdokument im KI-Kontext.

Wer VERITAS nutzen möchte, benötigt nur das zusammengehörige Anweisungs- und Handbuchpaar im KI-Kontext. Wer mitentwickeln möchte, beginnt mit Roadmap und Workflow; wer evaluieren möchte, mit dem Evaluationsprotokoll.

## Status: Version 4.0
Erste explorative Praxisanwendung zur Energiewende und zum öffentlichen Diskurs; daraus abgeleitete methodische Änderungen. Eine kontrollierte vergleichende Evaluation ist geplant, nicht durchgeführt. Das Framework ist keine ausführbare Software und keine empirisch validierte Forschungsmethodik. Es garantiert weder richtige Aussagen noch Bias-Freiheit oder zuverlässige Regelbefolgung.

## Berufsrelevante Kompetenzen
Requirements Engineering, Prompt und Context Engineering, analytisches Denken, konzeptionelles Systemdesign, Qualitätssicherung, Risikomanagement und technische Dokumentation.


[Glossar](GLOSSARY.md) · [Repository-Audit](REPOSITORY_AUDIT.md) · [Fallstudien](development/case-studies/README.md)

## Lizenz

[CC BY-SA 4.0](LICENSE) · [Weiterverwendung und Geltungsbereich](LICENSING.md) · [D-006](development/decisions/D-006-open-science-licensing.md)
