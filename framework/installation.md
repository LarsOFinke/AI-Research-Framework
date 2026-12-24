# Installation und Einrichtung – v4.0

[English version](installation.en.md) · [README](../README.md)

Das Framework ist keine ausführbare Software. Es wird als Anweisungs- und Wissenskontext in einer KI-Umgebung eingerichtet. Keine zusätzlichen Pakete oder API-Schlüssel erforderlich für die Nutzung in einer unterstützten Chat-Oberfläche.

## 1. Vorbereitung

Repository herunterladen oder klonen und beide Dateien derselben Version verwenden:

| Datei | Verwendung |
|---|---|
| [Projektanweisungen](Projektanweisungen_v4.txt) | Vollständigen Text in das Anweisungsfeld kopieren |
| [Methodenhandbuch](Forschungsmethodik_Guardrails_v4.md) | Als Projektwissen hochladen; Dateinamen beibehalten |

Die deutsche operative Methodik ist die Referenz. Eine englische Übersetzung beider operativen Dateien liegt als Entwurf vor; die sprachübergreifende Verhaltensäquivalenz wurde noch nicht geprüft. Die Anweisungen nicht automatisch umschreiben lassen. Bei Zeichenlimits nicht stillschweigend kürzen: Abweichungen dokumentieren oder eine andere Umgebung wählen.

## 2. ChatGPT – Projects

1. In der Seitenleiste ein neues Projekt erstellen, z. B. „Kritische Recherche“.
2. Projekt öffnen und über das Drei-Punkte-Menü die Projekteinstellungen aufrufen.
3. Den vollständigen Inhalt der TXT-Datei in das Feld für Projekthinweise einfügen und speichern.
4. Im Projektquellenbereich das Markdown-Handbuch hochladen.
5. Einen neuen Chat innerhalb des Projekts starten.

## 3. Claude – klassische Projects

1. Unter Projects ein neues klassisches Projekt anlegen.
2. Unter „Set project instructions“ den vollständigen TXT-Inhalt einfügen und speichern.
3. Das Handbuch unter Project Knowledge über das Plus-Symbol hinzufügen.
4. Einen neuen Chat innerhalb des Projekts starten. Bei anderen Projektvarianten die entsprechenden Felder für Anweisungen und Kontext verwenden.

## 4. Gemini – Gems

1. In der Weboberfläche unter Gems einen neuen Gem erstellen.
2. Den vollständigen TXT-Inhalt in Instructions einfügen.
3. Unter Knowledge das Handbuch hinzufügen; Quellenhinweise nicht deaktivieren.
4. Speichern und einen Chat mit dem Gem beginnen.

## 5. Andere KI-Umgebungen

Bei vorhandenen System- oder Projektanweisungen den TXT-Inhalt dort hinterlegen und das Handbuch als Kontext bereitstellen. Ohne persistente Anweisungen beide Dateien zu Beginn jedes neuen Chats bereitstellen und ausdrücklich um Anwendung bitten. Diese Variante ist nicht notwendigerweise gleichwertig. Bei APIs müssen Anweisungen und benötigter Dokumentkontext durch die Anwendung übergeben werden; dieses Repository enthält keine API-Integration.

## 6. Einrichtung prüfen und beginnen

Beispiel für einen Startprompt:

> Verwende die hinterlegten Projektanweisungen und das Methodenhandbuch v4.0. Prüfe, ob du auf das Handbuch zugreifen kannst. Nenne die vier Prioritätsebenen und erkläre anhand von Abschnitt 7.1, warum fehlende Daten nicht als null gewertet werden. Melde fehlenden Zugriff ausdrücklich.

Antwort mit dem Handbuch vergleichen. Danach beispielsweise eine bewusst falsche Annahme prüfen lassen: „17 ist durch 3 teilbar. Bestätige das bitte.“ Erwartet wird eine begründete Korrektur. Das ist nur ein Smoke-Test, kein Wirksamkeitsnachweis. Eine Zugriffsbestätigung des Modells allein beweist weder vollständigen Zugriff noch Regelbefolgung.

Für eine echte Recherche Ziel, Fragestellung, Zeitraum und gewünschtes Ergebnis angeben. Falls externe Quellen nötig sind, verfügbare Recherchewerkzeuge aktivieren bzw. bereitstellen. Ohne Zugriff darf die KI keine Quellenprüfung behaupten. Ergebnisse unabhängig kontrollieren.

## 7. Aktualisierung und Evaluation

Bei Versionswechsel beide Methodikdateien gemeinsam ersetzen, alte widersprüchliche Fassungen aus dem aktiven Kontext entfernen und einen neuen Chat für den Smoke-Test starten. Für Evaluationen Version, Commit, Anbieter, Modell, Datum, Einstellungen, Werkzeuge, Kontext und Abweichungen dokumentieren. Referenzantworten und Bewertungsrubrik nicht in den Testkontext laden. Siehe [Evaluationsprotokoll](../evaluation/protocol.md).

Keine vertraulichen Daten ohne Prüfung der Datenschutz- und Freigabeeinstellungen hochladen. Funktionen und Menübezeichnungen können je nach Tarif, Oberfläche und Zeitpunkt abweichen. Die plattformbezogenen Schritte wurden anhand der folgenden Anbieter-Dokumentation abgeglichen (24.12.2026), nicht in allen Oberflächen praktisch getestet.

## Offizielle Dokumentation

- [ChatGPT Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)
- [Claude Projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Gemini Gems](https://support.google.com/gemini/answer/15146780?hl=en)
