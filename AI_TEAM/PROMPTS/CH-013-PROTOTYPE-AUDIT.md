# Claude-Arbeitsauftrag – CH-013: Technische Prüfung des vorhandenen Analyse-Prototyps

**Projekt:** Chesslytics  
**Aufgaben-ID:** CH-013  
**Verantwortlich:** Claude  
**Unterstützung:** ChatGPT (Koordination und Architektur), DeepSeek (optional für unabhängiges Review)  
**Priorität:** Hoch  
**Status:** Offen  
**Repository-Branch für die Dokumentation:** research/ch-001-002-import-apis

---

## 1. Deine Rolle und dein Auftrag

Du bist der Hauptentwickler von Chesslytics. Deine Aufgabe ist zunächst eine technische Bestandsaufnahme des bereits vorhandenen Analyse-Prototyps.

Im Repository befindet sich:

`codes/gamereview/chesslyt-analyse-gefixt.zip`

Untersuche den tatsächlichen Inhalt dieses ZIP-Archivs und dokumentiere, wie der aktuelle Prototyp aufgebaut ist. Ziel ist herauszufinden, welche Bestandteile wir weiterverwenden können und welche für die geplante Chesslytics-Architektur angepasst oder ersetzt werden müssten.

**Wichtig: In dieser Aufgabe wird noch nichts neu programmiert und nichts am bestehenden Prototyp verändert.** Es geht ausschließlich um Analyse, technische Dokumentation und Empfehlungen.

## 2. Verbindliche Projektgrundlage

Lies vor der Untersuchung mindestens diese Dateien:

- `AI_TEAM/PROJECT_CONTEXT.md`
- `AI_TEAM/RESEARCH.md`
- `AI_TEAM/DECISIONS.md`
- `AI_TEAM/TASK_BOARD.md`

Beachte insbesondere:

- Nutzer importieren Partien ausschließlich durch Auswahl einer Plattform und Eingabe ihres Benutzernamens.
- Kein PGN-Upload durch Nutzer, kein manueller PGN-Import und kein Import lokaler Dateien.
- Internes Parsen von PGN-Daten, die von einer Plattform-API geliefert werden, ist erlaubt.
- Lichess ist die erste Importplattform des MVP.
- Chess.com bleibt blockiert, bis die konkrete Nutzung schriftlich geklärt und freigegeben ist.
- Der Import soll logisch von der Analyse getrennt sein.
- Stockfish ist für die eigentliche Engine-Bewertung und Variantenberechnung zuständig.
- KI-Erklärungen dürfen keine Engine-Bewertungen oder Varianten erfinden.
- Die konkrete Hosting-, Datenbank- und Backend-Technologie ist noch nicht endgültig entschieden.

Wenn Projektdateien und diese Vorgaben einander widersprechen, ändere die Vorgaben nicht eigenständig. Dokumentiere den Konflikt.

## 3. Untersuchungsbereiche

### A. Aufbau und Technologien

Ermittle anhand des tatsächlichen Codes:

- Welche Dateien und Verzeichnisse enthält das Archiv?
- Welche Programmiersprachen, Frameworks und Bibliotheken werden verwendet?
- Wie ist das Frontend aufgebaut?
- Gibt es Backend-Code oder läuft alles im Browser?
- Wie werden Abhängigkeiten eingebunden und verwaltet?
- Gibt es Build-, Start- oder Deployment-Konfigurationen?
- Welche Teile sind Prototyp-Code und welche wirken produktionsnah?

Nenne konkrete Dateipfade und Belege aus dem Code. Vermute keine Technologien allein anhand von Dateinamen.

### B. Partieimport

Untersuche:

- Wie werden Chess.com-Partien abgerufen?
- Wie werden Lichess-Partien abgerufen?
- Werden die APIs direkt aus dem Browser angesprochen oder über einen Server?
- Welche Endpunkte und HTTP-Header werden verwendet?
- Wie werden Benutzernamen verarbeitet?
- Wie werden Antworten, Fehler, leere Ergebnisse und Rate Limits behandelt?
- Werden Partien begrenzt, gestreamt, zwischengespeichert oder mehrfach geladen?
- Wie werden doppelte Partien erkannt?
- Wie werden die API-Daten intern eingelesen?

Prüfe, ob die aktuelle Implementierung mit den dokumentierten Vorgaben in `AI_TEAM/RESEARCH.md` und `AI_TEAM/DECISIONS.md` vereinbar ist.

**Achtung:** Analysiere Chess.com-Code nur als vorhandenen Prototyp. Die Untersuchung ist keine Freigabe, Chess.com produktiv anzubinden oder dessen Daten in Chesslytics zu verarbeiten.

### C. Stockfish und Analyse

Untersuche konkret:

- Welche Stockfish-Version wird eingebunden?
- Wird WebAssembly (WASM) verwendet?
- Läuft Stockfish in einem Web Worker oder auf andere Weise?
- Wie wird die Engine geladen und initialisiert?
- Wie werden Positionen und Züge an die Engine übergeben?
- Welche UCI-Befehle und Analyseparameter werden verwendet?
- Wie werden Tiefe, Zeitlimit, MultiPV und Abbruch behandelt?
- Wie werden Bewertungen und Varianten ausgelesen?
- Wie werden Perspektive und Vorzeichen der Bewertung behandelt?
- Wie wird mit Mattbewertungen, unvollständigen Antworten und Engine-Fehlern umgegangen?
- Ist die Analyse reproduzierbar oder hängt sie von Laufzeit, Gerät und Parametern ab?

Unterscheide klar zwischen tatsächlich implementierten Funktionen und bloßen UI-Elementen oder Platzhaltern.

### D. Zugklassifikationen und Erklärungen

Prüfe:

- Wo und wie werden Züge klassifiziert?
- Welche Klassifikationen sind implementiert?
- Welche Bewertungsgrenzen werden verwendet?
- Sind diese zentral definiert oder an mehreren Stellen verteilt?
- Gibt es Sonderfallbehandlung für Matt, erzwungene Züge, Opfer, verpasste Chancen oder gute Ressourcen?
- Werden Erklärungen tatsächlich aus Engine-Ergebnissen abgeleitet oder sind sie statisch bzw. generisch?

Vergleiche das mit der Anforderung, dass Chesslytics ein eigenes, konsistentes Klassifikationssystem verwenden soll. Übernimm keine fremden Symbole, Namen oder Designs von Chess.com.

### E. Qualität, Sicherheit und Wartbarkeit

Prüfe auf:

- offensichtliche Laufzeit- und Logikfehler,
- fehlerhafte oder fehlende Fehlerbehandlung,
- problematische API-Aufrufmuster,
- unsichere Behandlung von Nutzereingaben,
- offengelegte Schlüssel oder Zugangsdaten,
- unnötige Abhängigkeiten,
- fehlende Tests,
- Performance-Probleme bei langen Partien oder großen Spielhistorien,
- Lizenz- und Herkunftshinweise für eingebundene Bibliotheken und Engine-Dateien.

Führe keinen Code aus, dem du nicht vertraust. Das ZIP-Archiv und seine Inhalte sind zunächst als nicht vertrauenswürdige Eingaben zu behandeln. Für diese Aufgabe reicht eine statische Untersuchung; starte keine unbekannten Skripte oder ausführbaren Dateien.

## 4. Architekturvergleich

Vergleiche den tatsächlichen Prototyp mit der Architektur-Baseline in `AI_TEAM/DECISIONS.md`.

Beantworte insbesondere:

1. Welche Teile können wahrscheinlich weiterverwendet werden?
2. Welche Teile müssen angepasst werden?
3. Welche Teile sollten ersetzt werden?
4. Kann Stockfish sinnvoll im Browser als WASM-Worker bleiben?
5. Welche Aufgaben müssen zwingend oder sinnvollerweise serverseitig stattfinden?
6. Welche Folgen hat das für Wix/Velo oder eine mögliche separate Web-App?
7. Welche technischen Fragen müssen vor der endgültigen Stack-Entscheidung noch beantwortet werden?

Trenne Fakten, Schlussfolgerungen und Empfehlungen sichtbar voneinander.

## 5. Erwartetes Ergebnis

Erstelle eine neue Datei:

`AI_TEAM/PROTOTYPE_AUDIT.md`

Die Datei soll mindestens folgende Struktur haben:

1. Kurzfazit
2. Untersuchte Dateien und Untersuchungsmethode
3. Tatsächlicher Technologie-Stack
4. Frontend- und Projektstruktur
5. Partieimport im Ist-Zustand
6. Stockfish-Integration im Ist-Zustand
7. Analyse- und Klassifikationslogik
8. Qualität, Sicherheit, Tests und Wartbarkeit
9. Vergleich mit `DECISIONS.md`
10. Weiterverwendbare Bestandteile
11. Änderungs- oder Ersatzbedarf
12. Offene Architekturfragen
13. Konkrete Empfehlungen für den nächsten Entwicklungsschritt
14. Übergabe an ChatGPT

Belege technische Aussagen mit Dateipfaden und – wenn sinnvoll – Funktions- oder Klassennamen. Erfinde keine Zeilennummern. Kennzeichne nicht überprüfbare Aussagen ausdrücklich.

## 6. Grenzen dieser Aufgabe

Du darfst:

- das ZIP-Archiv und den vorhandenen Quellcode untersuchen,
- die Dokumentationsdateien lesen,
- technische Probleme und Risiken dokumentieren,
- konkrete Alternativen und Empfehlungen vorschlagen,
- ausschließlich die neue Audit-Datei und den Aufgabenstatus im Task Board aktualisieren.

Du darfst nicht:

- bestehenden Anwendungscode verändern,
- neue Produktfunktionen implementieren,
- die Architekturentscheidungen eigenmächtig ändern,
- Chess.com produktiv integrieren oder dessen Freigabeblocker umgehen,
- PGN-Upload oder lokalen PGN-Import als Funktion hinzufügen,
- Hosting, Datenbank oder Framework endgültig festlegen,
- behaupten, etwas getestet oder ausgeführt zu haben, wenn es nicht tatsächlich geschehen ist.

Wenn du das ZIP nicht öffnen oder den Inhalt nicht zuverlässig untersuchen kannst, sage das klar. Erfinde keine Ergebnisse. Dokumentiere genau, was dich blockiert und welche Dateien oder Zugriffe benötigt werden.

## 7. GitHub und Übergabe

- Arbeite auf einem eigenen Branch, der von `research/ch-001-002-import-apis` ausgeht.
- Ändere nur `AI_TEAM/PROTOTYPE_AUDIT.md` und den Status von CH-013 in `AI_TEAM/TASK_BOARD.md`.
- Erstelle einen Pull Request zurück in den Arbeitsbranch `research/ch-001-002-import-apis`.
- Ändere keine Dateien auf `main`.
- Führe keine Anwendungscode-Commits durch.

Am Ende muss deine Übergabe enthalten:

- Aufgaben-ID: CH-013
- untersuchte Dateien
- tatsächlicher Technologie-Stack
- wichtigste Erkenntnisse
- weiterverwendbare Komponenten
- erkannte Probleme und Risiken
- offene Fragen
- erstellte/geänderte Dateien
- ausgeführte Prüfungen und deren tatsächliche Ergebnisse
- Branch-Name und Pull-Request-Link

**Abschlusskriterium:** CH-013 ist erst erledigt, wenn die Bestandsaufnahme nachvollziehbar dokumentiert ist und ChatGPT bzw. der Projektverantwortliche sie geprüft hat. Ein bloß erstelltes Dokument ohne tatsächliche Untersuchung reicht nicht aus.
