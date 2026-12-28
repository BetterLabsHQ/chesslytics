# Chesslytics – Partieanalyse (gelieferter Prototyp)

Dieser Ordner dokumentiert den Partieanalyse-Prototyp aus `chesslyt-analyse-gefixt.zip`.

## Aktueller Stand in diesem Branch

Bereits in GitHub abgelegt:
- `prototype/index.html` – ursprüngliche Oberfläche und Analyseablauf.
- `prototype/chess-js-LICENSE.txt` – Lizenzhinweis für chess.js.

Noch aus dem ZIP zu übernehmen:
- `chess.js` – Schachregeln und PGN-Parser.
- `stockfish-18-lite-single.js` – Stockfish Worker/Loader.
- `stockfish-18-lite-single.wasm` – erforderliche WebAssembly-Binärdatei.
- `Copying.txt` – vollständiger GPLv3-Lizenztext für Stockfish.

Die HTML-Datei erwartet diese drei Laufzeitdateien im selben Ordner wie `index.html`. Der Prototyp ist deshalb in diesem Branch derzeit **nicht vollständig lauffähig**. Die WASM-Datei muss als echte Binärdatei hochgeladen werden; eine Text- oder Base64-Datei mit anderer Endung ist kein Ersatz.

## Quellpaket

Die SHA-256-Prüfsummen der Originaldateien aus dem ZIP:

| Datei | Größe (Bytes) | SHA-256 |
|---|---:|---|
| `index.html` | 11.301 | `b72ed0288290a8b744993e05338b33251248c7ad3542f2b96acf383cb380494a` |
| `chess.js` | 107.052 | `76c7c34f0e2e9ab076521a5d6fe786a9cce537bb1b6f29d32a9c9970b5b232d2` |
| `stockfish-18-lite-single.js` | 21.429 | `5243fd9b276cab7dfe3ad1d43ab9ead73568fac76468c61468c614977a210c4a391` |
| `stockfish-18-lite-single.wasm` | 7.295.411 | `a8fbc05ec6920b56d7485826dcb02c5ffd2826bcbf751cf973046f237a9096f1` |
| `Copying.txt` | 35.821 | `0b383d5a63da644f628d99c33976ea6487ed89aaa59f0b3257992deac1171e6b` |
| `chess-js-LICENSE.txt` | 1.315 | `0b3a3c2b4432a26bb18f9d06f5bba4de015bcc980306b7db28b06025495e2186` |

## Funktionsüberblick

1. Plattform und Benutzername auswählen.
2. Bis zu zehn Partien abrufen (Lichess oder – im Prototyp vorhanden, aber nicht freigegeben – Chess.com).
3. PGN intern mit chess.js laden und Züge/Stellungen aufbauen.
4. Stockfish als Web Worker starten und Stellungen seriell bis Tiefe 12 analysieren.
5. Brett, Zugnavigation, Gewinnwahrscheinlichkeitsanzeige, Genauigkeitswerte und Fehler-Markierungen anzeigen.

## Wichtige Freigabe

Der gelieferte Code enthält Chess.com-Importlogik. Diese bleibt bis zur schriftlichen Klärung gemäß `AI_TEAM/TEAM_RULES.md` deaktiviert bzw. darf nicht produktiv eingesetzt werden. Lichess hat bei der MVP-Integration Vorrang.

## Nächste Schritte für die KI-Agenten

1. Bestehende Repository-Architektur prüfen, bevor Dateien verschoben oder umgebaut werden.
2. Fehlende Laufzeitdateien aus dem Original-ZIP unter `features/game-analysis/prototype/` ergänzen.
3. Vollständigen GPLv3-Lizenztext für Stockfish hinzufügen.
4. Lichess-API-Nutzung, Engine-Worker und WASM-MIME-Type prüfen.
5. Klassifikationsgrenzen und Genauigkeitsformel fachlich validieren; nicht als endgültig freigegeben ansehen.
6. Erst nach Tests in die Chesslytics-Hauptanwendung integrieren.

Die vollständige technische Übergabe steht in [AI_TEAM/PARTIEANALYSE_HANDOVER.md](../../../AI_TEAM/PARTIEANALYSE_HANDOVER.md).

**Nicht als produktionsbereit behandeln.** Die technische Übergabe ist noch keine Freigabe zur Veröffentlichung.
