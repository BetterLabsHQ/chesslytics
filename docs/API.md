# Chesslytics – API- und Importkonzept

## Produktverhalten
Der Nutzer wählt eine Plattform und gibt einen Benutzernamen ein. Chesslytics ruft Partien über die offizielle Schnittstelle ab.

**Nicht vorgesehen:** PGN-Datei-Upload, manueller PGN-Import oder lokale Dateien durch Nutzer. PGN darf intern geparst werden, wenn eine Plattform dieses Format liefert.

## Lichess – zuerst
- Öffentlichen Partienexport anhand des Benutzernamens prüfen und nutzen.
- Aussagekräftigen User-Agent setzen.
- Anfragen seriell ausführen.
- HTTP 429 und dokumentierte Wartezeiten kontrolliert behandeln.
- Import begrenzen und Fortsetzung ermöglichen.
- Antwortdaten validieren und normalisieren.

## Chess.com – gesonderte Freigabe
Technischer API-Zugriff bedeutet nicht automatisch die Erlaubnis zur geplanten Engine-/KI-Analyse. Aktuelle Bedingungen und konkrete Produktverwendung müssen vor einer produktiven Integration schriftlich geklärt werden.

## Internes Spielformat
Plattform, Partie-ID, Quell-URL (falls verfügbar), Spieler/Farben, Ratings (falls verfügbar), Ergebnis, Zeitkontrolle, Partiezeitpunkt in UTC, Variante, Zugfolge und verfügbare Metadaten.

## Fehler und Sicherheit
Ungültige Nutzernamen, leere Historien, private/nicht verfügbare Partien, unvollständige Antworten, Rate Limits und temporäre Fehler behandeln. Keine Zugangsdaten im Browser oder öffentlichen Repository; nur erforderliche Daten verarbeiten; Plattformbedingungen beachten.

Aktuelle Recherche: `../AI_TEAM/RESEARCH.md`. Vor Implementierung offizielle Dokumentation erneut prüfen.
