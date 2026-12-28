# Prototype-Source – Chesslytics

## Zweck
Dieser Ordner enthält den entpackten Quellcode des bestehenden Chesslytics-Prototyps. Er dient als Grundlage für die technische Bestandsaufnahme und unabhängige Code-Reviews.

## Herkunft
Die Dateien stammen aus dem bestehenden Archiv:

`codes/gamereview/chesslyt-analyse-gefixt.zip`

Die Ordner- und Dateistruktur des Archivs soll beim Entpacken möglichst unverändert übernommen werden.

## Verwendung
- Lies die Dateien zur Analyse des bestehenden Prototyps.
- Vergleiche den vorhandenen Stand mit den Projektvorgaben in `AI_TEAM/PROJECT_CONTEXT.md`, den Architekturentscheidungen in `AI_TEAM/DECISIONS.md` und den Rechercheergebnissen in `AI_TEAM/RESEARCH.md`.
- Dokumentiere Erkenntnisse und Probleme in deinem jeweiligen Review-Bericht.
- Behandle diesen Quellcode zunächst als Bestandsmaterial, nicht als freigegebenen Produktionscode.

## Verbindliche Projektregeln
- Spiele werden ausschließlich direkt über einen Chess.com- oder Lichess-Benutzernamen importiert.
- Es gibt keinen Upload und keinen manuellen Import von PGN-Dateien durch Nutzer.
- PGN-Daten, die von Chess.com oder Lichess über deren Schnittstellen zurückgegeben werden, dürfen intern verarbeitet werden.
- Bestehende Funktionen gelten nicht automatisch als geprüft, sicher oder produktionsreif.

## Änderungsregeln
- Dateien in diesem Ordner dürfen für Analyse und Review gelesen werden.
- Ändere oder lösche den Prototyp-Code nicht im Rahmen einer reinen Bestandsaufnahme.
- Führe unbekannte Skripte oder ausführbare Dateien nicht ungeprüft aus.
- Übernimm keine API-Schlüssel, Passwörter, Tokens oder sonstigen Geheimnisse in das Repository. Falls solche Daten gefunden werden, dokumentiere nur den Fundort und informiere den Projektverantwortlichen.
- Größere Änderungen benötigen einen eigenen Auftrag und sollen über einen separaten Branch und Pull Request erfolgen.

## Hinweis
Dieser Ordner dokumentiert den vorhandenen Prototyp. Er ist nicht mit der aktuellen Produktionsarchitektur gleichzusetzen. Maßgeblich sind die jeweils freigegebenen Projekt- und Architekturentscheidungen.
