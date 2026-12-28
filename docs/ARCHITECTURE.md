# Chesslytics – Architekturüberblick

## Status
Logische Architektur-Baseline; kein konkretes Framework, keine Datenbank und kein Hostinganbieter festgelegt.

## Komponenten
1. Frontend: Plattformauswahl, Benutzername, Importstatus, Partieliste und Analyseansicht.
2. Serverseitiger Import-Endpunkt.
3. Plattformadapter – Lichess zuerst.
4. Validierung und Normalisierung in ein internes Spielformat.
5. Analysekomponente, entkoppelt von Plattform-API-Antworten.
6. Stockfish für Bewertungen und Varianten.
7. Klassifikation und Erklärung anhand der freigegebenen Spezifikation.
8. Persistenz – noch zu entscheiden.

## Grundsätze
Import begrenzen und fortsetzbar gestalten; Lichess-Anfragen serialisieren und Rate Limits beachten; Daten normalisieren; Duplikate über Plattform plus Partie-ID erkennen; im MVP abgeschlossene Standardpartien unterstützen.

## Datenfluss
Benutzername + Plattform → Frontend → Import-Endpunkt → Adapter → Validierung/Normalisierung → internes Spielformat → Stockfish → Klassifikation/Erklärung → Ergebnisansicht.

## Offen
Frontend/Website-Plattform, Backend/Hosting, Datenbank, Stockfish-Ausführungsort, Importumfang, Nutzerkonten und Datenschutz. Siehe `../AI_TEAM/DECISIONS.md`.
