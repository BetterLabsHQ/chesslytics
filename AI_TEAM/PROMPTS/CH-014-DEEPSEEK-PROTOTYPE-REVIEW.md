# DeepSeek-Arbeitsauftrag – CH-014: Unabhängiges technisches Audit des Chesslytics-Prototyps

**Projekt:** Chesslytics  
**Aufgaben-ID:** CH-014  
**Verantwortlich:** DeepSeek  
**Unterstützung:** ChatGPT (Koordination und fachliche Klärung), Claude (Hauptentwicklung; derzeit durch Nutzungslimit unterbrochen)  
**Priorität:** Hoch  
**Zeitbudget:** Zielgröße 45–60 Minuten konzentrierte Arbeitszeit  
**Status:** Offen  
**Ausgangsbranch:** `research/ch-001-002-import-apis`

---

## 1. Deine Rolle

Du bist der unabhängige technische Code-Reviewer im Chesslytics-KI-Team. Claude ist der Hauptentwickler. Da Claude seine laufende Untersuchung des Prototyps wegen eines Nutzungslimits nicht abschließen kann, übernimmst du eine eigenständige, gründliche Bestandsaufnahme und Qualitätsprüfung.

Dein Auftrag ist nicht, möglichst schnell eine Lösung zu programmieren. Dein Auftrag ist, den tatsächlichen Ist-Zustand zuverlässig zu verstehen, Risiken aufzudecken und Claude anschließend eine belastbare technische Übergabe zu ermöglichen.

Arbeite gründlich und nachvollziehbar. Nutze das Zeitbudget für echte Untersuchung, nicht für künstliche Textlänge. Falls du früher fertig bist, vertiefe die wichtigsten offenen Punkte und überprüfe deine Befunde.

## 2. Verbindliche Projektregeln

Lies zuerst vollständig, soweit zugänglich:

- `AI_TEAM/PROJECT_CONTEXT.md`
- `AI_TEAM/RESEARCH.md`
- `AI_TEAM/DECISIONS.md`
- `AI_TEAM/TASK_BOARD.md`
- `AI_TEAM/PROMPTS/CH-013-PROTOTYPE-AUDIT.md`

Der zu untersuchende Prototyp liegt laut Projektunterlagen unter:

`codes/gamereview/chesslyt-analyse-gefixt.zip`

Verbindliche Produktregeln:

1. Nutzer importieren Partien ausschließlich über die Eingabe ihres Chess.com- oder Lichess-Benutzernamens.
2. Kein PGN-Dateiupload, kein manueller PGN-Import und kein Import lokaler Partiedateien.
3. PGN darf intern verarbeitet werden, wenn es von einer Plattform-API geliefert wird.
4. Lichess ist die zuerst vorgesehene Importplattform.
5. Chess.com bleibt für eine produktive Integration blockiert, bis die konkrete Nutzung schriftlich geklärt und freigegeben ist.
6. Import, internes Datenmodell, Engine-Analyse, Klassifikation und KI-Erklärung sollen logisch getrennte Verantwortlichkeiten haben.
7. Stockfish liefert Engine-Bewertungen und Varianten. KI-Erklärungen dürfen keine Engine-Ergebnisse erfinden.
8. Hosting, Backend-Framework und Datenbank sind noch nicht endgültig festgelegt.

Wenn du Widersprüche findest, dokumentiere sie. Ändere keine Produktregel oder Architekturentscheidung eigenmächtig.

## 3. Untersuchungsmethode und Sicherheitsgrenzen

- Untersuche das ZIP und seinen Quellcode statisch.
- Behandle Archiv und enthaltene Dateien als nicht vertrauenswürdig.
- Starte keine unbekannten Skripte, Installer oder ausführbaren Dateien.
- Führe keine Anwendung aus und behaupte nicht, Laufzeittests durchgeführt zu haben.
- Lies Quellcode, Konfigurationen, Bibliotheksdateien und Lizenzhinweise.
- Unterscheide strikt zwischen nachgewiesenen Fakten, begründeten Schlussfolgerungen und offenen Vermutungen.
- Belege jeden wichtigen Befund mit Dateipfad und – wenn möglich – Funktions-, Variablen- oder Klassennamen.
- Erfinde keine Zeilennummern, Testergebnisse, API-Fähigkeiten oder Dateien.

Wenn du keinen Zugriff auf das Archiv hast, untersuche nicht ersatzweise erfundene Inhalte. Dokumentiere den fehlenden Zugriff präzise und liefere trotzdem eine Liste der benötigten Artefakte und Prüfungen.

## 4. Prüfbereich A – Archiv und Projektstruktur

Erstelle eine vollständige Bestandsaufnahme:

- Welche Dateien und Ordner enthält das ZIP?
- Welche Dateien sind Anwendungscode, Bibliotheken, Engine-Artefakte, Assets oder Dokumentation?
- Welche Programmiersprachen und Technologien sind tatsächlich erkennbar?
- Gibt es Abhängigkeits-, Build-, Start- oder Deployment-Konfigurationen?
- Gibt es doppelte, veraltete oder offensichtlich ungenutzte Dateien?
- Wie groß sind die relevanten Dateien, insbesondere WASM- und Engine-Dateien?
- Welche externen Ressourcen oder CDN-Abhängigkeiten werden benötigt?

Erstelle eine kompakte Verzeichnisübersicht und ordne die wichtigsten Dateien ihrer Funktion zu.

## 5. Prüfbereich B – Import und Partiedaten

Untersuche den bestehenden Importcode:

- Werden Chess.com und/oder Lichess angesprochen?
- Welche konkreten Endpunkte werden verwendet?
- Erfolgen HTTP-Aufrufe aus dem Browser oder über einen Server?
- Wie werden Benutzernamen validiert und in URLs eingesetzt?
- Wie werden Antworten geparst?
- Wie werden ungültige Nutzernamen, nicht vorhandene Partien, leere Antworten, Netzwerkfehler und HTTP-Fehler behandelt?
- Gibt es Pagination, Streaming, Limits, Caching, Wiederholungsversuche oder Rate-Limit-Behandlung?
- Wie werden Duplikate erkannt?
- Welche Metadaten einer Partie bleiben erhalten?
- Wie werden Farben, Zeitstempel, Varianten, Spielstatus und Spielerkennungen behandelt?

Bewerte, ob der vorhandene Code als Grundlage für den verbindlichen Username-Import dienen kann. Beurteile Chess.com-Code nur als Prototypbestandteil, nicht als Freigabe zur produktiven Nutzung.

## 6. Prüfbereich C – Schach-Datenmodell und Parsing

Untersuche, wie Partien intern repräsentiert werden:

- Wird ein Standardformat oder eine eigene Struktur verwendet?
- Welche Bibliothek übernimmt Schachregeln und Zugvalidierung?
- Wie werden FEN, SAN, UCI und PGN verarbeitet?
- Werden illegale oder unvollständige Partien erkannt?
- Werden Zugnummern, Halbzüge, Rochade, En passant, Umwandlung und Matt korrekt berücksichtigt?
- Wie werden Spielerfarbe und Bewertungsperspektive vereinheitlicht?
- Welche Informationen gehen beim Parsen verloren?
- Ist die Datenstruktur für mehrere Importquellen geeignet?

Schlage ein plattformunabhängiges internes Datenmodell vor. Trenne Pflichtfelder, optionale Metadaten und quellenspezifische Informationen. Füge kein Nutzer-PGN-Upload-Feld oder einen lokalen Importpfad als Produktfunktion hinzu.

## 7. Prüfbereich D – Stockfish und UCI

Untersuche die Engine-Integration so konkret wie möglich:

- Welche Stockfish-Version und welche Build-Variante werden verwendet?
- Welche JS- und WASM-Dateien sind vorhanden?
- Stimmen referenzierte Dateinamen mit den tatsächlich vorhandenen Dateien überein?
- Wie wird die Engine geladen?
- Wird ein Web Worker eingesetzt?
- Wie wird UCI initialisiert?
- Welche UCI-Befehle werden verwendet?
- Wie werden Positionen und Züge übergeben?
- Wie werden `depth`, `movetime`, `MultiPV` und Abbruch behandelt?
- Wie werden `info`- und `bestmove`-Zeilen ausgewertet?
- Wie werden Centipawn-Bewertungen, Mattbewertungen und Perspektivwechsel behandelt?
- Werden Engine-Prozesse oder Worker sauber beendet und wiederverwendet?
- Gibt es Race Conditions, doppelte Listener oder Probleme bei parallelen Analysen?
- Wie verändert sich die erwartbare Leistung auf schwächeren Mobilgeräten?

Untersuche ausdrücklich bekannte Hinweise auf mögliche Dateinamen-Probleme: In einer früheren Vorprüfung wurde erwähnt, dass der Code möglicherweise `stockfish.wasm` erwartet, während das Archiv `stockfish-18-lite-single.wasm` enthält. Verifiziere diesen Befund direkt im aktuellen Archiv und markiere ihn nur dann als bestätigt, wenn du die Referenzen und tatsächlichen Dateinamen geprüft hast.

## 8. Prüfbereich E – Analysequalität und Zugklassifikationen

Prüfe die tatsächliche Analysepipeline:

- Wird jede Stellung vor und nach einem Zug bewertet?
- Wie wird der Bewertungsverlust berechnet?
- Ist die Bewertung aus Sicht des Spielers am Zug korrekt normalisiert?
- Werden Weiß- und Schwarzperspektive korrekt behandelt?
- Wie werden Mattbewertungen in numerische Vergleiche übersetzt?
- Werden Forced Moves, einzige Züge, taktische Ressourcen und erzwungene Sequenzen berücksichtigt?
- Werden Eröffnung, Mittelspiel und Endspiel unterschieden?
- Werden unvollständige oder abgebrochene Analysen erkannt?
- Sind Klassifikationsgrenzen zentral definiert?
- Sind Klassifikationen konsistent oder an mehreren Stellen unterschiedlich implementiert?
- Welche Klassifikationen sind tatsächlich implementiert und welche nur geplant oder grafisch angedeutet?

Achte besonders auf den Unterschied zwischen:
- objektivem Bewertungsverlust,
- menschlich schwieriger Entscheidung,
- verpasster taktischer Möglichkeit,
- guter Verteidigungsressource,
- einzigem oder praktisch erzwungenem Zug.

Eine einfache Centipawn-Schwelle allein beweist nicht, dass eine semantische Klassifikation wie „verpasste Chance“ oder „Ressource“ korrekt ist. Dokumentiere diese Grenze ausdrücklich.

## 9. Prüfbereich F – Frontend und Nutzerablauf

Untersuche den sichtbaren Ablauf:

- Wie gelangt ein Nutzer zur Partieanalyse?
- Welche Eingaben und Auswahlmöglichkeiten gibt es?
- Wie werden Ladezustände und Fortschritt angezeigt?
- Was passiert bei Fehlern?
- Wie werden Brett, Zughistorie, Engine-Linien und Klassifikationen dargestellt?
- Sind UI-Elemente tatsächlich mit Logik verbunden oder nur Platzhalter?
- Ist die Bedienung auf Desktop und mobilen Geräten plausibel?
- Gibt es Accessibility- oder Bedienbarkeitsprobleme, die bereits aus dem Code erkennbar sind?

Nimm keine Designänderungen vor. Bewerte nur die technische Funktionalität und den Ist-Zustand.

## 10. Prüfbereich G – Qualität, Sicherheit, Lizenz und Wartbarkeit

Prüfe unter anderem:

- Fehlerhafte Annahmen und mögliche Laufzeitfehler im Code,
- unsichere Behandlung von Nutzereingaben,
- mögliche XSS- oder Injection-Risiken,
- hart codierte Schlüssel oder Zugangsdaten,
- unnötige Berechtigungen oder Datenübertragungen,
- fehlende Fehler- und Abbruchbehandlung,
- Speicherlecks und nicht freigegebene Worker,
- große oder unnötige Abhängigkeiten,
- fehlende Tests und Testbarkeit,
- Lizenzdateien und Herkunft eingebundener Bibliotheken,
- Stockfish-Lizenz- und Distributionshinweise,
- mögliche Verstöße gegen die dokumentierten Plattformbedingungen.

Gib bei jedem Befund eine Schwere an: **Kritisch**, **Hoch**, **Mittel**, **Niedrig** oder **Hinweis**. Begründe die Einstufung.

## 11. Prüfbereich H – Abgleich mit der geplanten Architektur

Vergleiche den tatsächlichen Code mit `AI_TEAM/DECISIONS.md` und der Recherche.

Beantworte:

1. Was ist bereits sinnvoll umgesetzt?
2. Was kann unverändert weiterverwendet werden?
3. Was kann nach überschaubarer Anpassung weiterverwendet werden?
4. Was sollte ersetzt werden?
5. Welche Funktionen gehören in den Browser?
6. Welche Funktionen sollten serverseitig stattfinden?
7. Welche Aufgaben können sinnvoll in Worker ausgelagert werden?
8. Welche Architekturfragen sind noch offen?
9. Welche technischen Entscheidungen können bereits sicher getroffen werden?
10. Welche Entscheidungen benötigen erst einen kleinen technischen Proof of Concept?

Bewerte mindestens diese Varianten, ohne eine endgültige Stack-Entscheidung zu erzwingen:
- browserbasierte Stockfish-WASM-Analyse mit serverseitigem Import,
- vollständig serverseitige Analyse,
- hybride Architektur.

Berücksichtige dabei Kosten, Skalierbarkeit, Wartezeiten, mobile Geräte, Datenschutz, Wix/Velo-Kompatibilität und Wartbarkeit. Wenn Daten fehlen, kennzeichne die Bewertung als vorläufig.

## 12. Erwartetes Ergebnis

Erstelle einen unabhängigen Prüfbericht:

`AI_TEAM/DEEPSEEK_REVIEW_CH-014.md`

Verwende mindestens diese Gliederung:

1. **Executive Summary** – wichtigste Ergebnisse in höchstens 10 Punkten
2. **Zugriff und Untersuchungsmethode** – was tatsächlich untersucht wurde
3. **Archivübersicht** – Dateien und Struktur
4. **Technologie-Stack** – belegte Technologien
5. **Importprüfung**
6. **Datenmodell und Parsing**
7. **Stockfish-/UCI-Prüfung**
8. **Analyse- und Klassifikationslogik**
9. **Frontend- und Nutzerablauf**
10. **Qualität, Sicherheit und Lizenz**
11. **Abgleich mit DECISIONS.md**
12. **Weiterverwendbare Bestandteile**
13. **Befundliste nach Schweregrad**
14. **Offene Fragen**
15. **Priorisierte Empfehlungen für Claude**
16. **Übergabe an ChatGPT**

Nutze Tabellen, wo sie den Vergleich erleichtern. Verlinke relative Repository-Dateipfade, sofern dein GitHub-System das unterstützt. Vermeide lange allgemeine Lehrbuchtexte; jeder Abschnitt muss sich auf den tatsächlich untersuchten Prototyp beziehen.

## 13. Priorisierte Übergabe an Claude

Formuliere am Ende eine konkrete Aufgabenliste:

- **P0 – Muss vor weiterer Entwicklung geklärt werden:** Blocker, die Analyse oder Import unzuverlässig bzw. unmöglich machen.
- **P1 – Als Nächstes beheben:** wichtige Fehler oder strukturelle Probleme.
- **P2 – Vor einem MVP:** Wartbarkeit, Tests, Performance und robuste Fehlerbehandlung.
- **P3 – Später:** Optimierungen ohne unmittelbaren MVP-Blocker.

Jeder Punkt muss enthalten:
- betroffene Datei/Funktion,
- beobachtetes Problem,
- technische Auswirkung,
- empfohlene Änderung,
- Abhängigkeiten oder Risiken.

## 14. Grenzen und GitHub-Regeln

Du darfst:
- Repository und ZIP statisch untersuchen,
- den Bericht `AI_TEAM/DEEPSEEK_REVIEW_CH-014.md` erstellen,
- deine Befunde und Empfehlungen dokumentieren,
- bei Bedarf einen kleinen, nicht destruktiven Nachweis durch Code-Referenzen liefern.

Du darfst nicht:
- Anwendungscode verändern,
- Stockfish-Dateien umbenennen oder ersetzen,
- neue Funktionen implementieren,
- `DECISIONS.md` eigenmächtig ändern,
- Chess.com-Freigabeblocker umgehen,
- PGN-Upload oder lokalen PGN-Import einführen,
- Dateien auf dem Main-Branch verändern,
- CH-013 als erledigt markieren,
- nicht durchgeführte Tests als erfolgreich darstellen.

Arbeite – sofern dein GitHub-Zugriff dies unterstützt – auf einem eigenen Branch ausgehend von `research/ch-001-002-import-apis` und erstelle einen Pull Request zurück in diesen Branch. Falls du keinen Schreibzugriff hast, liefere den vollständigen Bericht als Markdown-Ausgabe, damit er anschließend in GitHub übernommen werden kann.

## 15. Abschluss und Übergabeformat

Deine finale Nachricht muss enthalten:

- Aufgaben-ID: CH-014
- Bearbeitungszeit ungefähr
- tatsächlich untersuchte Dateien
- wichtigste bestätigte Erkenntnisse
- kritischste Risiken
- weiterverwendbare Komponenten
- empfohlene nächsten Schritte für Claude
- nicht untersuchte oder nicht verifizierbare Punkte
- erstellte/geänderte Dateien
- Branch und Pull-Request-Link, falls vorhanden

**Abschlusskriterium:** Die Aufgabe ist erst abgeschlossen, wenn ein nachvollziehbarer, dateibezogener Prüfbericht vorliegt. Eine bloße Zusammenfassung des Projekts oder eine allgemeine Empfehlung reicht nicht aus.

Beginne jetzt mit der Repository- und Archivprüfung. Stelle keine Rückfragen, solange du anhand der verfügbaren Dateien selbst weiterarbeiten kannst.