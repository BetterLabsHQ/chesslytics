# Chesslytics – API- und Importkonzept

## Produktverhalten
Der Nutzer wählt eine Plattform und gibt einen Benutzernamen ein. Chesslytics ruft Partien über die offizielle Schnittstelle ab.

**Nicht vorgesehen:** PGN-Datei-Upload, manueller PGN-Import oder lokale Dateien durch Nutzer. PGN darf intern geparst werden, wenn eine Plattform dieses Format liefert.

## Lichess – gleichwertiger Source-Adapter
- Öffentlichen Partienexport anhand des Benutzernamens über den offiziellen Export-Endpunkt abrufen.
- Aussagekräftigen User-Agent setzen.
- Requests entsprechend der aktuellen Dokumentation serialisieren.
- Streaming/NDJSON oder PGN kontrolliert verarbeiten, Import begrenzen und Checkpoints unterstützen.
- HTTP 429 und dokumentierte Wartezeiten kontrolliert behandeln.
- Antwortdaten validieren und in das kanonische Spielformat normalisieren.

## Chess.com – gleichwertiger Source-Adapter
- Öffentliche Partien anhand des Benutzernamens über die offizielle PubAPI abrufen.
- Archivindex und Monatsarchive kontrolliert und konservativ seriell abrufen.
- ETag/Last-Modified verwenden, sofern verfügbar; Cache-Alter und Datenfrische nachvollziehbar speichern.
- 429, veraltete Antworten, fehlende Monate und Schemaänderungen kontrolliert behandeln.
- Antwortdaten und PGN validieren und in dasselbe kanonische Spielformat normalisieren.
- Technischer API-Zugriff bedeutet nicht automatisch die Erlaubnis zur geplanten kommerziellen Engine-/KI-Analyse. Vor öffentlicher Produktionsfreigabe aktuelle Bedingungen und konkrete Produktverwendung prüfen und bei verbleibender Unklarheit schriftliche Klärung/Autorisierung einholen. Permission ist nicht bestätigt.

## Gleichwertigkeit und Produktionsfreigabe
Beide Adapter haben denselben Produktstatus und sollen gegen denselben Contract getestet werden. Die Reihenfolge der öffentlichen Aktivierung wird unabhängig davon anhand der erfüllten technischen, Zuverlässigkeits-, API-, Datenschutz- und Permission-Gates entschieden.

## Internes Spielformat
Plattform, Partie-ID, Quell-URL (falls verfügbar), Spieler/Farben, Ratings (falls verfügbar), Ergebnis, Zeitkontrolle, Partiezeitpunkt in UTC, Variante, Zugfolge und verfügbare Metadaten.

## Fehler und Sicherheit
Ungültige Nutzernamen, leere Historien, private/nicht verfügbare Partien, unvollständige Antworten, Rate Limits und temporäre Fehler behandeln. Keine Zugangsdaten im Browser oder öffentlichen Repository; nur erforderliche Daten verarbeiten; Plattformbedingungen beachten.

Aktuelle Recherche: `../AI_TEAM/RESEARCH.md`. Vor Implementierung offizielle Dokumentation erneut prüfen.
