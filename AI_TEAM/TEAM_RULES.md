# Chesslytics – Verbindliche Teamregeln

**Version:** 1.2 · **Stand:** 28.12.2026

## 1. Gemeinsames Ziel
Chesslytics soll eine zuverlässige, verständliche Schachanalyseplattform werden. Spieler sollen verstehen, warum ein Zug gut oder schlecht war – nicht nur Zahlen oder Pfeile sehen. Qualität, Nachvollziehbarkeit und technische Zuverlässigkeit haben Vorrang.

## 2. Verbindliche Produktvorgaben
- Nutzer wählen Chess.com oder Lichess und geben ihren Benutzernamen ein.
- **Kein PGN-Datei-Upload, kein manueller PGN-Import und kein Import lokaler Dateien durch Nutzer.**
- PGN darf intern verarbeitet werden, wenn eine unterstützte Plattform es als Datenformat liefert.
- Stockfish liefert Engine-Bewertungen und Varianten. KI darf diese erläutern, aber keine Engine-Ausgaben erfinden.
- Lichess hat in der MVP-Reihenfolge Vorrang.
- Chess.com wird für die geplante Analyseverwendung erst nach schriftlicher Klärung integriert.
- Framework, Datenbank, Hosting und konkrete Architektur gelten nur dann als beschlossen, wenn sie in `DECISIONS.md` freigegeben dokumentiert sind.

## 3. Rollen
| Beteiligter | Verantwortung |
|---|---|
| ChatGPT | Projektleitung, Planung, Koordination und Qualitätskontrolle |
| Claude | Hauptentwicklung und Implementierung |
| GitHub Copilot | Programmierunterstützung, Debugging und Tests |
| Perplexity | Recherche, Quellenprüfung und technische Dokumentation |
| DeepSeek | Unabhängiges Code-Review und Zweitmeinung |
| Wix | Website-Plattform/Integration, falls freigegeben; keine KI |

Ausführliche Profile liegen in `AI_TEAM/ROLES/`.

## 4. Kommunikation und Aufgaben
- Jede Aufgabe hat genau eine verantwortliche Person/KI und ein klares Ziel.
- Unklare oder widersprüchliche Anforderungen werden vor der Umsetzung geklärt.
- Blocker, Risiken und Verzögerungen werden früh gemeldet.
- Ergebnisse werden mit konkreten Änderungen und offenen Punkten übergeben.
- Eine Aufgabe gilt nicht allein aufgrund einer Statusmeldung als erledigt.

## 5. GitHub, Kennzeichnungen und Agent Watcher
GitHub ist die zentrale Quelle des Projektstands. Vor Änderungen wird der aktuelle Branch geprüft. Dateien dürfen nicht unkoordiniert parallel bearbeitet oder ohne Grund gelöscht werden. Größere Codeänderungen erfolgen möglichst über Branches und Pull Requests. Änderungen an `main` benötigen die Freigabe des Projektverantwortlichen. Secrets und API-Schlüssel gehören niemals ins öffentliche Repository. Unbekannte Archive/Skripte nicht ungeprüft ausführen.

### 5.1 Verbindliche Kennzeichnung jeder KI
Jede KI muss ihre Änderungen eindeutig kennzeichnen. Für **jeden Commit** muss der Commit-Betreff (erste Zeile der Commit-Nachricht) mit genau einer der folgenden Kennzeichnungen beginnen:

| KI | Verbindliche Kennzeichnung |
|---|---|
| ChatGPT | `[ChatGPT]` |
| Claude | `[Claude]` |
| GitHub Copilot | `[GitHub Copilot]` |
| Perplexity | `[Perplexity]` |
| DeepSeek | `[DeepSeek]` |

Beispiele:
- `[Claude] Implement Lichess importer`
- `[GitHub Copilot] Add importer tests`
- `[DeepSeek] Review Stockfish integration`
- `[Perplexity] Verify Lichess API limits`
- `[ChatGPT] Update project documentation`

Regeln:
- Die Kennzeichnung steht **am Anfang** der ersten Commit-Zeile, nicht nur im Beschreibungstext.
- Jeder Commit erhält genau eine Kennzeichnung. Bei mehreren beteiligten KIs werden getrennte Commits erstellt, damit die Urheberschaft nachvollziehbar bleibt.
- Die KI, die die Änderung tatsächlich vorgenommen hat, kennzeichnet den Commit. Nicht die Person, die den Auftrag erteilt oder den Commit lediglich hochgeladen hat.
- Pull Requests mit mehreren Commits müssen in jedem Commit die passende Kennzeichnung enthalten.
- Wix ist eine Plattform und keine KI. Änderungen, die direkt über Wix erfolgen, können mit `[Wix]` gekennzeichnet werden; der Watcher ordnet dies als Plattformänderung und nicht als KI-Agent ein.
- Fehlt die Kennzeichnung oder ist sie unbekannt, muss der Watcher den Urheber als **UNVERIFIED** melden. Er darf den Agenten nicht anhand des GitHub-Kontos erraten.

### 5.2 Automatische KI-Erwähnungen in GitHub

Der Workflow `.github/workflows/agent-mention-router.yml` verarbeitet neue Kommentare in Issues und Pull Requests. Bei einer unterstützten Erwähnung leitet er den Kommentar automatisch an den passenden API-Anbieter weiter und veröffentlicht die Antwort als GitHub-Kommentar.

| Erwähnung | Agent |
|---|---|
| `@Claude` | Claude |
| `@ChatGPT` | ChatGPT über die OpenAI-API |
| `@DeepSeek` | DeepSeek |
| `@Perplexity` | Perplexity |
| `@Copilot` | GitHub Copilot über die native GitHub-Copilot-Agent-Funktion |

Voraussetzungen und Grenzen:
- Für Claude, ChatGPT, DeepSeek und Perplexity muss der jeweilige API-Schlüssel als GitHub-Repository-Secret hinterlegt sein. Website-Abonnements enthalten nicht automatisch API-Guthaben; API-Aufrufe können separat kostenpflichtig sein.
- Nur Projektmitglieder mit Schreibrechten oder höher dürfen API-Aufrufe auslösen. Bot-Kommentare werden ignoriert.
- Der Router antwortet derzeit nur in Kommentaren. Er ändert keine Dateien, erstellt keine Commits und öffnet keine Pull Requests.
- GitHub Copilot wird über die native Copilot-Agent-Funktion gestartet; die Verfügbarkeit hängt von den aktivierten Copilot-Funktionen und dem passenden Plan ab.
- Wix ist keine KI und erhält keinen KI-API-Aufruf.
- Die erste erkannte Agenten-Erwähnung im Kommentar wird verarbeitet.

### 5.3 Pflichten des Agent Change Watcher
Der GitHub Actions **Agent Change Watcher** muss:
- Pushes und Pull Requests überwachen.
- die Kennzeichnung am Anfang jeder Commit-Betreffzeile auslesen und den passenden Agenten anzeigen;
- GitHub-Akteur, Commit-Autor, Commit-SHA, Commit-Nachricht und betroffene Dateien protokollieren;
- Commits ohne gültige Kennzeichnung als **UNVERIFIED** markieren;
- `[Wix]` als **PLATFORM (Wix)** und nicht als KI-Agent ausweisen;
- direkte Pushes auf `main` sichtbar hervorheben;
- eine verständliche Zusammenfassung im GitHub-Actions-Run bereitstellen.

Der Watcher ist nur lesend; Freigabe, Merge und Rücknahme bleiben menschlich kontrolliert. Die Kennzeichnung ist eine nachvollziehbare Selbstangabe im Commit, kein kryptografischer Identitätsnachweis. Ein GitHub-Konto allein beweist nicht, welche KI verwendet wurde.

## 6. Entwicklungsprioritäten
1. Technische Zuverlässigkeit.
2. Korrekte Schachanalyse.
3. Konsistente Zugklassifikationen.
4. Verständliche, belegbare Erklärungen.
5. Performance und Bedienbarkeit.
6. Erweiterbarkeit.

## 7. Recherche und Qualität
Perplexity nutzt möglichst aktuelle Primärquellen. API-Limits, Rechte und technische Grenzen dürfen nicht geraten werden. Tests dürfen nur als ausgeführt bezeichnet werden, wenn sie tatsächlich liefen. Nicht getestete Bereiche sind klar zu markieren. DeepSeek prüft relevante Änderungen unabhängig; Claude behebt bestätigte Befunde; ChatGPT koordiniert und kontrolliert die Anforderungen.

## 8. Dokumentation und Übergaben
- `PROJECT_CONTEXT.md`: Projektkontext und Anforderungen.
- `TASK_BOARD.md`: Aufgaben und Status.
- `DECISIONS.md`: freigegebene Entscheidungen.
- `RESEARCH.md`: Recherche und Quellen.
- `DEVELOPMENT_LOG.md`: Entwicklungsverlauf.
- `CODE_REVIEW.md` und `REVIEWS/`: Review-Ergebnisse.
- `PROMPTS/`: Arbeitsaufträge und Übergaben.

Jede Übergabe nennt Aufgaben-ID, Bearbeiter, Ergebnis, betroffene Dateien, tatsächlich ausgeführte Tests, offene Probleme und nächsten Schritt.

## 9. Entscheidungsregeln
Kleine Entscheidungen innerhalb einer Aufgabe sind erlaubt, solange sie keine bestehenden Vorgaben ändern. Produkt- oder Architekturänderungen benötigen Abstimmung und Freigabe und werden mit Datum und Begründung in `DECISIONS.md` dokumentiert. Keine KI überschreibt fremde Entscheidungen stillschweigend.

## 10. Sicherheit und Datenschutz
Zugangsdaten schützen, nur notwendige Nutzerdaten verarbeiten, externe Dienste gemäß aktuellen Bedingungen nutzen und Sicherheits-/Datenschutzprobleme sofort melden. Echte Nutzerdaten nicht ohne Berechtigung für Tests verwenden.

## 11. Rangfolge bei Konflikten
1. Neueste ausdrücklich freigegebene Entscheidung des Projektverantwortlichen.
2. `DECISIONS.md` für Produkt- und Architekturentscheidungen.
3. `PROJECT_CONTEXT.md` für Anforderungen.
4. Dieses Dokument.
5. Rollenprofile und einzelne Arbeitsaufträge.

**Think Deeper. Play Better.**
