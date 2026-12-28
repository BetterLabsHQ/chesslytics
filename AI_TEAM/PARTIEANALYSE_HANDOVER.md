# Partieanalyse – technische Übergabe für alle KI-Agenten

**Quelle:** `chesslyt-analyse-gefixt.zip` (vom Projektverantwortlichen bereitgestellt)  
**Import-Branch:** `feature/game-analysis-import`  
**Status:** Quellpaket geprüft; noch nicht vollständig in GitHub integriert oder produktionsreif.  
**Wichtig:** Diese Übergabe beschreibt den vorhandenen Prototyp. Sie ist keine Freigabe für einen Produktiv-Release.

## 1. Inhalt des ZIP-Archivs

| Ursprüngliche Datei | Zweck | Format | Status |
|---|---|---|---|
| `index.html` | Oberfläche und kompletter Analyseablauf des Prototyps | HTML/CSS/JavaScript | Quelltext geprüft |
| `chess.js` | Schachregeln, PGN-Parsing und Zughistorie | JavaScript-Modul | Drittanbieter-Bibliothek |
| `stockfish-18-lite-single.js` | Stockfish-Web-Worker / Engine-Loader | JavaScript | Drittanbieter-Engine |
| `stockfish-18-lite-single.wasm` | WebAssembly-Binärdatei, die von Stockfish benötigt wird | Binärdatei | 7.295.411 Bytes; muss separat als Binärdatei hochgeladen werden |
| `Copying.txt` | GPLv3-Lizenztext für Stockfish | Text | Mit ausliefern |
| `chess-js-LICENSE.txt` | Lizenztext von chess.js | Text | Mit ausliefern |

Die drei Laufzeit-Abhängigkeiten (`chess.js`, Stockfish-JavaScript und Stockfish-WASM) sind erforderlich. Die HTML-Datei allein ist nicht lauffähig.

## 2. Was der vorhandene Prototyp macht

1. Der Nutzer wählt eine Schachplattform und gibt einen Benutzernamen ein.
2. Für Lichess werden bis zu zehn Standard-Schachpartien über den Lichess-Game-Export-Endpunkt abgerufen.
3. Der vorhandene Chess.com-Code ruft die letzten Monatsarchive ab und sammelt bis zu zehn Standardpartien.
4. Der Nutzer wählt eine Partie aus.
5. chess.js lädt das PGN intern und erstellt die Zug-/Stellungsfolge.
6. Stockfish wird als Web Worker gestartet und analysiert nacheinander die Stellungen bis Suchtiefe 12.
7. Die Oberfläche zeigt das Brett, die Zugliste, eine Gewinnwahrscheinlichkeitsanzeige, Genauigkeitswerte und die Markierungen `?!`, `?` und `??`.
8. Der Nutzer kann durch Züge navigieren und zum nächsten markierten Fehler springen.

## 3. Wichtige technische Details

- Die HTML-Datei importiert chess.js relativ: `import {Chess} from './chess.js';`.
- Stockfish wird als Worker relativ zur HTML-Datei gestartet: `new Worker('stockfish-18-lite-single.js')`.
- Die Engine-Datei erwartet die passende WASM-Datei unter `stockfish-18-lite-single.wasm`.
- Der Prototyp prüft die WASM-Datei per HTTP-HEAD-Request und erwartet den MIME-Type `application/wasm`.
- Der Prototyp muss über einen Webserver (HTTP/HTTPS) laufen. Direktes Öffnen mit `file://` wird ausdrücklich nicht unterstützt.
- Die Engine analysiert seriell jede Stellung mit `go depth 12`; das kann bei langen Partien langsam sein.
- Die aktuelle Oberfläche ist mobilorientiert und auf maximal 460 px Inhaltsbreite begrenzt.

## 4. Produkt- und Freigabegrenzen

- **Lichess und Chess.com sind gleichwertige Integrationsziele.** Beide Source-Adapter sollen mit demselben Funktionsumfang und Qualitätsstandard entwickelt und gegen einen gemeinsamen Importvertrag getestet werden. Die öffentliche Freigabe erfolgt pro Plattform anhand ihrer eigenen technischen, Zuverlässigkeits- und Permission-Gates.
- **Chess.com ist im gelieferten Prototyp bereits als Import-Code enthalten.** Interne Entwicklung und Tests sind vor dem öffentlichen Launch zulässig; die geplante öffentliche kommerzielle Engine-/KI-Analyse darf jedoch erst nach Prüfung der aktuellen Bedingungen und schriftlicher Klärung/Autorisierung bei fortbestehender Unklarheit produktiv aktiviert werden. Eine Erlaubnis ist nicht bestätigt.
- Nutzer laden keine lokalen PGN-Dateien hoch. Das PGN wird im Prototyp nur intern aus den Plattformdaten verarbeitet.
- Es gibt noch keine KI-Erklärungsintegration. Die angezeigten Erklärungen sind regelbasierte Textbausteine.
- Es gibt noch keine dauerhafte Elo-Verlaufsspeicherung, Nutzerkonten, Trainingspläne oder übergreifende Schwächenanalyse.
- Die Klassifikationsgrenzen und die Genauigkeitsformel im Prototyp sind nicht als endgültig freigegebene Chesslytics-Spezifikation zu behandeln. Vor Produktivnutzung fachlich prüfen, testen und zentral dokumentieren.
- Stockfish liefert Engine-Bewertungen. KI-Agenten dürfen keine Engine-Bewertungen oder Varianten erfinden.

## 5. Prüfbedarf vor Integration

1. Vorhandene Repository-Architektur und Build-System prüfen, bevor Dateien verschoben oder umgebaut werden.
2. Den Prototyp nicht blind in die Root-Dateien kopieren und keine vorhandenen Projektdateien überschreiben.
3. Die drei Laufzeit-Abhängigkeiten korrekt bereitstellen und ihre relativen Pfade/Worker-Konfiguration prüfen.
4. Lizenz- und Copyright-Hinweise erhalten. Stockfish-Dateien stehen unter GPLv3; die chess.js-Lizenzdatei muss ebenfalls mitgeführt werden.
5. Beide Importadapter gegen aktuelle offizielle API-Dokumentation und reale Testkonten prüfen.
6. Beide Adapter gegen denselben Contract testen; Chess.com erst nach dem schriftlichen Permission-Gate für öffentliche Nutzer aktivieren.
7. Engine-Ladefehler, fehlende WASM-Datei, falschen MIME-Type, ungültige Benutzernamen, leere Partien und lange Partien testen.
8. Klassifikation gegen Referenzstellungen und eine freigegebene Chesslytics-Klassifikationsspezifikation testen.
9. Mobile und Desktop-Layout prüfen.
10. Erst nach bestandenen Tests in die Hauptanwendung integrieren.

## 6. Aufgabenverteilung

- **Claude:** Architektur prüfen und eine sichere Integration in die bestehende Anwendung vorschlagen; keine bestehenden Funktionen ohne Freigabe ersetzen.
- **GitHub Copilot:** Build-/Importprobleme, Worker/WASM-Pfade und Tests untersuchen.
- **DeepSeek:** unabhängiges Review der Analyse- und Klassifikationslogik durchführen.
- **Perplexity:** aktuelle offizielle Lichess-/Chess.com-API- und Lizenzinformationen recherchieren; Primärquellen angeben.
- **ChatGPT:** Aufgaben koordinieren, Anforderungen abgleichen und Reviews konsolidieren.

## 7. Importstatus und fehlende Datei

Das Archiv wurde lokal geprüft und entpackt. Die GitHub-Integration benötigt die einzelnen Dateien. Die GitHub-Textdatei-Schnittstelle kann die 7,3-MB-WASM-Binärdatei nicht als normale UTF-8-Datei übertragen. Sie muss im Repository als echte Binärdatei hochgeladen werden; eine Base64-Textdatei ist kein Ersatz für die benötigte `.wasm`-Datei.

**Kein Agent darf behaupten, dass der Prototyp bereits vollständig integriert oder getestet wurde, solange die WASM-Datei fehlt und die beschriebenen Tests nicht ausgeführt wurden.**
