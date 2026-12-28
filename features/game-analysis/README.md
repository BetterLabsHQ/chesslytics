# Chesslytics – Partieanalyse (gelieferter Prototyp)

Dieser Ordner dokumentiert den Partieanalyse-Prototyp aus `chesslyt-analyse-gefixt.zip`.

## Dateien aus dem Quellpaket

Die ursprüngliche ZIP-Datei enthielt:

- `index.html` – Oberfläche und Analyseablauf.
- `chess.js` – Schachregeln und PGN-Parser.
- `stockfish-18-lite-single.js` – Stockfish Worker/Loader.
- `stockfish-18-lite-single.wasm` – erforderliche WebAssembly-Binärdatei.
- `Copying.txt` – GPLv3-Lizenztext.
- `chess-js-LICENSE.txt` – chess.js-Lizenztext.

## Integrationsstatus

Dies ist zunächst eine technische Übergabe und Bestandsaufnahme, keine fertige Integration in die Chesslytics-Hauptanwendung. Die Laufzeitdateien müssen vollständig vorhanden sein, bevor der Prototyp lauffähig ist. Insbesondere fehlt noch die echte `.wasm`-Binärdatei in diesem GitHub-Branch; sie darf nicht durch eine Textdatei ersetzt werden.

Die detaillierte Funktionsbeschreibung, Abhängigkeiten, Einschränkungen, Produktfreigaben und Prüfaufgaben stehen in [AI_TEAM/PARTIEANALYSE_HANDOVER.md](../../../AI_TEAM/PARTIEANALYSE_HANDOVER.md).

## Wichtige Freigabe

Der gelieferte Code enthält Chess.com-Importlogik. Diese bleibt bis zur schriftlichen Klärung gemäß `AI_TEAM/TEAM_RULES.md` deaktiviert bzw. darf nicht produktiv eingesetzt werden. Lichess hat bei der MVP-Integration Vorrang.

**Nicht als produktionsbereit behandeln.** Vor einer Integration sind Architektur, API-Konformität, Engine-Pfade, Klassifikationen, Lizenzen und Tests zu prüfen.
