# Chesslytics – Project Context

> **Slogan:** Think Deeper. Play Better.  
> **Zweck dieses Dokuments:** Zentrale, aktuelle Projektgrundlage für alle am Projekt beteiligten KI-Tools und Personen.

## 1. Projektübersicht

**Chesslytics** ist eine Plattform zur Analyse und Verbesserung des eigenen Schachspiels. Sie soll nicht nur anzeigen, welcher Zug gut oder schlecht war, sondern verständlich erklären, warum eine Entscheidung problematisch oder stark war und wie sich Spieler langfristig verbessern können.

Die Plattform richtet sich sowohl an Anfänger als auch an erfahrene Schachspieler.

## 2. Produktziele

Chesslytics soll:

- Schachpartien zuverlässig analysieren.
- Fehler und starke Züge nachvollziehbar klassifizieren.
- Erklärungen liefern, die über eine reine Engine-Bewertung hinausgehen.
- Wiederkehrende Schwächen und Entwicklung über mehrere Partien sichtbar machen.
- Konkrete, sinnvolle Trainingshinweise geben.
- Eine verständliche und vertrauenswürdige Nutzererfahrung bieten.

**Oberste Priorität:** Korrekte, reproduzierbare und verständliche Partieanalyse. Neue Zusatzfunktionen und visuelle Erweiterungen haben zunächst geringere Priorität.

## 3. Geplante Kernfunktionen

### 3.1 Partieimport

- Partien von Chess.com importieren.
- Partien von Lichess importieren.
- PGN-Dateien hochladen und verarbeiten.
- Importierte Partien korrekt Spielern, Zügen und Metadaten zuordnen.

Die tatsächliche Verfügbarkeit und die Bedingungen der jeweiligen Plattform-APIs müssen anhand aktueller offizieller Dokumentation geprüft werden.

### 3.2 Schachanalyse

- Integration der Schachengine Stockfish.
- Analyse der Stellung und der einzelnen Züge.
- Ermittlung von Stellungsbewertungen und relevanten Varianten.
- Erkennung von Ungenauigkeiten, Fehlern, groben Fehlern und starken Zügen.
- Erkennung verpasster Chancen und guter Ressourcen, sofern diese anhand der Analyse zuverlässig begründet werden können.
- Verständliche Erklärungen zu den wichtigsten Zugfolgen.

Engine-Ausgaben und KI-Erklärungen müssen klar voneinander unterscheidbar bleiben. Eine KI darf keine Engine-Bewertung oder Variante erfinden.

### 3.3 Fortschritt und Training

Geplant sind unter anderem:

- Entwicklung der Spielstärke über die Zeit.
- Erkennung wiederkehrender Schwächen.
- Auswertung von Eröffnungen und Spielsituationen.
- Individuelle Trainingshinweise.
- Zusammenfassungen und Leistungsberichte.

Diese Funktionen sollen auf tatsächlich analysierten Partien und nachvollziehbaren Daten beruhen.

## 4. Zugklassifikationen

Chesslytics verwendet ein eigenes Klassifikationssystem. Die genaue Definition, Bewertungsgrenzen, Symbole und Farben müssen in einer zentralen, versionierten Spezifikation gepflegt werden.

Wichtige Regeln:

- Jede Klassifikation braucht eine eindeutige fachliche Definition.
- Bewertungsgrenzen dürfen nicht an verschiedenen Stellen widersprüchlich implementiert werden.
- Sonderfälle müssen getestet werden.
- Änderungen am Klassifikationssystem müssen dokumentiert und mit den betroffenen Komponenten abgestimmt werden.
- Die Klassifikation muss zur tatsächlichen Engine-Auswertung passen.

**Hinweis:** Die aktuell gültige vollständige Liste der Klassifikationen und ihrer Farbcodes ist in diesem Dokument noch nicht festgeschrieben. Vor einer Implementierung muss die zuletzt freigegebene Spezifikation aus dem Projekt herangezogen werden.

## 5. Technische Leitlinien

Die konkrete technische Architektur und der aktuelle Technologie-Stack müssen anhand des Repositorys und der freigegebenen Architekturentscheidungen festgestellt werden.

Bis dahin gelten folgende Leitlinien:

- Stockfish soll für die eigentliche Schachbewertung eingesetzt werden.
- PGN-Verarbeitung muss robust und testbar sein.
- Frontend, Backend und Analysekomponenten sollen klar getrennte Verantwortlichkeiten haben.
- Externe APIs müssen gemäß ihrer aktuellen Dokumentation und Nutzungsbedingungen verwendet werden.
- Fehlerzustände, fehlende Daten und nicht verfügbare Dienste müssen sauber behandelt werden.
- API-Schlüssel und Zugangsdaten gehören nicht in den Quellcode oder in öffentliche Repository-Dateien.
- Keine Architektur, Bibliothek oder Hosting-Lösung darf als beschlossen gelten, solange sie nicht in `AI_TEAM/DECISIONS.md` dokumentiert wurde.

## 6. KI-Zusammenarbeit

Die Rollen sind folgendermaßen verteilt:

| Beteiligter | Verantwortung |
|---|---|
| ChatGPT | Projektplanung, technische Koordination, Aufgabenverteilung und Qualitätskontrolle |
| Claude | Hauptentwicklung und Implementierung |
| GitHub Copilot | Unterstützung beim Programmieren, Debugging und Testen |
| Perplexity | Recherche, Dokumentation und Quellenprüfung |
| DeepSeek | Unabhängiges Code-Review und technische Zweitmeinung |
| Wix | Website-Plattform, Hosting und Integrationsumgebung; keine KI im engeren Sinne |

Die Rollenbeschreibungen und gemeinsamen Regeln liegen im Repository im Bereich `KI zusammenarbeit/`. Bei Abweichungen gilt die zuletzt ausdrücklich freigegebene Projektentscheidung.

## 7. Arbeitsablauf

1. ChatGPT oder der Projektverantwortliche beschreibt und priorisiert eine Aufgabe.
2. Eine verantwortliche Person oder KI wird eindeutig zugewiesen.
3. Perplexity recherchiert bei Bedarf aktuelle technische Grundlagen und dokumentiert Quellen.
4. Claude setzt freigegebene Entwicklungsaufgaben um. Copilot kann dabei unterstützen.
5. DeepSeek prüft relevante Änderungen unabhängig.
6. ChatGPT koordiniert Rückmeldungen, offene Punkte und die nächste Aufgabe.
7. Der Projektverantwortliche gibt wichtige Änderungen und Veröffentlichungen frei.

Nicht jede Aufgabe benötigt alle Beteiligten. Zuständigkeiten müssen trotzdem eindeutig sein.

## 8. GitHub- und Dokumentationsregeln

GitHub ist die zentrale Quelle für den Projektstand.

Wichtige Dokumente:

- `AI_TEAM/PROJECT_CONTEXT.md` – Projektüberblick und gemeinsame Grundlage.
- `AI_TEAM/TASK_BOARD.md` – Aufgaben, Prioritäten und Zuständigkeiten.
- `AI_TEAM/RESEARCH.md` – Rechercheergebnisse und Quellen.
- `AI_TEAM/DEVELOPMENT_LOG.md` – Entwicklungsfortschritt und Änderungen.
- `AI_TEAM/CODE_REVIEW.md` – Code-Reviews und festgestellte Probleme.
- `AI_TEAM/DECISIONS.md` – Freigegebene technische und organisatorische Entscheidungen.

Für Änderungen gilt:

- Vor der Bearbeitung den aktuellen Stand aus GitHub prüfen.
- Nicht gleichzeitig unkoordiniert dieselben Dateien bearbeiten.
- Größere Änderungen möglichst über Branches und Pull Requests einreichen.
- Änderungen und Tests ehrlich dokumentieren.
- Keine Funktion als fertig oder getestet bezeichnen, wenn dies nicht tatsächlich zutrifft.
- Bei unklaren Anforderungen erst Rückfragen stellen, statt Annahmen als Fakten umzusetzen.

## 9. Aktueller Schwerpunkt

Der wichtigste Entwicklungsschwerpunkt ist die zuverlässige Partieanalyse.

Priorisierte Themen:

1. PGN-Dateien korrekt einlesen und validieren.
2. Stockfish zuverlässig integrieren.
3. Stellungen und Züge korrekt analysieren.
4. Zugklassifikationen konsistent und testbar umsetzen.
5. Analyseergebnisse verständlich erklären und darstellen.
6. Erst danach weitere Trainings-, Statistik- und Komfortfunktionen ausbauen.

## 10. Offene Punkte und ausdrücklich nicht bestätigte Angaben

Die folgenden Punkte müssen im weiteren Projektverlauf geprüft und dokumentiert werden:

- Aktueller Implementierungsstand der einzelnen Kernfunktionen.
- Verbindlicher Technologie-Stack und Systemarchitektur.
- Konkrete Hosting- und Datenbanklösung.
- Aktuelle API- und Importmöglichkeiten von Chess.com und Lichess.
- Verbindliche Definitionen und Grenzwerte aller Zugklassifikationen.
- Automatisierte Tests und CI/CD-Abläufe.
- Umfang und Verfügbarkeit der GitHub-Integrationen für die einzelnen KI-Tools.

Keine KI darf fehlende Informationen eigenständig als bereits beschlossene Fakten ergänzen.

## 11. Änderungsmanagement

Dieses Dokument ist die gemeinsame Projektgrundlage und darf aktualisiert werden, wenn sich Ziele, Prioritäten oder bestätigte technische Rahmenbedingungen ändern.

Jede wesentliche Änderung soll:

- sachlich begründet sein,
- mit dem Projektverantwortlichen abgestimmt werden,
- bei Bedarf in `AI_TEAM/DECISIONS.md` festgehalten werden,
- und für alle Beteiligten im GitHub-Repository nachvollziehbar sein.

---

**Leitgedanke:** Chesslytics soll Spielern helfen, ihre Entscheidungen wirklich zu verstehen – nicht nur Zahlen und Pfeile anzeigen.

**Think Deeper. Play Better.**
