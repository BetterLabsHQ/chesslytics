# Chesslytics – KI-Agenten-Teamplan

**Status:** Vorschlag zur schrittweisen Einführung  
**Ziel:** Mehrstufige Entwicklung und unabhängige Qualitätskontrolle, ohne doppelte Arbeit oder unkontrollierte Änderungen.

## 1. Grundprinzipien

- Die bestehende Projektgrundlage in `PROJECT_CONTEXT.md`, `DECISIONS.md` und `TEAM_RULES.md` hat Vorrang.
- Die höchste Priorität bleibt eine korrekte, reproduzierbare Partieanalyse.
- Lichess und Chess.com haben die gleiche Produktpriorität. Beide Plattformadapter werden gegen dasselbe plattformneutrale Spieleschema und dieselbe Analysepipeline entwickelt und getestet.
- Implementierungsreihenfolge und öffentliche Freigabereihenfolge sind getrennte Entscheidungen. Die Produktionsfreigabe jeder Plattform richtet sich nach nachgewiesener technischer Zuverlässigkeit, API-Anforderungen und Berechtigungs-/Permission-Gates; es gibt keine dauerhafte Lichess-first-Präferenz.
- Chess.com darf vor dem Launch intern entwickelt und getestet werden. Vor der öffentlichen Produktionsnutzung ist eine schriftliche Klärung/Genehmigung für die geplante Analyseverwendung erforderlich, sofern die geltenden Bedingungen diese nicht eindeutig abdecken. Eine Genehmigung ist derzeit nicht bestätigt.
- Lichess muss ebenfalls seine dokumentierten Anforderungen an User-Agent, serielle Anfragen, Rate Limits und Datenverarbeitung erfüllen.
- Kein Nutzer-Upload und kein manueller Import von PGN-Dateien. Interne Verarbeitung von Plattformdaten bleibt zulässig.
- Pro Aufgabe gibt es genau einen verantwortlichen Agenten.
- Agenten arbeiten möglichst in getrennten Branches. Keine unkoordinierten parallelen Änderungen an denselben Dateien.
- Keine direkten Pushes auf `main`; Änderungen laufen über Pull Requests und menschliche Freigabe.
- Kein Agent darf Tests, Reviews oder erfolgreiche Änderungen behaupten, die nicht tatsächlich durchgeführt wurden.

## 2. Rollen und Zuständigkeiten

| Agent / Tool | Hauptrolle | Typische Aufgaben | Grenzen |
|---|---|---|---|
| ChatGPT | Projektkoordination und technische Planung | Anforderungen präzisieren, Aufgaben schneiden, Architekturfragen koordinieren, Reviews zusammenführen und Dokumentation pflegen | Führt keine Tests als ausgeführt auf, wenn sie nicht tatsächlich gelaufen sind |
| Claude | Lead Developer / Implementer | Ausschließlich Coding- und Implementierungsaufgaben: Hauptimplementierung, Refactoring, Codeänderungen und Behebung bestätigter Bugs | Keine unabhängige QA-, Review-, reine Recherche- oder sonstige Nicht-Coding-Aufgaben einplanen; bestehende Entscheidungen beachten und Änderungen über Branch/PR liefern |
| GitHub Copilot | Reguläre technische QA und Code Assistant | Tests schreiben/unterstützen, reguläre Tests ausführen und auswerten, Regressionen prüfen, Fehler reproduzieren, Debugging unterstützen sowie normale Code-/PR-Reviews | Bei kritischen Änderungen nicht als zusätzliche kritische Prüfinstanz einsetzen; native Copilot-Funktionen separat vom deaktivierten Mention-Router verwenden |
| DeepSeek | Alleinige unabhängige Prüfinstanz für kritische Änderungen | Kritische Architektur-, Analyse-, Datenmodell-, Sicherheits- und Engine-Änderungen unabhängig prüfen | Bei kritischen Änderungen alleiniger Reviewer; keine parallele kritische Zweitprüfung durch Copilot. Review ist keine Umsetzung; Befunde müssen konkret und reproduzierbar sein |
| Grok | Zusätzlicher KI-Entwicklungs- und Analyseagent | Übernimmt bei Bedarf Coding-Aufgaben, insbesondere wenn Claude sein Wochenlimit erreicht; analysiert Bugs, prüft technische Lösungsansätze, unterstützt bei Architektur- und Produktfragen sowie Recherche und Zweitanalysen | Genau ein verantwortlicher Agent pro Aufgabe; keine parallele Bearbeitung derselben Dateien; keine kritische unabhängige Freigabe anstelle von DeepSeek; reguläre QA-Verantwortung bleibt bei Copilot | 
| Perplexity | Recherche-Agent | Offizielle API-Dokumentation, Nutzungsbedingungen, technische Vergleiche und Quellenprüfung | Aussagen mit Quellen und Abrufdatum dokumentieren |
| Figma | UI/UX-Arbeitsumgebung | Screens, Prototypen und Designsystem | Designentscheidungen ändern keine technischen Produktvorgaben |
| Vercel | Hosting-/Deployment-Plattform | Vorschau-Deployments und Hosting, sofern freigegeben | Kein KI-Coding-Agent; Hosting- und Nutzungsgrenzen beachten |
| GitHub Actions | CI-/Automatisierungsplattform | Automatisierte Tests, Linting, Build-Prüfungen und Repository-Workflows | Kein KI-Agent; Workflows sind keine Code-Reviews |
| Stockfish | Schachengine | Stellungsbewertung und Variantenberechnung | Kein Coding-Agent und kein Sprachmodell; Engine-Ausgaben bleiben von KI-Erklärungen getrennt |

## 3. Empfohlener Ablauf pro Aufgabe

1. **Aufgabe definieren:** ChatGPT oder der Projektverantwortliche beschreibt Ziel, Umfang, Akzeptanzkriterien und betroffene Komponenten.
2. **Verantwortlichen bestimmen:** Genau ein Agent erhält die Implementierungsverantwortung.
3. **Recherche bei Bedarf:** Perplexity prüft aktuelle offizielle Dokumentation; Ergebnisse und Quellen werden festgehalten.
4. **Implementierung:** Claude übernimmt primär Coding-Aufgaben. Grok ist der fest zugewiesene Backup- und Ergänzungsentwickler und kann Coding-Aufgaben übernehmen, wenn Claude sein Wochenlimit erreicht oder wenn der Projektverantwortliche Grok ausdrücklich zuweist. GitHub Copilot unterstützt bei Bedarf beim Programmieren, Debugging und bei Tests.
5. **Implementierung und Selbstprüfung:** Claude implementiert Coding-Aufgaben und dokumentiert die von ihm tatsächlich ausgeführten Tests. Copilot übernimmt zusätzlich unabhängige reguläre Testausführung und Auswertung.
6. **Pull Request:** Änderungen werden in einem separaten Branch bereitgestellt. Der PR nennt geänderte Dateien, Tests, Risiken und offene Punkte.
7. **Unabhängiges Review:** Copilot prüft reguläre Änderungen. Bei kritischen Änderungen prüft ausschließlich DeepSeek; Copilot übernimmt dort kein paralleles kritisches Review.
8. **Korrekturen:** Der verantwortliche Implementierungsagent behebt bestätigte Befunde.
9. **Freigabe:** Der Projektverantwortliche prüft und genehmigt den Merge.
10. **Dokumentation:** Task Board, Development Log und Decisions werden bei Bedarf aktualisiert.

## 4. Regeln gegen Agentenkonflikte

- Nie zwei Agenten gleichzeitig dieselbe Datei bearbeiten lassen.
- Vor Arbeitsbeginn Branch und aktuellen Repository-Stand prüfen.
- Pro Aufgabe eine verantwortliche KI; Reviewer dürfen Änderungen vorschlagen, aber nicht stillschweigend parallel implementieren.
- Jeder Commit erhält die in `TEAM_RULES.md` definierte Agenten-Kennzeichnung.
- Secrets, API-Schlüssel und private Nutzerdaten dürfen nicht in Prompts, Logs oder Repository-Dateien gelangen.
- Agenten dürfen keine kostenpflichtigen API-Aufrufe, Abonnements oder Hosting-Upgrades ohne ausdrückliche Zustimmung des Projektverantwortlichen auslösen.
- Grok ist als vollwertiger AIvenger fest im Team vorgesehen. Die Aufnahme genehmigt keine kostenpflichtige Nutzung; Tarif, wöchentliche Limits, Datenschutz und mögliche Zusatzkosten müssen vor Nutzung geprüft werden.
- Unbekannte Skripte und generierte Änderungen vor Ausführung bzw. Merge prüfen.

## 5. Kosten- und Free-Tier-Regeln

**Ziel ist ein möglichst kostenloser Entwicklungsablauf; kostenlose Software bedeutet jedoch nicht automatisch kostenlose KI-Inferenz.**

- GitHub Copilot und GitHub Actions können Nutzungsgrenzen, Kontingente oder planabhängige Einschränkungen haben.
- Hosting, Build-Minuten, Speicher und externe APIs können unabhängig von der Agentensoftware Kosten verursachen.
- Vor der Aktivierung eines Agenten prüfen: benötigter Anbieter, Authentifizierung, Free-Tier-Grenzen, Datenschutz und mögliche Kosten.
- Keine API-Schlüssel in Git committen. Falls ein Dienst später freigegeben wird, Secrets ausschließlich in den dafür vorgesehenen Secret-Einstellungen hinterlegen.
- Keine Kostenfreiheit versprechen, solange die aktuellen Kontingente und die gewählte Modellkonfiguration nicht geprüft wurden.

## 6. Einführung in Phasen

### Phase 1 – Bestehenden Ablauf stabilisieren
- Claude bleibt primärer Lead Developer.
- Grok ergänzt das Team als fest zugewiesener Backup- und Analyseagent und kann bei Claude-Limit Coding-Aufgaben übernehmen.
- Copilot übernimmt reguläre QA, Testausführung/-auswertung, Regressionen, Fehlerreproduktion und normale PR-Reviews.
- ChatGPT koordiniert Anforderungen, manuelle QA und Dokumentation.
- Perplexity recherchiert bei Bedarf offizielle Schnittstellen.
- DeepSeek ist alleinige unabhängige Prüfinstanz für kritische Änderungen.

### Phase 2 – Automatisierte Qualitätssicherung
- GitHub Actions für reproduzierbare Tests, Linting und Builds konfigurieren.
- CI-Ergebnisse als Pflichtprüfung für relevante Pull Requests erwägen.
- Stockfish-bezogene Tests mit festen Positionen und erwarteten Engine-Eigenschaften aufbauen.
- Engine-Bewertung, Zugklassifikation und KI-Erklärung separat testen.

## 7. Chesslytics-spezifische Qualitätsprüfungen

Bei Änderungen an Import oder Analyse müssen – soweit für die Aufgabe relevant – folgende Punkte geprüft werden:

- Lichess- und Chess.com-Adapter haben dieselbe Produktpriorität und erfüllen denselben gemeinsamen Importvertrag.
- Keine Plattform erhält allein aufgrund einer festen Reihenfolge Vorrang; Produktionsfreigaben erfolgen pro Plattform anhand ihrer technischen, Zuverlässigkeits-, API- und Permission-Gates.
- Chess.com wird nicht für öffentliche Nutzer aktiviert, bevor die erforderliche schriftliche Klärung/Genehmigung für die geplante Nutzung vorliegt.
- Lichess erfüllt vor öffentlicher Freigabe seine dokumentierten User-Agent-, Serialisierungs-, Rate-Limit- und Datenhandhabungsanforderungen.
- Import per Benutzername; kein Nutzer-PGN-Upload.
- Plattform-Adapter, internes Spielformat und Analyse-Engine bleiben getrennt.
- Stockfish ist die Quelle für Engine-Bewertungen und Varianten.
- KI-Erklärungen dürfen keine Engine-Bewertungen oder Varianten erfinden.
- Zugklassifikationen müssen zur freigegebenen Spezifikation passen.
- Fehler, Rate Limits, leere Ergebnisse und nicht unterstützte Varianten werden kontrolliert behandelt.

## 8. Definition of Done

Eine Aufgabe ist erst abgeschlossen, wenn:

- Akzeptanzkriterien erfüllt sind;
- alle geänderten Dateien im richtigen Repository-Pfad liegen;
- passende Tests tatsächlich ausgeführt und dokumentiert wurden;
- Review-Befunde behoben oder ausdrücklich akzeptiert wurden;
- keine Projektentscheidung stillschweigend geändert wurde;
- der Projektverantwortliche den Pull Request freigegeben hat;
- relevante Projektdokumentation aktualisiert wurde.

---

**Leitlinie:** Claude entwickelt primär, Grok ergänzt Entwicklung und technische Analyse und übernimmt bei Bedarf Coding-Aufgaben, Copilot prüft reguläre Änderungen, DeepSeek prüft kritische Änderungen allein, ChatGPT koordiniert und Perplexity recherchiert. GitHub Actions automatisiert Prüfungen; Stockfish analysiert Schachstellungen.
