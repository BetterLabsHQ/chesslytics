# Chesslytics – Game-Analysis-Prototyp

Dieser Ordner dokumentiert den gelieferten Partieanalyse-Prototyp aus
`chesslyt-analyse-gefixt.zip`.

## Aktueller Repository-Stand

Alle sechs zum Prototyp gehörenden Dateien sind auf `main` unter
`features/game-analysis/prototype/` vorhanden:

- `index.html` – Oberfläche und Analyseablauf.
- `chess.js` – Schachregeln und PGN-Parser.
- `stockfish-18-lite-single.js` – Stockfish-Worker und Loader.
- `stockfish-18-lite-single.wasm` – WebAssembly-Binärdatei für die Engine.
- `Copying.txt` – GPLv3-Lizenztext für Stockfish.
- `chess-js-LICENSE.txt` – Lizenzhinweis für chess.js.

Die Laufzeitdateien liegen im Unterordner `prototype/`. Die frühere Aussage,
dass vier dieser Dateien noch aus dem ZIP übernommen werden müssten und der
Prototyp deshalb wegen fehlender Dateien unvollständig sei, ist überholt.

**Wichtig:** Das Vorhandensein der Dateien belegt nicht, dass der Prototyp in
einer konkreten Browser- oder Hostingumgebung lauffähig ist. Worker-Start,
WASM-Auslieferung, UCI-Kommunikation, API-Aufrufe und die vollständige
Analyse müssen separat zur Laufzeit getestet werden.

## Quellpaket

Die folgenden SHA-256-Prüfsummen dokumentieren die Originaldateien aus dem
gelieferten ZIP-Archiv. Sie sind Referenzwerte für das Quellpaket und dürfen
nicht ohne erneute Prüfung als Prüfsummen der aktuellen GitHub-Dateien
verstanden werden.

| Datei | Größe (Bytes) | SHA-256 |
|---|---:|---|
| `index.html` | 11.301 | `b72ed0288290a8b744993e05338b33251248c7ad3542f2b96acf383cb380494a` |
| `chess.js` | 107.052 | `76c7c34f0e2e9ab076521a5d6fe786a9cce537bb1b6f29d32a9c9970b5b232d2` |
| `stockfish-18-lite-single.js` | 21.429 | `5243fd9b276cab7dfe3ad1d43ab9ead73568fac76468c614242977a210c4a391` |
| `stockfish-18-lite-single.wasm` | 7.295.411 | `a8fbc05ec6920b56d7485826dcb02c5ffd2826bcbf751cf973046f237a9096f1` |
| `Copying.txt` | 35.821 | `0b383d5a63da644f628d99c33976ea6487ed89aaa59f0b3257992deac1171e6b` |
| `chess-js-LICENSE.txt` | 1.315 | `0b3a3c2b4432a26bb18f9d06f5bba4de015bcc980306b7db28b06025495e2186` |

## Funktionsüberblick des Prototyps

1. Plattform und Benutzernamen auswählen.
2. Bis zu zehn Partien über den ausgewählten Plattformadapter abrufen.
3. Gelieferte PGN-Daten intern mit chess.js laden und Züge sowie Stellungen
   aufbauen.
4. Stockfish als Web Worker starten und Stellungen seriell analysieren.
5. Brett, Zugnavigation, Gewinnwahrscheinlichkeitsanzeige, Genauigkeitswerte
   und Zugmarkierungen anzeigen.

Diese Liste beschreibt den vorhandenen Prototyp, nicht den freigegebenen
Funktionsumfang oder die Produktionsreife von Chesslytics.

## Plattformstrategie und Freigabe

Lichess und Chess.com haben **gleiche Produktpriorität**. Beide Plattformen
sollen über plattformspezifische Adapter an dasselbe plattformneutrale
Spieleschema und dieselbe Analysepipeline angebunden werden. Keine Plattform
hat einen grundsätzlichen Vorrang.

Der Prototyp enthält Importlogik für beide Plattformen. Die Chess.com-Logik
bleibt für Entwicklung und interne Tests erhalten. Eine öffentliche
Produktionsfreigabe des Chess.com-Connectors bleibt von der Prüfung der
geltenden Bedingungen und einer schriftlichen Klärung/Genehmigung abhängig,
falls die geplante Nutzung nicht eindeutig abgedeckt ist. Eine solche
Genehmigung ist derzeit nicht als bestätigt dokumentiert.

Auch für Lichess müssen vor einer Produktionsfreigabe die dokumentierten
API-Anforderungen eingehalten werden, insbesondere User-Agent, serielle
Anfragen, Rate-Limit-Behandlung und Datenverarbeitung.

## Importgrenzen

Der Produktumfang sieht den direkten Import über die Plattformauswahl und
einen Benutzernamen vor. Nutzerseitiger PGN-Upload, manueller PGN-Import und
der Import lokaler Dateien sind nicht vorgesehen. Internes PGN-Parsing von
Daten, die über eine Plattform-API geliefert werden, ist zulässig.

## Nächste technische Prüfpunkte

1. Bestehende Repository-Architektur und die aktuelle Importgrenze prüfen,
   bevor Dateien verschoben oder umgebaut werden.
2. Lichess- und Chess.com-Adapter getrennt auf API-Verhalten, Fehler,
   Rate-Limits und Datenvalidierung prüfen.
3. Stockfish-Worker, UCI-Handshake, Score-Verarbeitung und WASM-Auslieferung
   zur Laufzeit testen.
4. Klassifikationsgrenzen und Genauigkeitsformel fachlich validieren; die
   bestehenden Prototypwerte sind keine endgültig freigegebenen Regeln.
5. Lizenztexte und Herkunft der Engine-Dateien bei jeder Änderung bewahren.
6. Erst nach den erforderlichen Tests und Freigaben in die Chesslytics-
   Hauptanwendung integrieren.

Die technische Übergabe steht in
[AI_TEAM/PARTIEANALYSE_HANDOVER.md](../../AI_TEAM/PARTIEANALYSE_HANDOVER.md).

**Nicht als produktionsbereit behandeln.** Das Vorhandensein der Dateien und
diese Dokumentation sind keine Freigabe zur Veröffentlichung.
