# Chesslytics – Development Log

## 2026-12-28 – Chess.com-Entwicklungsregel präzisiert
- Historischer Hinweis: In dieser frühen Änderung wurde DEC-002 noch mit Lichess-first-Priorität beschrieben. Dieser Zwischenstand wurde später am 28.12.2026 durch den ausdrücklich bestätigten Dual-track-Beschluss ersetzt; Lichess und Chess.com sind seitdem gleichwertige Produktziele.
- Festgehalten, dass Chess.com bereits vor dem öffentlichen Launch entwickelt und in einer nicht öffentlichen Umgebung intern getestet werden darf.
- Klargestellt, dass Chess.com deshalb nicht aus dem Projekt entfernt oder allein wegen des unveröffentlichten Status im Prototyp deaktiviert werden muss.
- Die Prüfung der aktuellen Chess.com-Nutzungsbedingungen und API-Vorgaben bleibt vor dem öffentlichen Einsatz erforderlich; offene Fragen sind bei Bedarf schriftlich zu klären.
- README und Projektkontext an die aktualisierte Entscheidung angepasst.
- Keine Anwendungslogik, Prototyp-Dateien oder Deployment-Einstellungen verändert.
- Keine Veröffentlichung ausgelöst.

## 2026-12-28 – Veröffentlichungsstatus dokumentiert
- Festgehalten, dass die Chesslytics-Website noch nicht öffentlich veröffentlicht wurde.
- Bestätigt, dass derzeit keine offizielle öffentliche Produktions-URL vorliegt.
- Festgelegt, dass Preview-/Test-Deployments nicht als veröffentlichte Website gelten.
- Festgelegt, dass eine nicht erreichbare URL oder 404-Antwort vor dem Launch nicht automatisch als Fehler im Anwendungscode gewertet werden darf.
- README und Projektkontext um den unveröffentlichten Status ergänzt.
- Keine Anwendungslogik, Website-Dateien oder Deployment-Einstellungen verändert.
- Keine Veröffentlichung ausgelöst.

## 2026-12-28 – Dokumentationsstruktur bereinigt
- `AI_TEAM/` als zentrale Ablage für Teamkoordination und Projektdokumentation festgelegt.
- Neue verbindliche Teamregeln erstellt; die frühere Fassung unverändert archiviert.
- Rollenprofile für ChatGPT, Claude, Copilot, Perplexity und DeepSeek ergänzt. Wix wurde später ausdrücklich als Plattform für Chesslytics ausgeschlossen.
- Root-README und Produkt-/Architektur-/API-Dokumentation ergänzt.
- Leere Duplikat-Platzhalter entfernt.
- Keine Anwendungslogik und keinen Prototyp-Code verändert.
- Keine Anwendungstests ausgeführt; die Änderung betrifft ausschließlich Dokumentation und Repository-Struktur.


## 2026-12-28 – Dual-track Importstrategie beschlossen
- Der Projektverantwortliche hat Lichess und Chess.com als gleichwertige Zielplattformen bestätigt.
- Die frühere Lichess-first-Produktpriorität wurde durch gleichwertige Source-Adapter mit gemeinsamem kanonischem Spielformat und gemeinsamer Analysepipeline ersetzt.
- Beide Adapter sollen parallel entwickelt und gegen denselben Contract getestet werden.
- Die öffentliche Produktionsfreigabe bleibt gate-driven und wird pro Plattform anhand von API-Konformität, Zuverlässigkeit, Datenschutz und Permission entschieden.
- Für Chess.com ist die schriftliche Klärung/Autorisierung der geplanten öffentlichen Analyseverwendung weiterhin offen; sie gilt nicht als erteilt.
- Der vergleichende Plattform-Audit wurde als Recherchebericht dokumentiert. Seine API- und Rechtsaussagen müssen vor Implementierung/Produktion gegen aktuelle offizielle Quellen geprüft werden.
- Dokumentationsänderungen werden in einem separaten Branch vorbereitet; keine Anwendungslogik, Engine-Dateien oder Deployment-Einstellungen wurden geändert.
- Keine Anwendungstests ausgeführt; diese Änderungen betreffen ausschließlich Dokumentation.
