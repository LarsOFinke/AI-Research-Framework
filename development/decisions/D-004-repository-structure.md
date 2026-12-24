# D-004 – Konsolidierung der Repository-Struktur

Datum: 2026-12-24. Status: auf menschlichen Auftrag umgesetzt; Freigabe offen.

## Anlass und Entscheidung
Die Trennung von operativen Anweisungen, Handbuch und Einrichtung erschwert den Einstieg. Alle bisherigen Dateien aus `docs/` werden nach `framework/` verschoben. Beide Haupt-READMEs erhalten eine navigierbare Übersicht; zweisprachige Framework-READMEs dienen als Einstieg. Alternative: getrennte Verzeichnisse beibehalten und nur besser verlinken; verworfen zugunsten einer gemeinsamen Anwendungseinheit.

## Erwartung und Prüfung
Weniger Suchaufwand für neue Nutzer; dies ist eine ungetestete Usability-Erwartung. Technisch werden Vollständigkeit, relative Links und bytegenaue Identität der vier operativen Dateien geprüft. Die deutsche Installationsanleitung wird an den bereits vorhandenen englischen Übersetzungsentwurf angepasst. Keine Änderung der operativen Version oder Evaluation. Bestehende externe Links auf alte Pfade können brechen.

## Beiträge
Mensch: Ziel und Strukturwunsch. KI: konkrete Dateiorganisation, Navigation, Textentwürfe und technische Prüfung. Keine unabhängige Usability-Prüfung.
