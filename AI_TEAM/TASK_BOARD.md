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

**Aktueller Arbeitsmodus — Owner-Entscheidung vom 2027-01-01:**

- Claude wird primär für Coding- und Implementierungsaufgaben eingeplant: neue Funktionen, Refactoring, Codeänderungen und Behebung bestätigter Bugs. Nicht-Coding-Aufgaben wie unabhängige QA, Review oder reine Recherche werden nicht Claude zugewiesen.
- Grok ist als vollständiger AIvenger mit fester Rolle aufgenommen: ergänzende Entwicklung und technische Analyse; übernimmt Coding-Aufgaben insbesondere dann, wenn Claude sein Wochenlimit erreicht, oder wenn der Projektverantwortliche Grok ausdrücklich zuweist. Grok ersetzt weder Copilot bei regulärer QA noch DeepSeek bei kritischen Reviews.
- GitHub Copilot übernimmt reguläre unabhängige technische QA: Tests ausführen/auswerten, Regressionen prüfen, Fehler reproduzieren und normale Code-/PR-Reviews. Copilot kann beim Schreiben von Tests unterstützen; die Testimplementierung bleibt eine Coding-Aufgabe.
- DeepSeek ist alleinige unabhängige Prüfinstanz für kritische Änderungen. Bei kritischen Änderungen erfolgt kein paralleles kritisches Review durch Copilot.
- ChatGPT verantwortet Anforderungsabgleich, manuelle/produktbezogene QA, Koordination und Dokumentation.
- GitHub Actions führt automatisierte CI-Prüfungen aus; es ist kein KI-Agent.
- CH-013 wird auf ausdrückliche Entscheidung des Projektinhabers gestrichen und nicht neu zugewiesen. CH-014 bleibt als DeepSeek-Prüfauftrag bestehen.
- Agenten-Live-Sessions können über die aktuelle Verbindung nicht verifiziert werden. Diese Rollenentscheidung dokumentiert keine tatsächliche Dispatch- oder Ausführungsbestätigung.

## Aufgaben## Aufgaben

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
| CH-011 | Mittel | Tests für Partien, Sonderfälle, Importfehler und Analyseergebnisse implementieren. | Claude | Copilot | Offen |
| CH-012 | Mittel | Technische Entscheidungen und bestätigte Architektur im DECISIONS-Dokument festhalten. | ChatGPT | Claude, Perplexity | In Bearbeitung |
| CH-014 | Hoch | Unabhängiges technisches Audit des Prototyps: Import, Datenmodell, Stockfish/UCI, Analysequalität, Sicherheit, Lizenz und Architektur-Fit prüfen. Keine Codeänderungen. | DeepSeek | ChatGPT (Übergabe) | Offen |

## Weitere offene GitHub-Issues

- **Issue #15 — Figma product experience:** offen; zukünftiges Produkt-/UI-Milestone. Beginnt erst nach ausreichender Stabilisierung von Analyse und Dual-Platform-Import.
- **Issue #4 — Test:** offen; Test-Issue, keine bestätigte Produktaufgabe.
- **Issue #3 — Agent Mention Router / Perplexity:** offen. Die Aktivierung bleibt wegen möglicher API-Kosten zurückgestellt; keine kostenpflichtige Konfiguration ohne ausdrückliche Freigabe.

## Aktueller Arbeitsauftrag

Der bestehende DeepSeek-Auftrag für CH-014 liegt unter [`AI_TEAM/PROMPTS/CH-014-DEEPSEEK-PROTOTYPE-REVIEW.md`](PROMPTS/CH-014-DEEPSEEK-PROTOTYPE-REVIEW.md). CH-013 wurde vom Projektinhaber gestrichen; der alte CH-013-Prompt ist nicht mehr als aktiver Auftrag zu verwenden. Der Plattformvergleich wird separat dokumentiert; ältere abweichende CH-014-Verwendungen sind historische Referenzen und dürfen nicht stillschweigend mit dem aktuellen CH-014-DeepSeek-Auftrag vermischt werden.

## Regeln zur Aufgabenbearbeitung

1. Jede Aufgabe hat genau eine verantwortliche Person oder KI.
2. Vor Arbeitsbeginn muss der aktuelle Stand des Repositorys geprüft werden.
3. Größere Codeänderungen sollen über einen eigenen Branch und einen Pull Request erfolgen.
4. Claude ist primärer Coding-Agent; Grok ist ergänzender Coding- und Analyseagent und kann bei Claude-Limit Coding-Aufgaben übernehmen. Copilot unterstützt bei regulären Tests, Debugging, Fehlerreproduktion und normalen Code-/PR-Reviews.
5. DeepSeek ist alleinige unabhängige Prüfinstanz für kritische Änderungen; Copilot führt für dieselbe kritische Änderung kein paralleles kritisches Review durch.
6. Perplexity recherchiert technische Fakten anhand möglichst offizieller und aktueller Quellen.
7. ChatGPT koordiniert Anforderungen, Abhängigkeiten, Prioritäten und Qualitätskontrolle.
8. Eine Aufgabe wird erst auf **Erledigt** gesetzt, wenn Ergebnis und Tests dokumentiert sind.
9. Neue Aufgaben, Änderungen und Blocker werden hier eingetragen.
10. Nicht-Coding-Aufgaben werden nicht Claude zugewiesen. CH-013 ist gestrichen; CH-014 bleibt als separater DeepSeek-Auftrag bestehen.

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
