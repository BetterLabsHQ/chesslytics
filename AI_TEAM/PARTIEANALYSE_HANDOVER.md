# Partieanalyse – technische Übergabe für alle KI-Agenten

**Historische Quelle:** `codes/gamereview/chesslyt-analyse-gefixt.zip` (wurde laut GitHub-Commit `24f3da77930c6300eefcba753cac5d8bdb65f5f4` am 28.12.2026 um 14:49:57 UTC aus dem Repository entfernt).  
**Aktuelle Prototypdateien:** `features/game-analysis/prototype/` auf `main` (sechs Dateien vorhanden; siehe unten).  
**Import-Branch:** `feature/game-analysis-import` — bei der GitHub-Branchsuche am 30.12.2026 nicht zurückgegeben; Existenz vor Nutzung verifizieren und nicht aus dieser historischen Übergabe ableiten.  
**Status:** Das Originalarchiv ist in den geprüften Repository-Refs nicht vorhanden und wurde in der verbundenen Datei-/Library-Suche nicht gefunden. Die folgenden ZIP-Angaben sind historische Dokumentation und keine erneute Prüfung des Originalarchivs.  
**Wichtig:** Diese Übergabe beschreibt den vorhandenen Prototyp. Sie ist keine Freigabe für einen Produktiv-Release.

## Aktueller Verifikationsstatus (30.12.2026)

- GitHub bestätigt die Löschung des ursprünglichen ZIP-Archivs durch Commit `24f3da77930c6300eefcba753cac5d8bdb65f5f4`. Der Pfad liefert auf `main` und `research/ch-001-002-import-apis` 404.
- Auf `main` sind diese sechs Dateien unter `features/game-analysis/prototype/` vorhanden: `index.html`, `chess.js`, `stockfish-18-lite-single.js`, `stockfish-18-lite-single.wasm`, `Copying.txt` und `chess-js-LICENSE.txt`.
- `codes/gamereview/prototype-source/` enthält aktuell nur diese README, nicht die entpackten Quellcode-Dateien. Die aktuelle Laufzeitdateien liegen im oben genannten `features/`-Pfad.
- Die vorhandenen Dateien belegen nicht, dass der frühere ZIP-Inhalt vollständig oder byte-identisch rekonstruiert wurde. Die Tabelle und die technischen Beschreibungen darunter sind als historische Handover-Angaben zu lesen, bis sie gegen die aktuellen Dateien einzeln verifiziert wurden.
- Die Branchsuche gab `feature/game-analysis-import` nicht zurück. Das ist kein abschließender Beweis der Nichtexistenz; Claude muss die Branch-Existenz vor dem Arbeiten prüfen. `research/ch-001-002-import-apis` existiert, ist gegenüber dem aktuellen `main` aber divergent (2 Commits voraus, 95 zurück) und darf nicht als aktueller `main`-Stand behandelt werden.
- Die aktuelle Produktentscheidung hält Lichess und Chess.com gleichrangig. Chess.com bleibt für interne Entwicklung/Tests erhalten; nur die öffentliche Produktionsaktivierung ist bis zur erforderlichen Klärung gesondert gated.

## 1. Historisch dokumentierter Inhalt des ZIP-Archivs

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

## 7. Aktueller Import- und Dateistatus

Das Originalarchiv ist nicht mehr im aktuellen Repository vorhanden; seine Löschung ist in Commit `24f3da77930c6300eefcba753cac5d8bdb65f5f4` dokumentiert. Die frühere Aussage, die WASM-Datei fehle noch im Repository, ist überholt: `features/game-analysis/prototype/stockfish-18-lite-single.wasm` ist auf `main` vorhanden (Blob-SHA `b42ae692618292c145af06b2c5b0fbf20744c30d`). Auch die zugehörigen JavaScript-, Schachbibliotheks- und Lizenzdateien liegen dort.

**Dateipräsenz ist kein Laufzeitnachweis.** Browser-Loading, Worker-/WASM-Start, MIME-Verhalten, UCI-Handshake und vollständige Analyse müssen weiterhin tatsächlich getestet werden. Kein Agent darf aus der bloßen Existenz der Dateien Produktionsreife ableiten oder behaupten, der gelöschte ZIP-Inhalt sei aktuell verfügbar.
