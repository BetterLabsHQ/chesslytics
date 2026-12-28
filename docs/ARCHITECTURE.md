# Chesslytics – Architekturüberblick

## Status
Logische Architektur-Baseline; kein konkretes Framework, keine Datenbank und kein Hostinganbieter festgelegt.

## Komponenten
1. Frontend: Plattformauswahl, Benutzername, Importstatus, Partieliste und Analyseansicht.
2. Serverseitiger Import-Endpunkt.
3. Zwei gleichwertige Plattformadapter – Lichess und Chess.com – mit plattformspezifischem Fetching, Rate-Limit- und Cache-Verhalten.
4. Validierung und Normalisierung in ein internes Spielformat.
5. Analysekomponente, entkoppelt von Plattform-API-Antworten.
6. Stockfish für Bewertungen und Varianten.
7. Klassifikation und Erklärung anhand der freigegebenen Spezifikation.
8. Persistenz – noch zu entscheiden.

## Grundsätze
Beide Adapter mit demselben Vertrag entwickeln und testen; Imports begrenzen und fortsetzbar gestalten; plattformspezifische Serialisierung, Rate Limits und Caching beachten; Daten in ein kanonisches Modell normalisieren; Duplikate über Plattform plus Partie-ID erkennen; im MVP abgeschlossene Standardpartien unterstützen. Die Produktionsfreigabe erfolgt pro Plattform nach eigenen Permission- und Zuverlässigkeits-Gates.

## Datenfluss
Benutzername + Plattform → Frontend → Import-Endpunkt → Adapter → Validierung/Normalisierung → internes Spielformat → Stockfish → Klassifikation/Erklärung → Ergebnisansicht.

## Produktions-Gates und offene Punkte
Lichess und Chess.com sind gleichwertige Integrationsziele. Für jede Plattform müssen API-Konformität, Fehlerbehandlung, Zuverlässigkeit, Datenschutz und End-to-End-Tests nachgewiesen werden. Für Chess.com ist die schriftliche Klärung der geplanten kommerziellen Analyseverwendung vor öffentlicher Aktivierung erforderlich, sofern die aktuellen Bedingungen mehrdeutig bleiben. Frontend/Website-Plattform, Backend/Hosting, Datenbank, Stockfish-Ausführungsort, Importumfang, Nutzerkonten und Datenschutz bleiben ansonsten offen. Siehe `../AI_TEAM/DECISIONS.md`.
