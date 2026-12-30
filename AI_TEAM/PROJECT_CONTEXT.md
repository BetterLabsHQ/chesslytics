# Chesslytics – Project Context

> **Slogan:** Think Deeper. Play Better.  
> **Zweck dieses Dokuments:** Zentrale, aktuelle Projektgrundlage für alle am Projekt beteiligten KI-Tools und Personen.

## 0. Veröffentlichungsstatus

**Die Chesslytics-Website ist noch nicht öffentlich veröffentlicht.** Das Projekt befindet sich weiterhin in der Entwicklung. Es gibt derzeit keine vom Projektverantwortlichen bestätigte öffentliche Produktions-URL.

Verbindliche Regeln für alle KI-Agenten und Mitwirkenden:

- Preview-, Test- und temporäre Deployment-URLs sind keine offizielle öffentliche Website.
- Eine nicht erreichbare URL oder eine 404-Antwort vor dem offiziellen Launch ist für sich allein kein Beleg für einen Fehler im Anwendungscode.
- Die Website darf nicht als öffentlich verfügbar, live oder veröffentlicht bezeichnet werden, solange der Projektverantwortliche den Launch nicht ausdrücklich bestätigt hat.
- Vor der Veröffentlichung müssen das Produktionsdeployment, die Domain-Konfiguration und die tatsächlichen Anwendungsrouten geprüft werden.
- Website- und Deployment-Audits müssen den unveröffentlichten Entwicklungsstatus berücksichtigen und dürfen fehlende öffentliche Erreichbarkeit nicht als Release-Fehler einstufen.

### Initiale Veröffentlichungsrichtung (2026-12-30)

- Wix wird nicht mehr verwendet und bleibt für Chesslytics ausgeschlossen.
- Figma Make ist das vom Projektinhaber verwendete und bestätigte Tool für die Erstellung und Veröffentlichung der Chesslytics-Web-App.
- Der konkrete Veröffentlichungsweg und eine mögliche Figma-Subdomain werden anhand des tatsächlichen Figma-Make-Projekts verifiziert; eine bestimmte URL oder Domain ist noch nicht bestätigt.
- Für die erste Veröffentlichung ist keine eigene Domain erforderlich.
- Figma Make ist nicht automatisch das Backend der Chesslytics-Anwendung und führt nicht allein den Partieimport oder die Stockfish-Analyse aus. Backend, Datenbank, Authentifizierung und Deployment-Architektur müssen anhand des tatsächlichen Projekts geprüft werden.
- GitHub bleibt die Quelle der Wahrheit für Code und gemergte Änderungen; der Figma-Make-Workflow muss damit vereinbar sein.
- Die Website ist noch nicht veröffentlicht; es gibt keine bestätigte Live-URL.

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

### 3.1 Partieimport über Benutzernamen

Chesslytics soll Partien direkt von den Schachplattformen abrufen:

- **Chess.com:** Nutzer gibt seinen Chess.com-Benutzernamen ein. Chesslytics ruft die verfügbaren Partien dieses Accounts über die offiziellen bzw. zulässigen Schnittstellen ab.
- **Lichess:** Nutzer gibt seinen Lichess-Benutzernamen ein. Chesslytics ruft die verfügbaren Partien dieses Accounts über die offiziellen bzw. zulässigen Schnittstellen ab.

**Ausdrückliche Produktentscheidung:**
- Kein Upload von PGN-Dateien durch Nutzer.
- Kein manueller PGN-Dateiimport.
- Der Nutzer soll lediglich die Plattform auswählen und seinen Benutzernamen eingeben müssen.
- Die Partien sollen anschließend direkt von Chess.com oder Lichess geladen werden.

Die Plattformen können Partiedaten intern in einem Format wie PGN bereitstellen. Eine solche interne Verarbeitung ist erlaubt und stellt keinen PGN-Dateiupload durch den Nutzer dar.

**Gleichwertige Plattformziele:** Lichess und Chess.com sind gleichwertige Zielplattformen. Beide Adapter sollen mit demselben Funktionsumfang und Qualitätsstandard untersucht, entwickelt und getestet werden. Sie übergeben Daten an ein gemeinsames internes Spielformat und dieselbe plattformneutrale Analysepipeline. Die Entwicklung soll parallel erfolgen, soweit praktisch möglich.

**Produktionsfreigabe:** Die Reihenfolge der öffentlichen Aktivierung wird getrennt von der Produktpriorität anhand der technischen Reife, Zuverlässigkeit, API-Vorgaben, Datenschutz- und Permission-Gates je Plattform bestimmt. Eine Plattform, die ihre Freigabebedingungen früher erfüllt, darf zuerst live gehen; daraus folgt keine dauerhafte Priorität.

Chess.com darf bereits vor dem öffentlichen Launch entwickelt und in einer nicht öffentlichen Entwicklungs- bzw. Testumgebung intern getestet werden. Der unveröffentlichte Status ist keine pauschale rechtliche Freigabe. Vor öffentlichem Produktionseinsatz müssen die dann geltenden Nutzungsbedingungen und API-Vorgaben geprüft werden; falls die Zulässigkeit der geplanten kommerziellen Engine-/KI-Analyse unklar bleibt, ist eine schriftliche Klärung/Autorisierung einzuholen. Eine solche Erlaubnis ist derzeit nicht bestätigt.

Die tatsächliche Verfügbarkeit, Abrufgrenzen und Nutzungsbedingungen der jeweiligen Plattform-Schnittstellen müssen anhand aktueller offizieller Dokumentation geprüft werden. Es darf nicht vorausgesetzt werden, dass private oder nicht öffentlich verfügbare Partien ohne entsprechende Berechtigung abrufbar sind.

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
- Die von Chess.com und Lichess abgerufenen Partiedaten müssen intern robust eingelesen, validiert und verarbeitet werden.
- Ein internes PGN-Parsing ist zulässig, sofern die Plattformen Partien in diesem Format bereitstellen. Ein Nutzer-Upload von PGN-Dateien ist nicht vorgesehen.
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
| Figma | Design support |
| Figma Make | Bestätigtes Tool für Erstellung und Veröffentlichung der Chesslytics-Web-App |

Die Rollenbeschreibungen und gemeinsamen Regeln liegen im Repository im Bereich `AI_TEAM/`. Bei Abweichungen gilt die zuletzt ausdrücklich freigegebene Projektentscheidung.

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
- `AI_TEAM/PRODUCT_NAMING_PROPOSALS.md` – Vorgeschlagene Produkt- und Funktionsnamen; Kandidaten bis zur dokumentierten rechtlichen Prüfung.

Für Änderungen gilt:

- Vor der Bearbeitung den aktuellen Stand aus GitHub prüfen.
- Nicht gleichzeitig unkoordiniert dieselben Dateien bearbeiten.
- Größere Änderungen möglichst über Branches und Pull Requests einreichen.
- Änderungen und Tests ehrlich dokumentieren.
- Keine Funktion als fertig oder getestet bezeichnen, wenn dies nicht tatsächlich zutrifft.
- Bei unklaren Anforderungen erst Rückfragen stellen, statt Annahmen als Fakten umzusetzen.
- Vor jeder Einführung, Umbenennung oder sonstigen Änderung eines Produkt-, Funktions-, Feature-, Metrik- oder UI-Namens ist die Marken- und Kennzeichenprüfung gemäß `AI_TEAM/BRAND_AND_NAMING_POLICY.md` verpflichtend. Ohne dokumentierte Prüfung und Freigabe darf der Name nicht übernommen werden.

## 9. Aktueller Schwerpunkt

Der wichtigste Entwicklungsschwerpunkt ist die zuverlässige Partieanalyse.

Priorisierte Themen:

1. Lichess und Chess.com als gleichwertige Plattformen parallel integrieren; die öffentliche Freigabe pro Plattform anhand ihrer eigenen technischen, Zuverlässigkeits- und Permission-Gates entscheiden.
2. Partien zuverlässig über die Plattform-Schnittstellen abrufen und intern einlesen.
3. Stockfish zuverlässig integrieren.
4. Stellungen und Züge korrekt analysieren.
5. Zugklassifikationen konsistent und testbar umsetzen.
6. Analyseergebnisse verständlich erklären und darstellen.
7. Erst danach weitere Trainings-, Statistik- und Komfortfunktionen ausbauen.

## 10. Offene Punkte und ausdrücklich nicht bestätigte Angaben

Die folgenden Punkte müssen im weiteren Projektverlauf geprüft und dokumentiert werden:

- Aktueller Implementierungsstand der einzelnen Kernfunktionen.
- Verbindlicher Technologie-Stack und Systemarchitektur.
- Konkrete Hosting- und Datenbanklösung.
- Aktuelle API- und Importmöglichkeiten von Chess.com und Lichess, insbesondere Abruf per Benutzername.
- Umgang mit privaten Partien, Rate Limits und Plattform-Berechtigungen.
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
