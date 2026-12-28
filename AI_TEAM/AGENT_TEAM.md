# Chesslytics – KI-Agenten-Teamplan

**Status:** Vorschlag zur schrittweisen Einführung  
**Ziel:** Mehrstufige Entwicklung und unabhängige Qualitätskontrolle, ohne doppelte Arbeit oder unkontrollierte Änderungen.

## 1. Grundprinzipien

- Die bestehende Projektgrundlage in `PROJECT_CONTEXT.md`, `DECISIONS.md` und `TEAM_RULES.md` hat Vorrang.
- Die höchste Priorität bleibt eine korrekte, reproduzierbare Partieanalyse.
- Lichess bleibt der erste Importanbieter. Chess.com bleibt bis zur schriftlichen Klärung blockiert.
- Kein Nutzer-Upload und kein manueller Import von PGN-Dateien. Interne Verarbeitung von Plattformdaten bleibt zulässig.
- Pro Aufgabe gibt es genau einen verantwortlichen Agenten.
- Agenten arbeiten möglichst in getrennten Branches. Keine unkoordinierten parallelen Änderungen an denselben Dateien.
- Keine direkten Pushes auf `main`; Änderungen laufen über Pull Requests und menschliche Freigabe.
- Kein Agent darf Tests, Reviews oder erfolgreiche Änderungen behaupten, die nicht tatsächlich durchgeführt wurden.

## 2. Rollen und Zuständigkeiten

| Agent / Tool | Hauptrolle | Typische Aufgaben | Grenzen |
|---|---|---|---|
| ChatGPT | Projektkoordination und technische Planung | Anforderungen präzisieren, Aufgaben schneiden, Architekturfragen koordinieren, Reviews zusammenführen und Dokumentation pflegen | Führt keine Tests als ausgeführt auf, wenn sie nicht tatsächlich gelaufen sind |
| Claude | Lead Developer | Hauptimplementierung, Refactoring, Fehlerbehebung und technische Umsetzung | Muss bestehende Projektentscheidungen beachten und Änderungen über Branch/PR liefern |
| GitHub Copilot | Coding Assistant und Reviewer | Codevorschläge, Debugging, Testgenerierung und unabhängige Prüfung von PRs | Nicht automatisch mit dem Mention-Router gleichzusetzen; native Copilot-Funktionen separat verwenden |
| OpenHands | Autonomer Coding-Agent | Klar abgegrenzte Issues bearbeiten, Tests ausführen, Fehler reproduzieren und Änderungen in einem eigenen Branch vorbereiten | Zunächst nur Pilotbetrieb; Änderungen vor Merge vollständig prüfen |
| OpenCode | Alternative agentische Entwicklungsumgebung | Isolierte Implementierungsaufgaben, Fehleranalyse und Zweitimplementierung | Nicht gleichzeitig mit Claude dieselben Dateien bearbeiten lassen |
| Aider | Git-orientierter Coding-Assistent | Kleine, gezielte Änderungen, Refactoring und testbegleitete Commits | Nur für eng definierte Aufgaben; Commit-Kennzeichnung und Branch-Regeln einhalten |
| DeepSeek | Unabhängiger Reviewer | Zweitmeinung zu Architektur, Analyse-Logik, Datenmodell und kritischen Änderungen | Review ist keine Umsetzung; Befunde müssen konkret und reproduzierbar sein |
| Perplexity | Recherche-Agent | Offizielle API-Dokumentation, Nutzungsbedingungen, technische Vergleiche und Quellenprüfung | Aussagen mit Quellen und Abrufdatum dokumentieren |
| Figma | UI/UX-Arbeitsumgebung | Screens, Prototypen und Designsystem | Designentscheidungen ändern keine technischen Produktvorgaben |
| Vercel | Hosting-/Deployment-Plattform | Vorschau-Deployments und Hosting, sofern freigegeben | Kein KI-Coding-Agent; Hosting- und Nutzungsgrenzen beachten |
| GitHub Actions | CI-/Automatisierungsplattform | Automatisierte Tests, Linting, Build-Prüfungen und Repository-Workflows | Kein KI-Agent; Workflows sind keine Code-Reviews |
| Stockfish | Schachengine | Stellungsbewertung und Variantenberechnung | Kein Coding-Agent und kein Sprachmodell; Engine-Ausgaben bleiben von KI-Erklärungen getrennt |

## 3. Empfohlener Ablauf pro Aufgabe

1. **Aufgabe definieren:** ChatGPT oder der Projektverantwortliche beschreibt Ziel, Umfang, Akzeptanzkriterien und betroffene Komponenten.
2. **Verantwortlichen bestimmen:** Genau ein Agent erhält die Implementierungsverantwortung.
3. **Recherche bei Bedarf:** Perplexity prüft aktuelle offizielle Dokumentation; Ergebnisse und Quellen werden festgehalten.
4. **Implementierung:** Claude übernimmt regulär die Hauptentwicklung. OpenHands, OpenCode oder Aider können nach ausdrücklicher Zuweisung abgegrenzte Aufgaben übernehmen.
5. **Selbstprüfung:** Der implementierende Agent führt passende Tests aus und dokumentiert exakte Befehle und Ergebnisse.
6. **Pull Request:** Änderungen werden in einem separaten Branch bereitgestellt. Der PR nennt geänderte Dateien, Tests, Risiken und offene Punkte.
7. **Unabhängiges Review:** Copilot prüft den Code; DeepSeek kann bei kritischer Analyse-, Import- oder Sicherheitslogik eine zusätzliche Prüfung durchführen.
8. **Korrekturen:** Der verantwortliche Implementierungsagent behebt bestätigte Befunde.
9. **Freigabe:** Der Projektverantwortliche prüft und genehmigt den Merge.
10. **Dokumentation:** Task Board, Development Log und Decisions werden bei Bedarf aktualisiert.

## 4. Regeln gegen Agentenkonflikte

- Nie zwei Agenten gleichzeitig dieselbe Datei bearbeiten lassen.
- Vor Beginn Branch und aktuellen Repository-Stand prüfen.
- Pro Aufgabe eine verantwortliche KI; Reviewer dürfen Änderungen vorschlagen, aber nicht stillschweigend parallel implementieren.
- Jeder Commit erhält die in `TEAM_RULES.md` definierte Agenten-Kennzeichnung.
- Secrets, API-Schlüssel und private Nutzerdaten dürfen nicht in Prompts, Logs oder Repository-Dateien gelangen.
- Agenten dürfen keine kostenpflichtigen API-Aufrufe, Abonnements oder Hosting-Upgrades ohne ausdrückliche Zustimmung des Projektverantwortlichen auslösen.
- Unbekannte Skripte und generierte Änderungen vor Ausführung bzw. Merge prüfen.

## 5. Kosten- und Free-Tier-Regeln

**Ziel ist ein möglichst kostenloser Entwicklungsablauf; kostenlose Software bedeutet jedoch nicht automatisch kostenlose KI-Inferenz.**

- OpenHands, OpenCode und Aider sind Werkzeuge, deren Modellzugriff je nach Konfiguration einen separaten Modellanbieter oder API-Schlüssel benötigen kann.
- GitHub Copilot und GitHub Actions können Nutzungsgrenzen, Kontingente oder planabhängige Einschränkungen haben.
- Hosting, Build-Minuten, Speicher und externe APIs können unabhängig von der Agentensoftware Kosten verursachen.
- Vor der Aktivierung eines Agenten prüfen: benötigter Anbieter, Authentifizierung, Free-Tier-Grenzen, Datenschutz und mögliche Kosten.
- Keine API-Schlüssel in Git committen. Falls ein Dienst später freigegeben wird, Secrets ausschließlich in den dafür vorgesehenen Secret-Einstellungen hinterlegen.
- Keine Kostenfreiheit versprechen, solange die aktuellen Kontingente und die gewählte Modellkonfiguration nicht geprüft wurden.

## 6. Einführung in Phasen

### Phase 1 – Bestehenden Ablauf stabilisieren
- Claude bleibt Lead Developer.
- Copilot unterstützt bei Coding und PR-Reviews.
- ChatGPT koordiniert Anforderungen und Dokumentation.
- Perplexity recherchiert bei Bedarf offizielle Schnittstellen.
- DeepSeek prüft kritische Änderungen unabhängig.

### Phase 2 – OpenHands als Pilot
- Ein einzelnes, klar begrenztes Issue auswählen.
- Eigenen Branch verwenden.
- Änderungen und Tests vollständig reviewen.
- Kosten, Berechtigungen und Zuverlässigkeit dokumentieren.
- Erst nach erfolgreichem Pilot weitere Aufgaben freigeben.

### Phase 3 – OpenCode und Aider gezielt ergänzen
- OpenCode für eine isolierte alternative Implementierung oder Fehleranalyse einsetzen.
- Aider für kleine, präzise Git-Änderungen einsetzen.
- Nicht mehrere Coding-Agenten gleichzeitig an derselben Aufgabe arbeiten lassen.
- Nur den Agenten dauerhaft nutzen, dessen Nutzen und Kosten im Pilot nachvollziehbar sind.

### Phase 4 – Automatisierte Qualitätssicherung
- GitHub Actions für reproduzierbare Tests, Linting und Builds konfigurieren.
- CI-Ergebnisse als Pflichtprüfung für relevante Pull Requests erwägen.
- Stockfish-bezogene Tests mit festen Positionen und erwarteten Engine-Eigenschaften aufbauen.
- Engine-Bewertung, Zugklassifikation und KI-Erklärung separat testen.

## 7. Chesslytics-spezifische Qualitätsprüfungen

Bei Änderungen an Import oder Analyse müssen – soweit für die Aufgabe relevant – folgende Punkte geprüft werden:

- Lichess-Import bleibt der MVP-Priorität entsprechend zuerst umgesetzt.
- Chess.com-Integration wird nicht vor schriftlicher Klärung aktiviert.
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

**Leitlinie:** Claude entwickelt primär, Copilot und DeepSeek prüfen, ChatGPT koordiniert, Perplexity recherchiert. OpenHands, OpenCode und Aider werden schrittweise und nur für klar abgegrenzte Aufgaben eingeführt. GitHub Actions automatisiert Prüfungen; Stockfish analysiert Schachstellungen.