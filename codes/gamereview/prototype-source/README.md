# Prototype-Source – Chesslytics

## Zweck
Dieser Ordner enthält derzeit nur diese README-Datei. Er enthält **nicht** den entpackten Quellcode des Prototyps. Die aktuell im Repository vorhandenen Laufzeitdateien liegen auf `main` unter `features/game-analysis/prototype/`. Sie dürfen nicht ohne weiteren Nachweis als vollständige oder byte-identische Kopie des früheren ZIP-Archivs bezeichnet werden.

## Herkunft
Historische Herkunftsangabe: `codes/gamereview/chesslyt-analyse-gefixt.zip`. Dieses Archiv wurde am 28.12.2026 durch Commit `24f3da77930c6300eefcba753cac5d8bdb65f5f4` aus GitHub entfernt. Das Archiv selbst ist in den aktuell geprüften Repository-Refs nicht vorhanden. Die frühere Anweisung, es zu entpacken, ist daher nicht ausführbar, solange der Projektverantwortliche keine separate Originalkopie bereitstellt.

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
- Diese README darf für Analyse und Review gelesen werden; der Ordner enthält aktuell keinen Prototyp-Quellcode.
- Die Dateien unter `features/game-analysis/prototype/` sind der aktuell verfügbare Repository-Prototyp und dürfen im Rahmen einer reinen Bestandsaufnahme nicht geändert oder gelöscht werden.
- Führe unbekannte Skripte oder ausführbare Dateien nicht ungeprüft aus.
- Übernimm keine API-Schlüssel, Passwörter, Tokens oder sonstigen Geheimnisse in das Repository. Falls solche Daten gefunden werden, dokumentiere nur den Fundort und informiere den Projektverantwortlichen.
- Größere Änderungen benötigen einen eigenen Auftrag und sollen über einen separaten Branch und Pull Request erfolgen.

## Hinweis
Dieser Ordner dokumentiert den vorhandenen Prototyp. Er ist nicht mit der aktuellen Produktionsarchitektur gleichzusetzen. Maßgeblich sind die jeweils freigegebenen Projekt- und Architekturentscheidungen.
