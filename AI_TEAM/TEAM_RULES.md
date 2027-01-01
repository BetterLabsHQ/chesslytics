# Chesslytics – Verbindliche Teamregeln

**Version:** 1.4 · **Stand:** 01.01.2027

## 1. Gemeinsames Ziel
Chesslytics soll eine zuverlässige, verständliche Schachanalyseplattform werden. Spieler sollen verstehen, warum ein Zug gut oder schlecht war – nicht nur Zahlen oder Pfeile sehen. Qualität, Nachvollziehbarkeit und technische Zuverlässigkeit haben Vorrang.

## 2. Verbindliche Produktvorgaben
- Nutzer wählen Chess.com oder Lichess und geben ihren Benutzernamen ein.
- **Kein PGN-Datei-Upload, kein manueller PGN-Import und kein Import lokaler Dateien durch Nutzer.**
- PGN darf intern verarbeitet werden, wenn eine unterstützte Plattform es als Datenformat liefert.
- Stockfish liefert Engine-Bewertungen und Varianten. KI darf diese erläutern, aber keine Engine-Ausgaben erfinden.
- Lichess und Chess.com sind gleichwertige Produkt- und Integrationsziele; beide Adapter werden mit gleichem Umfang und Qualitätsstandard entwickelt und getestet.
- Die Reihenfolge der öffentlichen Freigabe ist gate-driven und richtet sich nach technischen, Zuverlässigkeits-, API- und Permission-Anforderungen je Plattform.
- Chess.com darf intern entwickelt und getestet werden; vor der produktiven Nutzung der geplanten Analysefunktion ist bei fortbestehender Unklarheit eine schriftliche Klärung/Autorisierung erforderlich. Eine Erlaubnis gilt nicht als bestätigt.
- Framework, Datenbank, Hosting und konkrete Architektur gelten nur dann als beschlossen, wenn sie in `DECISIONS.md` freigegeben dokumentiert sind.

## 3. Rollen
| Beteiligter | Verantwortung |
|---|---|
| ChatGPT | Projektleitung, Planung, Koordination und Qualitätskontrolle |
| Claude | Primärer Entwickler für Coding- und Implementierungsaufgaben |
| Grok | Zusätzlicher KI-Entwicklungs- und Analyseagent; übernimmt Coding-Aufgaben bei Claude-Limit oder ausdrücklicher Zuweisung und unterstützt bei Buganalyse, technischen Lösungsansätzen, Architektur-/Produktfragen und Recherche |
| GitHub Copilot | Reguläre technische QA, Testausführung/-auswertung, Regressionen, Fehlerreproduktion, Debugging-Unterstützung und normale Code-Reviews |
| Perplexity | Recherche, Quellenprüfung und technische Dokumentation |
| DeepSeek | Alleinige unabhängige Prüfinstanz für kritische Änderungen |
| Figma | UI/UX-Design, Prototypen und Designsystem |
| GitHub | Zentrale Versionsverwaltung und Zusammenarbeit am Quellcode |
| Vercel | Hosting und Deployment, sofern in `DECISIONS.md` freigegeben |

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
| Grok | `[Grok]` |
| Grok | `[Grok]` |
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
- Grok verwendet ausschließlich den Marker `[Grok]`, wenn Grok die Änderung tatsächlich vorgenommen hat.
- Die KI, die die Änderung tatsächlich vorgenommen hat, kennzeichnet den Commit. Nicht die Person, die den Auftrag erteilt oder den Commit lediglich hochgeladen hat.
- Pull Requests mit mehreren Commits müssen in jedem Commit die passende Kennzeichnung enthalten.
- Fehlt die Kennzeichnung oder ist sie unbekannt, muss der Watcher den Urheber als **UNVERIFIED** melden. Er darf den Agenten nicht anhand des GitHub-Kontos erraten.

### 5.2 Automatische KI-Erwähnungen in GitHub — DEAKTIVIERT

**Status: STILLGELEGT. Der Mention-Router darf derzeit nicht genutzt werden und soll ausdrücklich nicht genutzt werden.**

- Der Workflow `.github/workflows/agent-mention-router.yml` bleibt als Referenz im Repository erhalten, ist aber technisch deaktiviert.
- Automatische Erwähnungen in Issue- und PR-Kommentaren lösen keine KI-Aufrufe und keine automatischen Antworten mehr aus.
- Die Implementierung wird weder gelöscht noch durch manuelle Ausführung aktiviert.
- Eine Reaktivierung oder erneute Nutzung ist nur nach ausdrücklicher Freigabe des Projektverantwortlichen zulässig.
- Bis dahin müssen Agenten-Anfragen manuell über die jeweiligen KI-Oberflächen bearbeitet werden. GitHub Copilot kann unabhängig davon über native GitHub-Funktionen verwendet werden, soweit verfügbar.

### 5.3 Manuelle tägliche Mention-Kontrolle
Solange keine kostenpflichtigen API-Schlüssel eingerichtet sind, kann das Team die Mentions manuell bearbeiten:
- Der Projektverantwortliche kann GitHub Copilot bitten, neue Mentions und offene KI-Anfragen in Issues und Pull Requests seit der letzten Kontrolle zusammenzustellen.
- Copilot muss die Fundstellen mit Issue-/PR-Nummer und Link nennen. Es darf nicht behaupten, vollständig geprüft zu haben, wenn es keinen Zugriff auf alle relevanten Diskussionen hat.
- Die Anfragen werden anschließend manuell an die zuständige KI weitergegeben und deren Antworten bei Bedarf in GitHub dokumentiert.
- Copilot darf bei dieser Kontrolle keine Dateien ändern, Kommentare veröffentlichen, Commits erstellen oder Pull Requests öffnen, sofern dies nicht separat beauftragt wurde.

### 5.4 Pflichten des Agent Change Watcher
Der GitHub Actions **Agent Change Watcher** muss:
- Pushes und Pull Requests überwachen;
- die Kennzeichnung am Anfang jeder Commit-Betreffzeile auslesen und den passenden Agenten anzeigen;
- GitHub-Akteur, Commit-Autor, Commit-SHA, Commit-Nachricht und betroffene Dateien protokollieren;
- Commits ohne gültige Kennzeichnung als **UNVERIFIED** markieren;
- direkte Pushes auf `main` sichtbar hervorheben;
- eine verständliche Zusammenfassung im GitHub-Actions-Run bereitstellen.

Der Watcher ist nur lesend; Freigabe, Merge und Rücknahme bleiben menschlich kontrolliert. Die Kennzeichnung ist eine nachvollziehbare Selbstangabe im Commit, kein kryptografischer Identitätsnachweis. Ein GitHub-Konto allein beweist nicht, welche KI verwendet wurde.

## 6. Codebereitstellung und Dateiverwaltung
GitHub ist die zentrale und maßgebliche Quelle für den vollständigen Anwendungscode.

- Implementierter Code wird als **einzelne, korrekt benannte und am richtigen Repository-Pfad abgelegte Dateien** in GitHub bereitgestellt.
- Vollständige Implementierungen dürfen nicht ausschließlich als Code-Snippets in Chatnachrichten, Issues oder Kommentaren abgegeben werden.
- ZIP-Dateien sind nicht das reguläre Format für laufende Codeänderungen. Sie dürfen zur einmaligen Übergabe oder Sicherung eines bestehenden Projekts verwendet werden. Vor der Integration müssen Inhalt, Struktur und Abhängigkeiten geprüft werden.
- Bestehende Dateien sind zu aktualisieren, statt unnötig parallele oder doppelte Implementierungen anzulegen.
- Vor einer Änderung muss geprüft werden, ob die Datei bereits existiert und welche Abhängigkeiten sie hat.
- Änderungen erfolgen möglichst in einem eigenen Branch und werden über einen Pull Request zur Prüfung vorgelegt. Keine direkten Änderungen an `main` ohne Freigabe.
- Jeder Pull Request nennt Zweck, hinzugefügte/geänderte/gelöschte Dateien, Abhängigkeiten, tatsächlich ausgeführte Tests und bekannte Einschränkungen.
- Dokumentation, Erklärungen, Pläne und Reviews dürfen weiterhin als Text übergeben werden.
- Binärdateien und Assets, die sich nicht sinnvoll als Quelltext darstellen lassen, werden als einzelne Dateien an einem passenden Pfad abgelegt.
- Zugangsdaten, API-Schlüssel und andere Secrets dürfen niemals in Quellcode, Commits, Issues oder Pull Requests eingefügt werden.

## 7. Figma-Design und technische Umsetzung
Figma ist die maßgebliche Arbeitsumgebung für UI/UX-Designs und Prototypen. GitHub bleibt die maßgebliche Quelle für den tatsächlich ausführbaren Anwendungscode.

- Figma-Designs beschreiben das gewünschte Erscheinungsbild und Verhalten. Sie gelten nicht automatisch als implementierte oder funktionsfähige Website.
- Designs müssen von einer zuständigen Entwicklungs-KI oder einem Entwickler in wiederverwendbare Komponenten und tatsächlichen Anwendungscode umgesetzt werden.
- Wenn Figma Make einen GitHub-Export bzw. eine Repository-Verbindung anbietet, darf diese verwendet werden. Vor dem Übernehmen der Änderungen müssen Branch, Dateipfade, Änderungen und mögliche Konflikte geprüft werden.
- Bei normalen Figma-Design-Dateien werden Designinformationen über den verfügbaren Figma-Workflow/MCP an die Entwicklung übergeben. Die Implementierung wird anschließend als einzelne Dateien in GitHub gespeichert.
- Vorhandene Partieanalyse-Funktionen, Stockfish-Integration, Datenverarbeitung und Tests dürfen beim Übertragen des Designs nicht versehentlich entfernt oder durch reine Design-Dummys ersetzt werden.
- Design und Funktionalität müssen gemeinsam geprüft werden: Desktop, Tablet und Mobilgeräte sowie Lade-, Fehler- und Leerzustände.
- Änderungen an bestehenden Komponenten und Designsystemen sollen konsistent mit den Figma-Vorgaben umgesetzt werden.
- Bei Abweichungen zwischen Design und vorhandener Funktionalität muss die zuständige Person den Konflikt dokumentieren und vor größeren Änderungen klären.

## 8. Hosting und Veröffentlichung
Vercel kann für Build und Hosting der Website eingesetzt werden, sofern die Hosting-Entscheidung in `DECISIONS.md` freigegeben ist.

- Vercel wird mit dem maßgeblichen GitHub-Repository verbunden.
- Build-Befehl, Framework-Preset, Ausgabeverzeichnis, Umgebungsvariablen und erforderliche Services müssen korrekt konfiguriert sein.
- Secrets werden ausschließlich in den geschützten Projekt-/Deployment-Einstellungen hinterlegt, niemals im Repository.
- Ein Deployment gilt erst dann als erfolgreich, wenn der Build abgeschlossen ist und die bereitgestellte Website praktisch geprüft wurde.
- Vorhandene Analysefunktionen, API-Verbindungen und sicherheitsrelevante Einstellungen müssen auch in der veröffentlichten Umgebung getestet werden.
- Produktionsänderungen erfolgen kontrolliert. Fehlerhafte Deployments müssen nachvollziehbar zurückgerollt werden können.
- Ein erfolgreicher Figma-Export oder GitHub-Commit bedeutet nicht automatisch, dass die Website bereits erfolgreich veröffentlicht wurde.

## 9. Entwicklungsprioritäten
1. Technische Zuverlässigkeit.
2. Korrekte Schachanalyse.
3. Konsistente Zugklassifikationen.
4. Verständliche, belegbare Erklärungen.
5. Performance und Bedienbarkeit.
6. Erweiterbarkeit.

## 10. Recherche und Qualität
Perplexity nutzt möglichst aktuelle Primärquellen. API-Limits, Rechte und technische Grenzen dürfen nicht geraten werden. Tests dürfen nur als ausgeführt bezeichnet werden, wenn sie tatsächlich liefen. Nicht getestete Bereiche sind klar zu markieren. Copilot übernimmt reguläre unabhängige QA und Reviews. Bei kritischen Änderungen ist DeepSeek alleinige unabhängige Prüfinstanz; Copilot führt dafür kein paralleles kritisches Review durch. Claude implementiert Coding-Aufgaben und behebt bestätigte Befunde. ChatGPT koordiniert, übernimmt manuelle/produktbezogene QA und kontrolliert die Anforderungen.

### 10.1 Verbindliche Abgrenzung kritischer Änderungen
Eine Änderung gilt als **kritisch**, wenn sie das grundlegende Verhalten oder eine zentrale technische Garantie von Chesslytics verändert. Es reicht nicht aus, dass eine Änderung lediglich eine kritische Komponente berührt.

Kritische Bereiche, in denen eine grundlegende Verhaltensänderung besonders relevant ist:
- **Stockfish/Engine:** Engine-Integration, UCI-Kommunikation, Stellungsbewertung oder Variantenberechnung.
- **Analysequalität:** Zugklassifikation, Genauigkeitsberechnung, Erkennung/Bewertung von Blundern und Fehlern sowie die fachliche Semantik der Analyse.
- **Datenverarbeitung und Integrität:** PGN-Verarbeitung, Spielimport, internes Spieldatenmodell und Garantien zur Vollständigkeit/Korrektheit von Spieldaten.
- **Architektur und zentrale Schnittstellen:** Analysepipeline, grundlegende Systemarchitektur und zentrale interne oder öffentliche Verträge.
- **Sicherheit und Datenschutz:** Authentifizierung, Berechtigungen, Datenschutzgrenzen und sicherheitsrelevante Backend-Änderungen.
- **Plattformintegration:** grundlegende Änderungen an Chess.com- oder Lichess-Adaptern, sofern sie Importzuverlässigkeit, Datenintegrität oder den gemeinsamen Importvertrag beeinflussen.

**Abgrenzung anhand der tatsächlichen Auswirkung:**
- Eine kleine, isolierte Fehlerkorrektur in einem dieser Module ist normalerweise nicht kritisch, wenn sie das bestehende Verhalten nicht grundlegend verändert, keine zentrale Garantie verändert und die Auswirkungen durch passende Tests begrenzt sind.
- Eine Änderung ist kritisch, sobald sie Analyseergebnisse oder deren Bedeutung, Datenintegrität, Sicherheitsgarantien, zentrale Schnittstellen oder grundlegende Systemabläufe verändert – auch wenn der Codeumfang klein ist.
- Bei unklarer Auswirkung wird die Änderung vor dem Review als kritisch eingestuft, bis die Auswirkung geklärt ist.

**Review-Zuständigkeit:**
- Reguläre, nicht kritische Änderungen: unabhängiges reguläres Review durch GitHub Copilot.
- Kritische Änderungen: ausschließlich unabhängiges Review durch DeepSeek. Copilot führt für dieselbe Änderung kein paralleles kritisches Review durch.
- Claude bleibt für Implementierung und Behebung bestätigter Befunde zuständig, nicht für das unabhängige Review seiner eigenen Änderungen.
- ChatGPT gleicht Änderungen mit Anforderungen und Entscheidungen ab und koordiniert die QA; dies ersetzt nicht das DeepSeek-Review.

## 11. Dokumentation und Übergaben
- `PROJECT_CONTEXT.md`: Projektkontext und Anforderungen.
- `TASK_BOARD.md`: Aufgaben und Status.
- `DECISIONS.md`: freigegebene Entscheidungen.
- `RESEARCH.md`: Recherche und Quellen.
- `DEVELOPMENT_LOG.md`: Entwicklungsverlauf.
- `CODE_REVIEW.md` und `REVIEWS/`: Review-Ergebnisse.
- `PROMPTS/`: Arbeitsaufträge und Übergaben.

Jede Übergabe nennt Aufgaben-ID, Bearbeiter, Ergebnis, betroffene Dateien, tatsächlich ausgeführte Tests, offene Probleme und nächsten Schritt.

## 12. Entscheidungsregeln
Kleine Entscheidungen innerhalb einer Aufgabe sind erlaubt, solange sie keine bestehenden Vorgaben ändern. Produkt- oder Architekturänderungen benötigen Abstimmung und Freigabe und werden mit Datum und Begründung in `DECISIONS.md` dokumentiert. Keine KI überschreibt fremde Entscheidungen stillschweigend.

## 13. Sicherheit und Datenschutz
Zugangsdaten schützen, nur notwendige Nutzerdaten verarbeiten, externe Dienste gemäß aktuellen Bedingungen nutzen und Sicherheits-/Datenschutzprobleme sofort melden. Echte Nutzerdaten nicht ohne Berechtigung für Tests verwenden.

## 14. Rangfolge bei Konflikten
1. Neueste ausdrücklich freigegebene Entscheidung des Projektverantwortlichen.
2. `DECISIONS.md` für Produkt- und Architekturentscheidungen.
3. `PROJECT_CONTEXT.md` für Anforderungen.
4. Dieses Dokument.
5. Rollenprofile und einzelne Arbeitsaufträge.

**Think Deeper. Play Better.**
