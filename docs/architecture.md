# Konzeptionelle Architektur

Version 4.0. Operative Projektanweisungen und ausführliches Handbuch bilden die Methodikschicht. Die Prioritäten P0–P3 lösen Zielkonflikte, nicht zeitliche Abfolgen. Quellenprüfung und Bias-Kontrolle begleiten alle Schritte.

```mermaid
flowchart TD
 A[Fragestellung] --> B[Semantischer Abgleich]
 B --> C[Symmetrische Recherche]
 C --> D[Quellen- und Evidenzprüfung]
 D --> E{Qualitätsprüfung}
 E -->|Nacharbeit| C
 E -->|Ausreichend| F[Bewertung und Sensitivität]
 F --> G{Relevanter weiterer Erkenntnisgewinn?}
 G -->|Ja| C
 G -->|Nein| H[Ergebnis und Grenzen]
 H --> I[Kommunikation und Reflexion]
 I -.->|Neue Evidenz| B
```

Bewertung: Mindestanforderungen zuerst, Evidenzqualität separat, MCDA nur bei geeigneten Skalen und begründeter Kompensierbarkeit. Ergebnisse: robust, bedingt, Zielkonflikt oder offen. Entwicklungsjournal dokumentiert Änderungen; Evaluation prüft deren Wirkung getrennt. Keine automatisierte Pipeline.
