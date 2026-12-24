# Wissenschaftliche Arbeitsweise / Research and development workflow

**Stand:** 2026-12-24 · **Status:** Entwurf zur menschlichen Freigabe · **Framework-Referenz:** v4.0

> Das Ziel im Blick behalten, ohne die Zwischenschritte zu übersehen. Erkenntnisse statt Munition.

## 1. Zweck und Geltungsbereich

Dieses Dokument regelt die Entwicklung und Untersuchung des Frameworks, nicht dessen operative Anwendung. Die [Roadmap](ROADMAP.md) definiert Ziele; das [Methodenhandbuch](framework/Forschungsmethodik_Guardrails_v4.md) regelt Recherche; das [Evaluationsprotokoll](evaluation/protocol.md) regelt Vergleichstests. Bei Widersprüchen wird die zuständige Dokumentation ausdrücklich korrigiert, nicht stillschweigend umgedeutet. Die Arbeitsweise ist ein eigener, noch nicht validierter Vorschlag; ihre wissenschaftliche Anschlussfähigkeit ist in M02 zu prüfen (insbesondere Design Science Research und Open Science).

## 2. Grundsätze

- Erkenntnis vor Bestätigung: Gegenbefunde, Fehlläufe und verworfene Ideen erhalten.
- Nachvollziehbarkeit vor scheinbarer Vollständigkeit: Unbekanntes als unbekannt kennzeichnen; historische Lücken nicht rekonstruieren, als wären sie zeitgenössische Aufzeichnungen.
- Beobachtung, Interpretation, Hypothese, normative Entscheidung und empirisches Ergebnis trennen.
- Aufwand proportional zum Risiko: redaktionelle Korrekturen benötigen keinen vollständigen Forschungszyklus; Änderungen an Regeln, Messgrößen oder Schlussfolgerungen schon.
- Menschliche Verantwortung: KI kann Vorschläge und Kritik liefern, aber keine unabhängige Begutachtung oder menschliche Freigabe ersetzen.

## 3. Entwicklungszyklus

| Schritt | Tätigkeit | Mindestartefakt / Entscheidungstor |
|---|---|---|
| 1. Erfassen | Problem, Kontext, Referenzversion, Beobachtung und Datenbasis festhalten | Entwicklungs-ID; Beobachtung von Vermutung trennen |
| 2. Verstehen | Alternativerklärungen, Literatur, Gegenargumente und betroffene Anforderungen prüfen | Quellenstatus und offene Fragen |
| 3. Entwerfen | Alternativen einschließlich Nichtänderung vergleichen; erwartete Wirkung und Risiken formulieren | Entscheidungsentwurf mit Prüfkriterium |
| 4. Freigeben | Projektverantwortlicher prüft Umfang, Risiken und Forschungsmodus | Freigabe, Ablehnung oder Rückfrage dokumentieren |
| 5. Umsetzen | Kleine nachvollziehbare Änderungen; Anforderungen und Tests verknüpfen | Diff/Commit, betroffene Dateien, Test-ID |
| 6. Prüfen | Funktionstest, Regression, Gegenbeispiele und Aufwand erfassen | Ergebnis einschließlich Fehlläufen; keine Wirksamkeitsbehauptung aus Einzeltest |
| 7. Entscheiden | Beibehalten, überarbeiten, zurücknehmen oder vertagen | Begründete Entscheidung; verbleibende Unsicherheit |
| 8. Konsolidieren | Changelog, Roadmap, Traceability und Offenlegung aktualisieren | Release-/Commit-Bezug; nächste offene Aufgabe |

Bei neuen Erkenntnissen darf zu jedem früheren Schritt zurückgekehrt werden. Ein Gate gilt erst bei belegter Erfüllung als abgeschlossen. Redaktionelle Änderungen können mit einem kurzen Commit und Changelog-Eintrag dokumentiert werden. Für wesentliche Änderungen die [Entscheidungsvorlage](development/templates/decision.md) nutzen.

## 4. Forschungsmodi und Schutz vor nachträglicher Verzerrung

| Modus | Zulässig | Grenze |
|---|---|---|
| Exploration | Ideen, Fallstudien, flexible Tests, Hypothesenbildung | Keine bestätigenden Wirksamkeitsclaims |
| Pilot | Messinstrumente kalibrieren, Durchführbarkeit prüfen | Pilotdaten nicht als unabhängige Hauptvalidierung ausgeben |
| Bestätigende Untersuchung | Vorab definierte Hypothesen und Auswertung testen | Referenzversion, Aufgaben, Endpunkte, Ausschlussregeln und Analyseplan vor Datenerhebung fixieren |
| Replikation | Unabhängige Wiederholung unter dokumentierten Bedingungen | Abweichungen und fehlende Reproduzierbarkeit berichten |

Vor der Hauptuntersuchung ein datiertes Protokoll mit unveränderlichem Commit/Tag sichern; öffentliche Präregistrierung (z. B. OSF) nach Prüfung von Datenschutz und Rechten erwägen. Stichprobengröße, praktisch relevanten Mindestnutzen, primäre/sekundäre Endpunkte, Wiederholungen, Umgang mit fehlenden Daten und Mehrfachvergleichen vorab begründen. Änderungen nach Beginn als datierte Amendments mit Anlass und Kenntnisstand erfassen; explorative Nachanalysen ausdrücklich kennzeichnen. Entwicklungsaufgaben von unabhängigen Validierungsaufgaben trennen. Keine Auswahl günstiger Modelle, Aufgaben oder Durchläufe nach Kenntnis der Ergebnisse.

## 5. Evidenz und Literatur

Für jede tragende Aussage Quellen-ID, bibliografische Angaben, DOI/URL, Abrufdatum, relevante Stelle, tatsächlich geprüften Inhalt, Gegenbefunde und Grenzen dokumentieren. KI-Vorschläge zu Literatur gelten bis zur Prüfung als unbestätigt. Suchanfragen, Datenbanken, Zeitraum, Ein-/Ausschlusskriterien und Auswahlentscheidungen protokollieren; Suchumfang nicht als systematisch bezeichnen, wenn er es nicht ist. Siehe [Literaturvorlage](research/templates/literature.md). Neuheit, Wirksamkeit und Übertragbarkeit separat beurteilen. Keine Quellen erfinden oder nicht gelesene Quellen als geprüft ausgeben.

## 6. Reproduzierbarkeit und Datenmanagement

Je Studie und Lauf eindeutige IDs vergeben; [Laufvorlage](evaluation/templates/run.md) nutzen. Eingaben, tatsächliche Instruktionen, Framework-Commit und Hashes, Modellkennung (oder sichtbare Produktbezeichnung, falls unbekannt), Datum/Zeitzone, Einstellungen, Tools, Kontext, Quellenstand, Randomisierung, Ressourcenbudget und Rohantworten erfassen. Nicht verfügbare Parameter explizit markieren. Originaldaten unverändert erhalten; Bereinigung und Auswertung getrennt, versioniert und nachvollziehbar speichern. Prüfer möglichst unabhängig und gegenüber Bedingungen verblindet einsetzen; Grenzen dokumentieren. Bei mehreren Prüfern Übereinstimmung und Konfliktauflösung berichten. Proprietäre Modelle können sich ändern; exakte Reproduktion ist nicht garantiert. Rohdaten, Auswertung und öffentlich teilbare Replikationsmaterialien unterscheiden.

Keine privaten Gespräche, Zugangsdaten oder identifizierenden Informationen ungeprüft committen. Einwilligung, Rechte, Datenminimierung, Aufbewahrung, Zugriff und Löschung vor Erhebung klären. Bei Studien mit Menschen vor Beginn institutionelle Ethikprüfung bzw. deren Erforderlichkeit klären; keine Genehmigung unterstellen. Öffentliche Daten sind nicht automatisch frei nachnutzbar. Bei nicht veröffentlichbaren Daten eine zulässige redigierte Fassung oder begründete Zugangsbeschränkung dokumentieren. Keine vertraulichen Daten an KI-Dienste ohne passende Freigabe geben.

## 7. Mensch-KI-Kooperation und Urheberschaft

Bei wesentlichen Beiträgen zeitnah dokumentieren: menschlicher Impuls, KI-Vorschlag, kooperative Weiterentwicklung, Recherche, Kritik, Redaktion, menschliche Entscheidung und unabhängige Prüfung. Mehrfachzuordnung ist möglich; untrennbare Beiträge als solche kennzeichnen. Relevante Gesprächsauszüge oder interne Referenzen nur unter Beachtung von Rechten und Datenschutz archivieren. Modell/Datum und Umfang der KI-Nutzung erfassen. Keine nachträgliche künstliche Prozentaufteilung. KI ist keine verantwortliche Autorin; menschliche Autorenschaft und Beitragszuordnung nach den Regeln des jeweiligen Publikationsorgans prüfen. Siehe [AI_DISCLOSURE.md](AI_DISCLOSURE.md).

Die eigene Kooperation ist ein möglicher Untersuchungsgegenstand, kein Beweis für ihre Überlegenheit. Entwicklungsprotokolle sind explorative Daten; eine spätere Studie zur menschlichen Erkenntnisqualität benötigt ein eigenes Protokoll und unabhängige Bewertung.

## 8. Versionierung und Freigabe

- Framework-Version, Dokumentationsrevision und empirischer Reifegrad getrennt führen. Dieses Dokumentationspaket ändert v4.0 nicht.
- Arbeitsänderungen in Branches oder nachvollziehbaren Diffs; aussagekräftige Commits mit Entscheidungs-/Test-ID bei substanziellen Änderungen. Keine nachträgliche Umschreibung veröffentlichter Studienreferenzen.
- Vor Release: Dokumentlinks, Konsistenz, Tests, offene Risiken, Rechte/Lizenz, Offenlegung und Changelog prüfen. Keine bestandenen Tests behaupten, die nicht durchgeführt wurden.
- Unveränderliche Referenzstände mit Commit/Tag und Prüfsummen sichern; DOI-Archivierung nach Rechteklärung erwägen. Git allein ist kein vollständiges Forschungsdatenarchiv.
- Roadmap-Status nur mit Evidenzlink aktualisieren; offene oder widerlegte Hypothesen nicht löschen. Menschliche Freigabe dokumentieren.

## 9. Vorbereitung wissenschaftlicher Veröffentlichung

Für eine spätere Einreichung ein Paket vorbereiten: Forschungsfrage und Stand der Literatur; methodischer Beitrag und Abgrenzung; genaue Framework-Version; Protokoll und Abweichungen; Aufgaben und Datenverfügbarkeit; Auswertung und Unsicherheit; positive wie negative Ergebnisse; Limitationen und Interessenkonflikte; Ethik-/Einwilligungsstatus; menschliche Beiträge und KI-Offenlegung; Replikationsanleitung. Externe Kritik mit Antwortmatrix (Einwand, Antwort, Änderung, Beleg, offen) dokumentieren. Zieljournal und dessen aktuelle Regeln zu KI, Autorenschaft, Daten und Preprints vor Einreichung prüfen. Kein Anspruch auf Peer-Review-Fähigkeit, Annahme oder offizielle Anerkennung ohne externe Prüfung.

## 10. Arbeitsbeginn und Abschluss

Zu Beginn jeder substanziellen Arbeitseinheit Referenzstand, Roadmap-Meilenstein, Ziel, Forschungsmodus, offene Entscheidungen und benötigte Quellen klären. Am Ende festhalten: tatsächliche Änderungen, Erkenntnisse und Gegenbefunde, Prüfungen (durchgeführt/nicht durchgeführt), offene Risiken, KI-Beteiligung, Freigabestatus und nächster Schritt. KI soll keine Freigaben, Tests oder Quellenprüfungen vortäuschen. Die Arbeitsweise selbst regelmäßig auf Nutzen und Dokumentationsaufwand prüfen.

**Nächster Schritt:** M01; parallel M02 vorbereiten. Vor M04 Protokoll und Hypothesen fixieren. Diese Regeln sind bis zur menschlichen Freigabe ein Vorschlag.

## 11. Arbeitsordner und Sprachpflege (D-005)

Jeder Arbeitsordner dokumentiert Zweck, Geltungsbereich, Inhalt, Arbeitsweise, Konventionen und relevante Verweise in einer lokalen README (DE/EN). Lokale Regeln konkretisieren diesen Workflow, ersetzen ihn nicht. Widersprüche explizit klären. Umfang proportional halten; keine redundante Kopie zentraler Regeln. Bei Änderungen beide Sprachfassungen und Links prüfen, IDs und Evidenzstatus erhalten; Abweichungen markieren. Das [Glossar](GLOSSARY.md) dient als Arbeitshilfe, nicht als neue operative Regel. Übersetzungen sind bis zur fachlichen Prüfung Entwürfe. Nach organisatorischer Konsolidierung M01/M02 priorisieren; keine Freigabe oder empirische Verbesserung allein aus Dokumentationsänderungen ableiten.

## 12. Open Science und Daten-Governance (D-006)

[D-006](development/decisions/D-006-open-science-licensing.md) und [Lizenzhinweise](LICENSING.md) beachten. Vor Veröffentlichung Rechte, Namensnennung, Datenschutz und Datenverfügbarkeit prüfen. Sensible Primärdaten nicht in öffentliches Git aufnehmen; Rechtsgrundlage, Zugriff und Aufbewahrung vor Erhebung dokumentieren. Releases mit Commit/Tag erfassen und Archiv-DOI erwägen. Archiv oder DOI erst nach tatsächlicher Einrichtung behaupten.
