# Roadmap – VERITAS

> Erkenntnisse statt Munition gewinnen. Das Ziel im Blick behalten, ohne die Zwischenschritte zu übersehen.

**Stand:** 2026-12-24 · **Referenz:** Framework v4.0 · **Status:** Vorschlag zur Freigabe durch den Projektverantwortlichen

## 1. Zielbild und Grenzen

Entwicklung einer nachvollziehbaren, biasbewussten, selbstkorrigierenden Methodik für Mensch-KI-Recherche und Entscheidungsfindung. Sie soll Erkenntnisintegrität, analytische Qualität, begründete Ergebnisbildung und konstruktive Kommunikation verbinden. Langfristig sollen Wirksamkeit, Grenzen, Aufwand und Übertragbarkeit unabhängig überprüfbar sein.

Drei zusammenhängende Forschungsstränge bleiben unterscheidbar: (A) philosophische Grundlagen erkenntnisorientierter Diskurskultur, (B) operative Methodik des Frameworks, (C) Mensch-KI-Kooperation als eigener Untersuchungsgegenstand. Das Framework ist der konkrete operative Schwerpunkt; eine umfassende Diskursphilosophie ist kein bereits abgeschlossenes Ergebnis.

**Leithypothese:** Methodisch strukturierte, selbstkorrigierende Mensch-KI-Kooperation kann zur Verbesserung ihrer eigenen Erkenntnismethodik beitragen. Neuartigkeit und Überlegenheit sind offene Forschungsfragen, keine Projektvoraussetzungen. Negative Ergebnisse sind ebenso zu dokumentieren wie positive.

## 2. Ausgangslage und Entwicklung

| Stand | Dokumentierter Fortschritt | Evidenzgrenze |
|---|---|---|
| Philosophischer Ausgangspunkt / v1.0 | Erkenntnisorientierung, semantischer Abgleich, symmetrische Recherche, Bias-Kontrolle und Quellenprüfung | Retrospektive Einordnung; historische Artefakte hier nicht vollständig archiviert |
| Offizielle v3.0 | Vorgänger der v4.0 laut Changelog | Einzeländerungen und Commit-Historie noch zu rekonstruieren |
| v4.0 (2026-12-24) | P0–P3, flexible MCDA, Evidenzgewichtung, Abschlusskriterien; Fallstudie CS-001, Evaluationsentwurf und KI-Transparenz | Explorative Anwendung; keine kontrollierte Evaluation |
| Künftige Releases | Nach Abschluss begründeter Änderungen eintragen | Versionsnummer allein ist kein Wirksamkeitsnachweis |

Quellen: [Changelog](CHANGELOG.md), [Architektur](framework/architecture.md), [CS-001](development/case-studies/CS-001-energy-transition.md), [Evaluationsprotokoll](evaluation/protocol.md). Die Git-Historie wurde für diese Roadmap nicht geprüft. Interne Zwischenstände werden erst nach Beleg ergänzt.

## 3. Meilensteine und Entscheidungstore

Status: **vorhanden** = Artefakt dokumentiert, nicht zwingend validiert; **vorbereitet** = Entwurf vorhanden; **offen** = nicht nachgewiesen; **abgeschlossen** = vereinbarte Abnahmekriterien belegt. Reihenfolge ist ein Vorschlag, keine Termin- oder Versionszusage. M02 und M03 können teilweise parallel erfolgen.

| ID | Meilenstein | Ausgangsstatus | Abhängigkeit | Abnahmekriterium |
|---|---|---|---|---|
| M01 | Referenzstand und Architektur-Audit | vorbereitet | — | Commit/Tag und Prüfsummen erfasst; Handbuch und Anweisungen abgeglichen; Konflikte, Lizenz und offene Risiken dokumentiert |
| M02 | Wissenschaftliche Grundlagen | vorbereitet | — | Suchstrategie, Auswahlkriterien, Literaturmatrix, Gegenpositionen und Abgrenzung eigener Beiträge dokumentiert |
| M03 | Pilot-Evaluation | vorbereitet | M01 | A/B/C-Pilot durchgeführt; Rubrik kalibriert; Fehler und Aufwand berichtet; Hauptprotokoll angepasst und fixiert |
| M04 | Kontrollierte Hauptuntersuchung | offen | M01–M03 | Unabhängige Aufgaben, Wiederholungen und Vergleichsgruppen; Effektgrößen, Unsicherheiten und Fehlläufe veröffentlicht |
| M05 | Komponentenoptimierung | offen | M04 | Ablationen und kompakte Varianten verglichen; Änderungen mit Nutzen, Kosten und Regressionstests begründet |
| M06 | Mensch-KI-Interaktion | offen | M02, M03 | Separates Studienprotokoll; menschlicher Erkenntnisgewinn, Entscheidungsqualität und Kommunikationsaufwand untersucht; Datenschutz und Einwilligung geklärt |
| M07 | Externe Validierung und Publikation | offen | M04; M06 für Kooperationsclaims | Externe Kritik eingeholt, Replikationsmaterial bereitgestellt, Publikationsweg und KI-Offenlegung geprüft; verbleibende Grenzen ausgewiesen |

### M01 – Stabilisierung
- [ ] Referenzversion unveränderlich sichern; Git-Historie und interne Stände soweit belegbar rekonstruieren.
- [ ] Prioritäten P0–P3, Regelkonflikte, Redundanzen, Kontextbedarf und Konsistenz prüfen.
- [ ] Lizenzwahl erfolgt (D-006); Rechte, Zitiermetadaten und Veröffentlichungsfreigabe prüfen.
- [ ] Anforderungen mit [Traceability-Matrix](evaluation/traceability.md) und Tests verknüpfen.

### M02 – Wissenschaftliche Einordnung
- [ ] [Literaturrecherche](research/README.md) zu Design Science Research, Human–AI Interaction, LLM Evaluation, Debiasing, MCDA, Requirements Engineering und Evidenzbewertung durchführen; Erkenntnistheorie und Diskursethik ergänzend untersuchen.
- [ ] Vergleichbare Methoden, Überschneidungen, Unterschiede und Gegenbefunde erfassen.
- [ ] Hypothesen und erwartete Gegenbelege vor der Hauptuntersuchung festhalten.

### M03–M04 – Evaluation
- [ ] Bestehende [Testfälle](evaluation/test-cases/README.md) und [Rubrik](evaluation/rubric.md) im Pilot prüfen; einfache Funktionstests von unabhängigen Validierungsaufgaben trennen.
- [ ] A: Baseline; B: kurze kritische Anweisung; C: vollständiges Framework gemäß [Protokoll](evaluation/protocol.md). Längengematchte Kontrolle bei Machbarkeit ergänzen.
- [ ] Modellkennung, Einstellungen, Toolzugang, Quellen, Budgets, Wiederholungen, Randomisierung, Referenzlösungen und Auswertung vorab festlegen.
- [ ] Bewertung möglichst unabhängig und anonymisiert durchführen; Verblindungsgrenzen, Abweichungen und alle Fehlläufe dokumentieren.
- [ ] Qualität und Aufwand getrennt berichten; keine unbegründete Gesamtnote. Bei fehlendem Mehrwert Hypothesen und Architektur revidieren.

### M05 – Evidenzbasierte Weiterentwicklung
- [ ] Einzelne Komponenten (z. B. Priorisierung, Quality Gates, Abschlusskriterien) gezielt variieren; Wechselwirkungen und Kontextaufwand berücksichtigen.
- [ ] Jede Änderung auf beobachtetes Problem, Anforderung und Test zurückführen.
- [ ] Referenzversion und Evaluationsdaten unverändert erhalten; neue Version erneut testen.

### M06–M07 – Kooperation und externe Prüfung
- [ ] Menschliche Lern- und Entscheidungsqualität separat von KI-Ausgabequalität untersuchen; nach Möglichkeit Vergleich von Mensch ohne/mit Methodik und Mensch mit KI ohne/mit Methodik.
- [ ] Kooperative Entstehung, Korrekturen und verworfene Ideen dokumentieren; keine künstlich präzise Zuschreibung historisch nicht trennbarer Beiträge.
- [ ] Externe Prüfer und unabhängige Replikationen anstreben; Kritik und Gegenbefunde veröffentlichen.
- [ ] Publikationsbedingungen, KI-Offenlegung, Rechte und Datenschutz vor Einreichung prüfen; keine institutionelle Anerkennung vorwegnehmen.

## 4. Hypothesenregister (initial, noch nicht präregistriert)

| ID | Hypothese | Prüfweg / möglicher Gegenbefund |
|---|---|---|
| H01 | Framework verbessert Erkenntnisintegrität gegenüber A und B | M04; kein Vorteil oder mehr unbelegte Aussagen |
| H02 | Relevanzfilter und Abschlusskriterien reduzieren Einwandinflation ohne relevante Evidenz zu verlieren | M04/M05; relevante Gegenbelege werden übersehen oder Aufwand steigt |
| H03 | Priorisierung und Quality Gates verbessern den Umgang mit Regelkonflikten | M05; keine konsistente Verbesserung gegenüber Ablation |
| H05 | Gezielte pragmatische Klärung zusätzlich zum semantischen Abgleich reduziert unbegründete Positionszuschreibungen | M03/M06; kein Zusatznutzen, neue Fehlzuschreibungen oder übermäßiger Aufwand; [CS-002](development/case-studies/CS-002-communicative-context.md) |
| H04 | Kooperative Methodik verbessert menschlichen Erkenntnisgewinn | M06; kein Vorteil gegenüber Kontrollen oder zusätzliche Belastung |

Operationalisierung, Mindestnutzen, Stichprobenplanung und Auswertungsregeln sind vor der Hauptuntersuchung festzulegen. Diese Tabelle ersetzt kein Studienprotokoll.

H05 ist ein explorativer Prüfkandidat; keine operative Regeländerung und kein abgeschlossener Meilenstein.

## 5. Risiken und Leitplanken

| Risiko | Umgang |
|---|---|
| Guardrail-Inflation und Kontextüberlastung | Bedarf belegen; Aufwand messen; kompakte Varianten testen |
| Scheinprüfung und Scheingenauigkeit | Tatsächliche Prüfhandlungen dokumentieren; geeignete Skalen und Quellen verlangen |
| Bestätigungsfehler bei der eigenen Evaluation | Unabhängige Aufgaben und Bewertung; negative Befunde erhalten |
| Übermäßige Skepsis oder vorschneller Abschluss | Beide Fehlerarten testen; relevante neue Evidenz zulassen |
| Versionsdrift | Referenzstand, Modell und Testbedingungen eindeutig erfassen |
| Unklare KI-Beiträge | [KI-Transparenz](AI_DISCLOSURE.md) und Entwicklungsjournal pflegen; menschliche Freigabe |

## 6. Fortschritt über Versionen dokumentieren

Die Roadmap beschreibt Ziele und Entscheidungstore; der [Changelog](CHANGELOG.md) dokumentiert tatsächlich veröffentlichte Änderungen; das [Entwicklungsjournal](development/README.md) dokumentiert Auslöser, Alternativen und Erkenntnisse; [Evaluationsergebnisse](evaluation/results/README.md) dokumentieren Prüfungen. Keine dieser Ebenen ersetzt die andere.

| Version / Commit | Datum | Meilenstein | Änderung / Entscheidung | Evidenz / Link | Offene Punkte |
|---|---|---|---|---|---|
| v4.0 / Commit offen | 2026-12-24 | M01–M03 vorbereitet | Konsolidierung, CS-001 und Evaluationsentwurf | Changelog, Architektur, Evaluationsprotokoll | Audit, Pilot, Literaturprüfung |

Für jeden Release eine neue Zeile ergänzen. Für wesentliche Entscheidungen zusätzlich folgende Vorlage im Entwicklungsjournal verwenden:

```text
Entscheidungs-ID / Datum / Version:
Auslöser und Datenbasis:
Betroffene Anforderung / Meilenstein:
Alternativen (einschließlich Nichtänderung):
Entscheidung und Begründung:
Menschliche / KI-Beteiligung (soweit nachvollziehbar):
Erwartete Wirkung und Prüfkriterium:
Ergebnis / Evidenzlink / verbleibende Unsicherheit:
Freigabe und nächster Prüftermin bzw. Auslöser:
```

## 7. Pflege und aktuelle Priorität

Roadmap bei Releases, relevanten Fallstudien, Evaluationsergebnissen oder begründeten Zieländerungen überprüfen. Status nur bei dokumentierter Grundlage ändern. Änderungen an Zielen, Abnahmekriterien oder Hypothesen begründen und datieren; vorab fixierte Studienpläne nicht rückwirkend überschreiben. Abweichungen transparent protokollieren. Der Projektverantwortliche entscheidet über Freigaben; KI-Vorschläge bleiben prüfpflichtig.

**Nächster konkreter Schritt:** M01 beginnen, parallel M02 vorbereiten und M03 operationalisieren. Keine neue Hauptversion allein aufgrund dieser Roadmap festlegen.

## 8. Roadmap-Änderungshistorie

| Datum | Änderung | Status |
|---|---|---|
| 2026-12-24 | Initialer KI-gestützter Entwurf auf Grundlage des v4.0-Pakets und der Projektgespräche | Menschliche Prüfung und Freigabe offen |

Ergänzung: Die [wissenschaftliche Arbeitsweise](WORKFLOW.md) und das [Entscheidungsjournal](development/decisions/README.md) operationalisieren die Pflege dieser Roadmap. Dokumentationsentwurf D-001, Freigabe offen; kein Meilenstein dadurch abgeschlossen.

D-005: Arbeitsordner und Sprachpflege konsolidiert; [Audit](REPOSITORY_AUDIT.md). M01 bleibt offen.

D-006: Lizenz gewählt; Rechteprüfung, Veröffentlichungsfreigabe und Git-Referenz bleiben offen. Siehe [Entscheidung](development/decisions/D-006-open-science-licensing.md). M01 bleibt offen.
