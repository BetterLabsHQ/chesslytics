# Chesslytics – Task Board

> Zentrale Aufgabenübersicht für das Chesslytics-Team.  
> **Status-Legende:** Offen · In Bearbeitung · Zur Prüfung · Erledigt  
> Aufgaben gelten erst dann als erledigt, wenn die Umsetzung nachweisbar abgeschlossen und – wo sinnvoll – getestet wurde.

## Aktueller Fokus

**Aktueller nächster Schritt: CH-013/CH-014 – den vorhandenen Analyse-Prototyp technisch untersuchen. Claude hat CH-013 begonnen, kann die Arbeit aktuell aber wegen seines Nutzungslimits nicht abschließen. DeepSeek übernimmt mit CH-014 eine unabhängige Prüfung.**

**Priorität 1: Eine zuverlässige, plattformneutrale Partieanalyse aufbauen und Lichess sowie Chess.com als gleichwertige Importziele mit demselben Umfang und Qualitätsstandard integrieren. Die öffentliche Freigabe erfolgt je Plattform nach ihren technischen, Zuverlässigkeits- und Permission-Gates.**

Der Nutzer importiert Partien ausschließlich über seinen Benutzernamen. Ein Upload oder manueller Import von PGN-Dateien ist nicht vorgesehen. PGN darf intern verarbeitet werden, falls die Plattformdaten in diesem Format bereitgestellt werden.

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
| CH-013 | Hoch | Vorhandenen ZIP-Prototyp statisch untersuchen und Ist-Zustand von Projektstruktur, Import, Stockfish, Analyse und Klassifikationen dokumentieren. Keine Codeänderungen. | Claude | ChatGPT, DeepSeek | In Bearbeitung (durch Nutzungslimit unterbrochen) |
| CH-014 | Hoch | Unabhängiges technisches Audit des ZIP-Prototyps: Import, Datenmodell, Stockfish/UCI, Analysequalität, Sicherheit, Lizenz und Architektur-Fit prüfen. Keine Codeänderungen. | DeepSeek | ChatGPT, Claude (Übergabe) | Offen |

## Aktueller Arbeitsauftrag

Der vollständige Claude-Prompt für CH-013 liegt unter [`AI_TEAM/PROMPTS/CH-013-PROTOTYPE-AUDIT.md`](PROMPTS/CH-013-PROTOTYPE-AUDIT.md). Der bestehende DeepSeek-Auftrag für CH-014 liegt unter [`AI_TEAM/PROMPTS/CH-014-DEEPSEEK-PROTOTYPE-REVIEW.md`](PROMPTS/CH-014-DEEPSEEK-PROTOTYPE-REVIEW.md) und betrifft das unabhängige Prototyp-Review. Der zusätzlich vorliegende Vergleich der Importplattformen wird separat als Plattform-Audit dokumentiert. **Hinweis zur Aufgaben-ID:** Die Bezeichnung CH-014 wurde in der bisherigen Prompt-/Projektkommunikation auch für den Plattformvergleich verwendet; das aktuelle Repository-Board weist CH-014 jedoch dem Prototyp-Review zu. Diese ID-Zuordnung muss vor einer Statusänderung geklärt werden. Beide Reviews bleiben read-only; Anwendungscode darf dadurch nicht verändert werden.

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
