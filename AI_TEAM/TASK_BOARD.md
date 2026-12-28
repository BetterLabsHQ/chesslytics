# Chesslytics – Task Board

> Zentrale Aufgabenübersicht für das Chesslytics-Team.  
> **Status-Legende:** Offen · In Bearbeitung · Zur Prüfung · Erledigt  
> Aufgaben gelten erst dann als erledigt, wenn die Umsetzung nachweisbar abgeschlossen und – wo sinnvoll – getestet wurde.

## Aktueller Fokus

**Priorität 1: Eine zuverlässige Partieanalyse auf Basis von Chess.com- und Lichess-Partien aufbauen.**

Der Nutzer importiert Partien ausschließlich über seinen Benutzernamen. Ein Upload oder manueller Import von PGN-Dateien ist nicht vorgesehen. PGN darf intern verarbeitet werden, falls die Plattformdaten in diesem Format bereitgestellt werden.

## Aufgaben

| ID | Priorität | Aufgabe | Verantwortlich | Unterstützt durch | Status |
|---|---|---|---|---|---|
| CH-001 | Hoch | Offizielle Schnittstellen von Chess.com prüfen: Partien anhand eines Benutzernamens abrufen, verfügbare Daten, Grenzen und Nutzungsbedingungen dokumentieren. | Perplexity | ChatGPT | Offen |
| CH-002 | Hoch | Offizielle Lichess-Schnittstellen prüfen: Partien anhand eines Benutzernamens abrufen, verfügbare Daten, Grenzen und Nutzungsbedingungen dokumentieren. | Perplexity | ChatGPT | Offen |
| CH-003 | Hoch | Technischen Ablauf für Benutzereingabe, Plattformauswahl, Abruf und Fehlerbehandlung entwerfen. | ChatGPT | Claude, Perplexity | Offen |
| CH-004 | Hoch | Technische Architektur für die Partieanalyse und Stockfish-Integration festlegen. | ChatGPT | Claude, Perplexity | Offen |
| CH-005 | Hoch | Import von Chess.com-Partien anhand eines Benutzernamens implementieren. | Claude | Copilot | Offen |
| CH-006 | Hoch | Import von Lichess-Partien anhand eines Benutzernamens implementieren. | Claude | Copilot | Offen |
| CH-007 | Hoch | Datenmodell und interne Verarbeitung der abgerufenen Partien festlegen und testen. | Claude | ChatGPT, DeepSeek | Offen |
| CH-008 | Hoch | Stockfish integrieren und reproduzierbare Stellungsbewertungen erzeugen. | Claude | Copilot, DeepSeek | Offen |
| CH-009 | Hoch | Zugklassifikationen anhand der freigegebenen Chesslytics-Spezifikation umsetzen. | Claude | ChatGPT, DeepSeek | Offen |
| CH-010 | Mittel | Kritische Züge und verpasste Chancen verständlich und engine-basiert erklären. | Claude | ChatGPT, DeepSeek | Offen |
| CH-011 | Mittel | Tests für Partien, Sonderfälle, Importfehler und Analyseergebnisse erstellen. | Claude | Copilot, DeepSeek | Offen |
| CH-012 | Mittel | Technische Entscheidungen und bestätigte Architektur im DECISIONS-Dokument festhalten. | ChatGPT | Claude, Perplexity | Offen |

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
