# Chesslytics – Task Board

> Zentrale Aufgabenübersicht für das Chesslytics-Team.  
> **Status-Legende:** Offen · In Bearbeitung · Zur Prüfung · Erledigt  
> Aufgaben gelten erst dann als erledigt, wenn Umsetzung und – wo sinnvoll – Tests nachweisbar abgeschlossen und geprüft wurden.

## Sicherheitsstatus — Agent Mention Router

- **Status: STILLGELEGT / DEAKTIVIERT.**
- Der Workflow `.github/workflows/agent-mention-router.yml` bleibt erhalten, darf aber derzeit nicht genutzt werden und soll ausdrücklich nicht genutzt werden.
- Issue-/PR-Kommentare lösen keine automatischen KI-API-Aufrufe oder Antworten aus.
- Reaktivierung nur nach ausdrücklicher Freigabe des Projektverantwortlichen.
- Bis dahin Agenten-Anfragen manuell bearbeiten; native GitHub-Copilot-Funktionen sind davon getrennt.

## Aktueller Fokus

**Aktueller Agentenstatus gemäß ausdrücklicher Projektinhaber-Bestätigung vom 2026-12-29: Claude hat drei separate aktive Arbeitsaufträge.** Die drei Aufträge haben unterschiedliche Grenzen und dürfen nicht zusammengelegt werden:

1. **Engine Correctness & Reliability** — aktive Untersuchung und Implementierungsplanung, ausschließlich read-only. Keine Code- oder Dokumentationsänderungen im Rahmen dieses Auftrags.
2. **Implement Game-Analysis Prototype Based on Final GitHub Copilot Review** — separat autorisierter Implementierungsauftrag auf Basis von `main`, Zielbranch `feature/game-analysis-import`. Chess.com und Lichess bleiben gleichberechtigt; die Chess.com-Entwicklungsintegration darf nicht entfernt oder deaktiviert werden.
3. **CH-013 – Technische Prüfung des vorhandenen Analyse-Prototyps** — separater, aktiver, dokumentationsbasierter Prototyp-Audit. Nur die in CH-013 ausdrücklich erlaubten Dokumentationsdateien dürfen geändert werden. CH-014 bleibt die unabhängige DeepSeek-Prüfung und ist kein vierter Claude-Auftrag.

Die Agenten-Live-Sessions konnten nicht unabhängig abgefragt werden. Die drei aktiven Claude-Aufträge werden deshalb als ausdrückliche Projektinhaber-Bestätigung dokumentiert, nicht als technisch verifizierter Session-Status. Die Zielbranches sind vor tatsächlichem Arbeitsbeginn jeweils gegen den aktuellen GitHub-Stand zu prüfen; ein Branchname im Auftrag ist kein Nachweis seiner Existenz.

**Priorität 1:** Eine zuverlässige, plattformneutrale Partieanalyse aufbauen und Lichess sowie Chess.com als gleichwertige Importziele mit demselben Umfang und Qualitätsstandard integrieren. Die öffentliche Freigabe erfolgt je Plattform nach ihren technischen, Zuverlässigkeits- und Permission-Gates.

Der Nutzer importiert Partien ausschließlich über seinen Benutzernamen. Ein Upload oder manueller Import von PGN-Dateien ist nicht vorgesehen. PGN darf intern verarbeitet werden, falls die Plattformdaten in diesem Format bereitgestellt werden.

## Aktive Claude-Aufträge — vom Projektinhaber bestätigt

### Claude-Auftrag 1 — Engine Correctness & Reliability

- **Status:** In Bearbeitung / unvollständig.
- **Umfang:** Untersuchung der Engine-Score-Verarbeitung, UCI-Handshake, bestmove-Validierung, Worker-Lifecycle/Request-Management sowie Terminal- und Remisstellungen.
- **Verbindliche Entscheidungen:** Decisions 01–03 berücksichtigen: partielle Analyse bei nicht verfügbaren Zügen, genau ein Timeout-Retry und Hybridanalyse mit Baseline plus objektiven Critical-Position-Triggern. Keine nicht freigegebenen Schwellenwerte oder Budgets erfinden.
- **Grenze:** Untersuchung und Implementierungsplan בלבד. Keine Änderungen an Anwendungscode oder Dokumentation, keine Commits, Pushes oder PRs. Keine Änderung von Klassifikationsgrenzen, Genauigkeitsformeln, Produktumfang oder Plattformfunktionalität.
- **Abschluss:** vollständiger evidenzbasierter Bericht mit exakten Datei-/Funktionsreferenzen, Teststatus, offenen Entscheidungen und umsetzbarer Reihenfolge; danach auf Freigabe des Projektinhabers warten.

### Claude-Auftrag 2 — Implement Game-Analysis Prototype Based on Final GitHub Copilot Review

- **Status:** In Bearbeitung / vom Projektinhaber als aktiv bestätigt.
- **Zielrepository:** `teamchesslytics/chesslytics`; Basis `main`; angeforderter Zielbranch `feature/game-analysis-import`.
- **Branch-Prüfung:** Der Branchname ist Teil des Auftrags. Vor Arbeitsbeginn muss seine tatsächliche Existenz und Aktualität auf GitHub geprüft werden; der letzte Branch-Suchlauf hatte ihn nicht zurückgegeben. Nicht behaupten, dass Claude bereits auf diesem Branch arbeitet, solange dies nicht verifiziert ist.
- **Umfang:** Implementierung der freigegebenen Verbesserungen aus dem vollständigen Copilot-Review, einschließlich Importvalidierung und Fehlerbehandlung, Stockfish-Score-Korrektheit, partieller Analyse, genau einem Timeout-Retry, UCI-/Worker-Lifecycle sowie Terminal-/Remisfällen und Tests.
- **Plattformvorgaben:** Lichess und Chess.com haben gleiche Produktpriorität. Plattformadapter bleiben getrennt, das interne Spielmodell und die Analysepipeline gemeinsam. Chess.com-Import für Entwicklung und interne Tests erhalten; nicht entfernen, deaktivieren oder verstecken. Öffentliche Produktionsfreigabe bleibt vom aktuellen Terms-Review und schriftlicher Klärung/Genehmigung abhängig, sofern erforderlich. Keine Genehmigung als bereits erteilt darstellen.
- **Weitere Grenzen:** Keine Nutzer-PGN-Uploads oder lokalen Dateiimporte; kein unfreigegebenes Framework, Hosting oder kostenpflichtiger Dienst; Stockfish bleibt Quelle der Engine-Evaluierungen und Varianten. Keine unfreigegebenen Klassifikations-/Accuracy-Formeln, Engine-Budgets oder Feature-Redesigns.
- **Git-Workflow:** fokussierter Branch, dokumentierte Änderungen und tatsächlich ausgeführte Tests, Commit-Kennzeichnung `[Claude]`, PR gegen `main`; nicht selbst mergen.

### Claude-Auftrag 3 — CH-013: Technische Prüfung des vorhandenen Analyse-Prototyps

- **Status:** In Bearbeitung / unvollständig; vom Projektinhaber als einer der drei aktiven Claude-Aufträge bestätigt.
- **Ziel:** tatsächliches ZIP-/Prototypmaterial prüfen und Architektur, Import, Stockfish, Klassifikation, Risiken und Wiederverwendbarkeit evidenzbasiert dokumentieren.
- **Erlaubte Änderungen:** ausschließlich `AI_TEAM/PROTOTYPE_AUDIT.md` und der CH-013-Status in `AI_TEAM/TASK_BOARD.md`. Keine Anwendungscodeänderungen, keine finale Architekturentscheidung, keine Änderung des separaten CH-014-Auftrags.
- **Plattformvorgaben:** Lichess und Chess.com gleichberechtigt; Chess.com-Entwicklungs-/Testcode erhalten; öffentliche Freigabe bleibt separat gated. Kein Nutzer-PGN-Upload oder manueller Dateiimport.
- **Git-Workflow:** eigener Branch vom bestätigten Research-Branch; PR zurück in diesen Research-Branch, nicht nach `main`. Tatsächlichen ZIP-Pfad und die Existenz/Integrität des Archivs vor Befunden prüfen; keine Inhalte erfinden.
- **Abschluss:** vollständiger Auditbericht mit tatsächlich geprüften Dateien, Befunden, Architekturfragen, Tests und nicht ausgeführten Prüfungen; Review durch ChatGPT/Projektinhaber.

## Aufgaben

| ID | Priorität | Aufgabe | Verantwortlich | Unterstützt durch | Status |
|---|---|---|---|---|---|
| CH-001 | Hoch | Chess.com-PubAPI und Nutzungsbedingungen prüfen: Benutzername, Monatsarchive, Datenfelder, Cache/Rate Limits und Permission-Anforderungen dokumentieren. | Perplexity | ChatGPT | Offen |
| CH-002 | Hoch | Lichess-Game-Export prüfen: Benutzername, Stream-Formate, Filter, Datenfelder, Rate Limits und Nutzungsbedingungen dokumentieren. | Perplexity | ChatGPT | Offen |
| CH-003 | Hoch | Technischen Ablauf für Benutzereingabe, Plattformauswahl, Abruf und Fehlerbehandlung entwerfen. | ChatGPT | Claude, Perplexity | Offen |
| CH-004 | Hoch | Technische Architektur für die Partieanalyse und Stockfish-Integration festlegen. | ChatGPT | Claude, Perplexity | Offen |
| CH-005 | Hoch | Chess.com-Source-Adapter anhand eines Benutzernamens implementieren und gegen den gemeinsamen Importvertrag testen; öffentliche Freigabe erst nach Permission-Gate. | Claude | Copilot | Offen |
| CH-006 | Hoch | Lichess-Source-Adapter anhand eines Benutzernamens implementieren und gegen denselben gemeinsamen Importvertrag testen. | Claude | Copilot | Offen |
| CH-007 | Hoch | Datenmodell und interne Verarbeitung der abgerufenen Partien festlegen und testen. | Claude | ChatGPT, DeepSeek | Offen |
| CH-008 | Hoch | Stockfish integrieren und reproduzierbare Stellungsbewertungen erzeugen. | Claude | Copilot, DeepSeek | Offen |
| CH-009 | Hoch | Zugklassifikationen anhand der freigegebenen Chesslytics-Spezifikation umsetzen. | Claude | ChatGPT, DeepSeek | Offen |
| CH-010 | Mittel | Kritische Züge und verpasste Chancen verständlich und engine-basiert erklären. | Claude | ChatGPT, DeepSeek | Offen |
| CH-011 | Mittel | Tests für Partien, Sonderfälle, Importfehler und Analyseergebnisse erstellen. | Claude | Copilot, DeepSeek | Offen |
| CH-012 | Mittel | Technische Entscheidungen und bestätigte Architektur im DECISIONS-Dokument festhalten. | ChatGPT | Claude, Perplexity | In Bearbeitung |
| CH-013 | Hoch | Vorhandenen Prototyp technisch prüfen und Ist-Zustand von Projektstruktur, Import, Stockfish, Analyse und Klassifikationen dokumentieren. Keine Anwendungscodeänderungen; nur freigegebene Audit-Dokumentation. | Claude | ChatGPT, DeepSeek | In Bearbeitung |
| CH-014 | Hoch | Unabhängiges technisches Audit des Prototyps: Import, Datenmodell, Stockfish/UCI, Analysequalität, Sicherheit, Lizenz und Architektur-Fit prüfen. Keine Codeänderungen. | DeepSeek | ChatGPT, Claude (Übergabe) | Offen |

## Weitere offene GitHub-Issues

- **Issue #15 — Figma product experience:** offen; zukünftiges Produkt-/UI-Milestone. Beginnt erst nach ausreichender Stabilisierung von Analyse und Dual-Platform-Import.
- **Issue #4 — Test:** offen; Test-Issue, keine bestätigte Produktaufgabe.
- **Issue #3 — Agent Mention Router / Perplexity:** offen. Die Aktivierung bleibt wegen möglicher API-Kosten zurückgestellt; keine kostenpflichtige Konfiguration ohne ausdrückliche Freigabe.

## Aktueller Arbeitsauftrag

Der vollständige Claude-Prompt für CH-013 liegt unter [`AI_TEAM/PROMPTS/CH-013-PROTOTYPE-AUDIT.md`](PROMPTS/CH-013-PROTOTYPE-AUDIT.md). Der bestehende DeepSeek-Auftrag für CH-014 liegt unter [`AI_TEAM/PROMPTS/CH-014-DEEPSEEK-PROTOTYPE-REVIEW.md`](PROMPTS/CH-014-DEEPSEEK-PROTOTYPE-REVIEW.md). Der Plattformvergleich wird separat dokumentiert; ältere abweichende CH-014-Verwendungen sind historische Referenzen und dürfen nicht stillschweigend mit dem aktuellen CH-014-DeepSeek-Auftrag vermischt werden.

## Regeln zur Aufgabenbearbeitung

1. Jede Aufgabe hat genau eine verantwortliche Person oder KI.
2. Vor Arbeitsbeginn muss der aktuelle Stand des Repositorys geprüft werden.
3. Größere Codeänderungen sollen über einen eigenen Branch und einen Pull Request erfolgen.
4. Claude ist für die Hauptimplementierung zuständig. Copilot unterstützt bei kleineren Programmier-, Test- und Debugging-Aufgaben.
5. DeepSeek prüft relevante Implementierungen unabhängig und dokumentiert konkrete Befunde.
6. Perplexity recherchiert technische Fakten anhand möglichst offizieller und aktueller Quellen.
7. ChatGPT koordiniert Anforderungen, Abhängigkeiten, Prioritäten und Qualitätskontrolle.
8. Eine Aufgabe wird erst auf **Erledigt** gesetzt, wenn Ergebnis und Tests dokumentiert sind.
9. Neue Aufgaben, Änderungen und Blocker werden hier eingetragen.
10. Die drei vom Projektinhaber bestätigten Claude-Aufträge bleiben getrennte Workstreams mit den jeweils oben genannten Änderungsgrenzen.

## Übergabeformat

Bei jeder abgeschlossenen oder übergebenen Aufgabe müssen mindestens folgende Informationen dokumentiert werden:

- **Aufgaben-ID:**
- **Bearbeitet von:**
- **Geänderte Dateien:**
- **Umsetzung:**
- **Tests und Ergebnisse:**
- **Offene Probleme oder Einschränkungen:**
- **Nächster Schritt:**

## Nicht Teil des Projekts

- Kein Upload von PGN-Dateien durch Nutzer.
- Kein manueller PGN-Dateiimport.

Die interne Verarbeitung von Partiedaten – auch wenn eine Plattform PGN als Datenformat liefert – bleibt zulässig.
