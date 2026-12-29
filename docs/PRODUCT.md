# Chesslytics – Produktübersicht

## Ziel
Spielern helfen, ihre Partien zu verstehen und gezielt besser zu werden. Die Plattform soll nicht nur Engine-Zahlen anzeigen, sondern wichtige Entscheidungen erklären.

## Analyse-MVP
- Plattform wählen: Lichess oder Chess.com.
- Partien anhand eines Benutzernamens abrufen.
- Abgeschlossene Standardpartien analysieren.
- Stockfish-Bewertungen und Varianten verwenden.
- Züge anhand des freigegebenen Chesslytics-Klassifikationssystems einordnen.
- Kritische Züge, verpasste Chancen und gute Entscheidungen verständlich erklären.

## Importregel
Ausschließlich direkter Plattformimport per Benutzername. Kein PGN-Upload, kein manueller PGN-Import und kein Import lokaler Dateien. Internes PGN-Parsing ist zulässig, wenn eine Plattform PGN liefert.

## Plattformstrategie
- Lichess und Chess.com haben die gleiche Produktpriorität. Beide Adapter werden gegen dasselbe plattformneutrale Spiels schema und dieselbe Analysepipeline entwickelt und getestet.
- Keine Plattform erhält automatisch Vorrang bei der Implementierung oder Produktplanung. Beide sollen denselben funktionalen Umfang und Qualitätsstandard erreichen.
- Die Reihenfolge einer öffentlichen Freigabe ist eine separate, evidenzbasierte Entscheidung. Sie richtet sich nach technischer Zuverlässigkeit, API-Anforderungen und erforderlichen Berechtigungen – nicht nach einer festen Plattformpräferenz.
- Chess.com darf während der unveröffentlichten Entwicklungsphase implementiert und intern getestet werden. Vor der öffentlichen Produktionsfreigabe ist eine schriftliche Klärung/Genehmigung für die geplante öffentliche Spielübernahme und Analyse einzuholen, sofern die geltenden Bedingungen die Nutzung nicht eindeutig abdecken. Eine Genehmigung liegt derzeit nicht als bestätigt vor.
- Auch Lichess muss vor der Produktionsfreigabe seine dokumentierten Anforderungen erfüllen, insbesondere User-Agent, serielle Anfragen, Rate-Limit-Behandlung und Datenverarbeitung.

## Nach dem Analyse-MVP
Erweiterte Statistiken und Trainingsfunktionen folgen nach einer zuverlässigen Analysebasis.

## Nicht festgelegt
Preismodell, finale Website-Plattform, Backend-Framework, Datenbank und Hostinganbieter.
