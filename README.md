## 🛠️ Einrichtung in den gängigen KI-Systemen

Die Methodik kann mit verschiedenen KI-Systemen verwendet werden. Für eine vollständige Einrichtung müssen grundsätzlich beide Projektdateien eingebunden werden:

| Datei | Verwendung |
|---|---|
| `Projektanweisungen.txt` | Arbeitsanweisungen für die KI |
| `Forschungsmethodik_Guardrails.md` | Ausführliche methodische Wissensgrundlage |

**Wichtig:** Das Hochladen der Markdown-Datei allein reicht nicht aus. Ebenso genügt es nicht, nur die TXT-Datei als Anweisung zu hinterlegen. Beide Dokumente erfüllen unterschiedliche Aufgaben.

### 1. ChatGPT (OpenAI)

<https://chatgpt.com/>

**Empfohlene Einrichtung: ChatGPT-Projekt**

1. ChatGPT öffnen.
2. In der Seitenleiste ein neues Projekt erstellen.
3. Das Projekt beispielsweise `Kritische Recherchen` nennen.
4. Die Datei `Forschungsmethodik_Guardrails.md` über den Datei-Upload zu den Projektquellen hinzufügen.
5. Die Datei `Projektanweisungen.txt` öffnen und ihren vollständigen Inhalt kopieren.
6. Im Projekt unter den Projekteinstellungen in das Feld **Anweisungen** einfügen.
7. Änderungen speichern und einen neuen Chat innerhalb des Projekts starten.

**Ergebnis:** Die Projektanweisungen gelten für die Chats innerhalb des Projekts. Die Markdown-Datei steht als zusätzliche Wissensgrundlage zur Verfügung.

Offizielle Anleitung: https://help.openai.com/en/articles/10169521-projects-in-chatgpt

### 2. Claude (Anthropic)

<https://claude.ai/>

**Empfohlene Einrichtung: Claude Projects**

1. Claude öffnen.
2. Im Menü den Bereich `Projects` aufrufen.
3. Ein neues Projekt erstellen.
4. Das Projekt `Kritische Recherchen` nennen.
5. Im Bereich `Project Knowledge` die Datei `Forschungsmethodik_Guardrails.md` hochladen.
6. Die Datei `Projektanweisungen.txt` öffnen und den vollständigen Inhalt kopieren.
7. Unter `Set project instructions` den kopierten Text einfügen.
8. Die Projektanweisungen speichern.

**Ergebnis:** Claude erhält die methodische Wissensgrundlage über Project Knowledge und die verbindlichen Arbeitsanweisungen über Project Instructions.

Offizielle Anleitung: https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects

### 3. Google Gemini

<https://gemini.google.com/>

**Empfohlene Einrichtung: Eigener Gem**

1. Gemini öffnen.
2. Den Bereich `Gems` aufrufen.
3. Einen neuen Gem erstellen.
4. Den Namen `Kritische Recherchen` vergeben.
5. Den vollständigen Inhalt von `Projektanweisungen.txt` in das Feld für die Anweisungen kopieren.
6. Im Bereich `Knowledge` die Datei `Forschungsmethodik_Guardrails.md` hochladen.
7. Den Gem speichern.
8. Mit einer Testfrage überprüfen, ob die Methodik berücksichtigt wird.

**Ergebnis:** Der Gem verwendet die Projektanweisungen als Verhaltensvorgabe und die Markdown-Datei als zusätzliche Wissensquelle.

Offizielle Anleitung: https://support.google.com/gemini/answer/15146780

### 4. Perplexity

<https://www.perplexity.ai/>

**Empfohlene Einrichtung: Perplexity Spaces**

1. Perplexity öffnen.
2. Den Bereich `Spaces` aufrufen.
3. Einen neuen Space erstellen.
4. Den Namen `Kritische Recherchen` vergeben.
5. Unter `Add Instructions` den vollständigen Inhalt von `Projektanweisungen.txt` einfügen.
6. Unter `Add Sources` die Datei `Forschungsmethodik_Guardrails.md` hochladen.
7. Den Space speichern.
8. Eine Testrecherche durchführen.

**Ergebnis:** Perplexity verwendet die benutzerdefinierten Anweisungen und die hinzugefügte Markdown-Datei als Grundlage für Recherchen innerhalb des Spaces.

Offizielle Informationen: https://www.perplexity.ai/

### 5. Microsoft Copilot

<https://copilot.microsoft.com/>

Es gibt zwei Möglichkeiten:

**Variante A: Copilot Chat**

1. Copilot öffnen.
2. Einen neuen Chat starten.
3. Über das Pluszeichen bzw. die Funktion zum Hinzufügen von Dateien beide Projektdateien hochladen.
4. In der ersten Nachricht ausdrücklich darauf hinweisen, dass die TXT-Datei als Arbeitsanweisung und die Markdown-Datei als methodische Wissensgrundlage zu verwenden sind.
5. Anschließend die Recherche starten.

Beispiel für die erste Nachricht:

> Bitte verwende die hochgeladene Projektanweisung.txt als verbindliche Arbeitsanweisung und die Forschungsmethodik_Guardrails.md als ergänzende methodische Grundlage. Berücksichtige beide Dokumente bei allen weiteren Antworten in diesem Gespräch.

**Variante B: Copilot Skills**

Für Nutzer mit entsprechendem Microsoft-Copilot-Premium-Zugang besteht zusätzlich die Möglichkeit, einen eigenen Skill einzurichten.

Dabei können Anweisungen in einer `SKILL.md` hinterlegt und unterstützende Dateien eingebunden werden. Für eine solche Umsetzung muss die bestehende Projektanweisung gegebenenfalls in das Skills-Format übertragen werden.

Offizielle Anleitung: https://support.microsoft.com/de-de/microsoft-365-copilot/create-edit-skills-copilot

---

### 🔍 Einrichtung überprüfen

Unabhängig vom verwendeten KI-System empfiehlt sich nach der Einrichtung ein kurzer Funktionstest.

Dazu kann folgende Nachricht verwendet werden:

> Bitte bestätige zunächst, welche beiden Projektdateien dir zur Verfügung stehen. Erkläre kurz, welche Funktion die Projektanweisungen und welche Funktion die Forschungsmethodik erfüllen. Nenne anschließend drei zentrale methodische Grundsätze, die du bei zukünftigen Recherchen berücksichtigen sollst.

Wenn die KI beide Dateien korrekt berücksichtigt und deren unterschiedliche Funktionen erklären kann, ist die grundlegende Einrichtung gelungen.

**Hinweis:** Eine solche Bestätigung ist noch kein Beweis dafür, dass sämtliche Inhalte tatsächlich vollständig verarbeitet wurden. Bei wichtigen Recherchen sollten die relevanten methodischen Vorgaben zusätzlich überprüft werden.

---

### 📌 Grundsatz

Die beiden Dateien gehören immer zusammen:

- Die TXT-Datei definiert, WIE die KI arbeiten soll.
- Die Markdown-Datei beschreibt, NACH WELCHEN METHODISCHEN GRUNDSÄTZEN sie arbeiten soll.

Erst die Kombination beider Dokumente bildet die vorgesehene vollständige Projektkonfiguration.

Die Einrichtung kann je nach KI-System, Tarif und Funktionsumfang leicht abweichen.