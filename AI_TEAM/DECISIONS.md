# Chesslytics – Architekturentscheidungen

> **Zweck:** Festhalten der technischen Leitlinien und verbindlichen Produktvorgaben für die Partieanalyse.  
> **Stand:** 30.12.2026  
> **Geltungsbereich:** MVP der Partieanalyse  
> **Wichtig:** Dieses Dokument legt die Architektur auf Komponenten- und Datenfluss-Ebene fest. Es legt noch kein konkretes Framework, Backend-Hostingprodukt oder Datenbanksystem fest.

## 1. Entscheidungsstatus

Die Einträge sind in drei Gruppen unterteilt:

- **Festgelegt:** Durch die Produktanforderungen bzw. die vorliegende Abstimmung bereits vorgegeben.
- **Architektur-Baseline:** Die technische Richtung, nach der Claude den MVP planen soll. Konkrete Implementierungsdetails müssen vor dem Coding mit dem tatsächlichen Prototyp abgeglichen werden.
- **Offen:** Benötigt weitere Prüfung oder eine ausdrückliche Entscheidung.

## 2. Festgelegte Produktvorgaben

### Website-Design und Plattform

**Status:** Festgelegt

- Wix und Wix/Velo sind für Chesslytics ausgeschlossen und sollen nicht als Website- oder Anwendungsplattform verwendet werden.
- Figma Make ist das vom Projektinhaber verwendete und bestätigte Tool für die Erstellung und Veröffentlichung der Chesslytics-Web-App.
- Figma Make ist damit die festgelegte Plattformrichtung; Figma Sites ist kein offener Projektblocker und wird nicht als alternative oder notwendige Migration im Arbeitsplan geführt.
- Die konkrete Figma-Make-Konfiguration für Backend, Datenbank, Authentifizierung, Datenregion, GitHub-Workflow, Exportierbarkeit und laufende Kosten muss noch anhand des tatsächlichen Projekts verifiziert werden.
- Die GitHub-Repository-Regel bleibt bestehen: GitHub ist die Quelle der Wahrheit für Code und gemergte Änderungen. Der konkrete Arbeitsablauf zwischen Figma Make und GitHub muss damit vereinbar sein.
- Eine eigene Domain ist für die erste Veröffentlichung nicht als Voraussetzung festgelegt.

### DEC-001 – Import ausschließlich per Benutzername

**Status:** Festgelegt

Nutzer wählen Chess.com oder Lichess und geben ihren Benutzernamen ein. Partien werden direkt über die jeweilige Plattform bezogen.

Nicht vorgesehen:
- PGN-Datei-Upload durch Nutzer
- manueller PGN-Import
- Import aus lokalen Dateien

PGN darf intern verarbeitet werden, wenn eine Plattform die Partiedaten in diesem Format bereitstellt.

### DEC-002 – Gleichwertige Importziele: Lichess und Chess.com

**Status:** Festgelegt am 28.12.2026

Lichess und Chess.com sind gleichwertige Zielplattformen von Chesslytics. Beide müssen mit derselben fachlichen Tiefe, demselben Funktionsumfang und denselben Qualitätsanforderungen untersucht, geplant und entwickelt werden. Keine Plattform erhält automatisch eine höhere Produktpriorität.

Beide Plattformen erhalten getrennte Source-Adapter, die in ein gemeinsames internes Spielformat und dieselbe plattformneutrale Analysepipeline übergeben. Die Entwicklung und Contract-Tests beider Adapter sollen parallel erfolgen, soweit dies praktisch möglich ist.

Die Reihenfolge der öffentlichen Produktionsfreigabe ist von der Produktpriorität getrennt. Sie wird anhand nachgewiesener technischer Reife, Zuverlässigkeit, API-Vorgaben, Datenschutz und Permission-Gates für jede Plattform einzeln festgelegt. Eine aktuell früher erfüllte Freigabebedingung ist keine dauerhafte Plattformpräferenz.

Chess.com darf vor dem öffentlichen Launch implementiert und in einer nicht öffentlichen Entwicklungs- bzw. Testumgebung intern getestet werden. Der unveröffentlichte Status ist jedoch keine pauschale rechtliche Freigabe. Vor dem Produktionseinsatz für öffentliche Nutzer müssen die dann geltenden Chess.com-Nutzungsbedingungen und API-Vorgaben geprüft werden. Bleibt die Zulässigkeit der geplanten kommerziellen Engine-/KI-Analyse unklar, ist vor der Freigabe eine schriftliche Klärung/Autorisierung einzuholen. Eine solche Erlaubnis ist derzeit nicht bestätigt.

Diese Regel trennt gleichwertige Produktziele, interne Entwicklung und öffentliche Produktionsfreigabe. Sie ist keine rechtliche Bewertung.

### DEC-003 – Verbindliche Prüfung von Produkt- und Funktionsnamen

**Status:** Festgelegt am 29.12.2026

Vor jeder Einführung, Änderung, Umbenennung oder Veröffentlichung eines Namens für Produktbereiche, Funktionen, Features, Metriken, Analyse-Kategorien, UI-Elemente, Trainingsangebote, Marketing-Bezeichnungen oder sonstige Chesslytics-Angebote muss eine dokumentierte Marken- und Kennzeichenprüfung erfolgen.

Verbindliche Anforderungen:

- Die Prüfung muss vor der Übernahme in Code, Figma, Dokumentation, Website, Marketingmaterial oder öffentliche Kommunikation stattfinden.
- Zu prüfen sind identische und verwechslungsfähige ähnliche Bezeichnungen, einschließlich Schreibweisen, Klang, Bedeutung und relevanter Übersetzungen.
- Die Recherche muss die relevanten Zielmärkte und Waren-/Dienstleistungsklassen berücksichtigen. Für Deutschland und die EU sind insbesondere die offiziellen Register des DPMA und EUIPO sowie bei Bedarf WIPO-Datenbanken heranzuziehen.
- Suchmaschinenrecherche allein ist keine ausreichende Freigabe. Treffer, ähnliche Marken, Registerstatus, Inhaber, Klassen, Gebiete, Quellen und Prüfdatum müssen dokumentiert werden.
- Allgemeine oder beschreibende Begriffe sind nicht automatisch geschützt; umgekehrt bedeutet das Fehlen eines exakten Registertreffers nicht automatisch, dass ein Name rechtlich frei ist.
- KI-Agenten dürfen eine Vorprüfung und Risikoeinschätzung liefern, aber keine verbindliche Rechtsberatung oder garantierte rechtliche Freigabe behaupten.
- Bei möglichen Konflikten, unklarer Rechtslage oder geplantem kommerziellem Einsatz ist vor der Verwendung eine qualifizierte markenrechtliche Prüfung einzuholen. Bis zur Klärung bleibt der Name gesperrt.
- Die finale Übernahme eines Namens benötigt die dokumentierte Freigabe des Projektverantwortlichen.

Der Prüfablauf, die Mindestquellen und das Dokumentationsschema stehen in `AI_TEAM/BRAND_AND_NAMING_POLICY.md`. Diese Regel gilt für alle Mitwirkenden und Agenten.

## 3. Architektur-Baseline für den MVP

### DEC-003 – Getrennter Import-Layer

**Status:** Architektur-Baseline

Der Import wird in plattformspezifische Adapter aufgeteilt. Lichess und Chess.com sind gleichwertige Integrationsziele; beide Adapter sollen mit gleichem Umfang und Qualitätsstandard entwickelt und getestet werden. Beide Adapter übergeben normalisierte Daten an dieselbe plattformneutrale Analysepipeline und dürfen die Analysekomponenten nicht von plattformspezifischen API-Antworten abhängig machen.

Aufgaben des Import-Layers:
- Benutzernamen validieren und normalisieren, soweit die Plattformregeln dies erlauben.
- Partien über die offizielle Schnittstelle abrufen.
- API-Fehler, nicht existierende Nutzer, leere Ergebnisse und Rate Limits sauber behandeln.
- Plattformdaten an das interne Spielformat übergeben.

### DEC-004 – Serverseitiger Import-Proxy

**Status:** Architektur-Baseline

Die Abrufe beider Plattformen sollen über serverseitige Endpunkte erfolgen, nicht direkt aus dem Browser.

Begründung:
- Plattformvorgaben wie User-Agent, plattformspezifische Serialisierung, Rate Limits und Caching können zentral durchgesetzt werden.
- Der Server kann die unterschiedlichen Request- und Cache-Modelle der beiden APIs kontrolliert behandeln.
- API-Fehler und Wiederholungsversuche lassen sich kontrolliert handhaben.
- Die Importlogik bleibt vom Frontend getrennt.

Der Proxy soll keine API-Schlüssel oder Zugangsdaten im Browser offenlegen. Für den öffentlichen Lichess-Partienexport ist zunächst kein Nutzer-Token vorgesehen.

### DEC-005 – Ein internes, plattformneutrales Spielformat

**Status:** Architektur-Baseline

Alle importierten Partien werden vor der Analyse in ein einheitliches internes Datenmodell überführt.

Mindestens vorzusehende Felder:
- Quellplattform
- plattformspezifische Partie-ID
- Quell-URL, sofern verfügbar
- Spieler und Farben
- Ratings, sofern verfügbar
- Ergebnis
- Partiezeitpunkt in UTC
- Zeitkontrolle und Spielmodus, sofern verfügbar
- Variante bzw. Regeltyp
- Zugfolge bzw. intern geparste Partiedaten
- optionale Metadaten wie Eröffnung und Zugzeiten

Zeitstempel und Einheiten müssen beim Import normalisiert werden. Insbesondere unterscheiden sich die Zeitangaben der Plattformen (Chess.com: Sekunden; Lichess: Millisekunden).

### DEC-006 – Import in begrenzten, fortsetzbaren Einheiten

**Status:** Architektur-Baseline

Der MVP darf nicht voraussetzen, dass eine komplette Account-Historie in einem einzigen Request geladen werden kann.

Vorgaben:
- Lichess-Requests entsprechend der aktuellen Dokumentation serialisieren und begrenzen.
- Chess.com-Requests konservativ seriell ausführen und Cache-Validatoren nutzen.
- Beide Imports begrenzen und fortsetzbar gestalten.
- Bei 429 mindestens die dokumentierte Wartezeit beachten und anschließend kontrolliert erneut versuchen.
- Keine feste maximale API-Durchsatzrate annehmen.
- Doppelte Partien anhand einer Kombination aus Quellplattform und plattformspezifischer Partie-ID erkennen.

Die konkrete Standardanzahl der Partien pro Import ist noch offen.

### DEC-007 – Import und Engine-Analyse strikt trennen

**Status:** Architektur-Baseline

Der Import liefert normalisierte Partiedaten. Die Analysekomponente verarbeitet ausschließlich dieses interne Format und kennt keine direkten Plattform-API-Antworten.

Stockfish ist für die eigentliche Engine-Bewertung und Variantenberechnung zuständig. KI-Erklärungen dürfen Engine-Ausgaben erläutern, aber keine Bewertungen oder Varianten erfinden.

Die konkrete Ausführungsumgebung von Stockfish (Browser/WASM-Worker oder Backend) bleibt offen, bis der vorhandene ZIP-Prototyp geprüft und Last, Laufzeit sowie Hosting-Anforderungen bewertet wurden.

### DEC-008 – MVP zunächst auf beendete Standardpartien begrenzen

**Status:** Architektur-Baseline

Im ersten MVP werden beendete Standard-Schachpartien analysiert. Andere Varianten und Chess960 werden zunächst ausgeschlossen oder als nicht unterstützt gekennzeichnet. Eine spätere Erweiterung benötigt eigene Tests und eine bestätigte Engine-/Regelunterstützung.

## 4. Bewusst noch nicht entschieden

Folgende Punkte werden nicht ohne technische Prüfung festgelegt:

1. **Frontend-Framework:** konkretes Framework und technische Struktur der eigenständigen Web-App.
2. **Backend-Hosting:** konkreter Anbieter und Framework.
3. **Datenbank und Persistenz:** ob importierte Partien dauerhaft gespeichert werden und welches System dafür geeignet ist.
4. **Stockfish-Ausführung:** Browser/WASM-Worker oder serverseitig.
5. **Importumfang:** Standardanzahl, vollständige Historie und Synchronisierungsstrategie.
6. **Konten und Datenschutz:** Nutzerkonten, Einwilligungen, Löschkonzept und Aufbewahrungsdauer.
7. **Hosting:** endgültiger Hosting-Anbieter für Backend-/Anwendungskomponenten; Vercel ist derzeit nur eine mögliche Option.
8. **Chess.com:** Umfang und Bedingungen einer möglichen schriftlichen Freigabe.
9. **Zugklassifikationen:** Die zuletzt freigegebene Chesslytics-Klassifikationsspezifikation muss vor der Implementierung herangezogen werden.

## 5. Vorgesehener Datenfluss

    Nutzer
      | Plattform auswählen + Benutzername eingeben
      v
    Chesslytics-Frontend
      | Import anfordern
      v
    Backend-Import-Endpunkt
      |
      v
    Plattformspezifischer Adapter
      | Lichess- und Chess.com-Adapter (gleichwertige Ziele)
      v
    Validierung + Normalisierung
      |
      v
    Internes Spielformat
      |
      v
    Stockfish-Analyse
      | Engine-Bewertungen + Varianten
      v
    Zugklassifikation + Analyse-Erklärungen
      |
      v
    Ergebnisdarstellung im Frontend

Der Ablauf beschreibt die logische Trennung. Er schreibt keine konkrete Programmiersprache oder Hostingplattform vor.

## 6. Nächste technische Aufgaben

| Aufgabe | Verantwortlich | Ergebnis |
|---|---|---|
| ZIP-Prototyp untersuchen | Claude | Tatsächliche Struktur, verwendete Bibliotheken, Import- und Engine-Ablauf dokumentieren |
| Lichess-Backend-Proxy konkret planen | Claude, mit ChatGPT | Endpunkt, User-Agent, Serialisierung, Fehler- und Retry-Verhalten |
| Internes Spielformat spezifizieren | Claude, ChatGPT | Datenmodell mit Feldtypen und Normalisierungsregeln |
| Importgrenze und Fortsetzung entwerfen | Claude | Begrenzter, fortsetzbarer Import |
| Stockfish-Ausführungsort vergleichen | Claude, Perplexity | Browser/WASM vs. Backend mit Laufzeit- und Hostingvergleich |
| Chess.com-API- und Nutzungsbedingungen prüfen | Projektverantwortlicher, bei Bedarf mit Perplexity | Aktuelle Vorgaben dokumentieren; offene Fragen vor öffentlichem Einsatz schriftlich klären. Interne Entwicklung und Tests dürfen vorher stattfinden. |

## 7. Änderungsregel

Änderungen an diesen Entscheidungen müssen mit Datum, Begründung, Auswirkungen und Status dokumentiert werden. Claude darf technische Alternativen vorschlagen, aber keine der festgelegten Produktvorgaben stillschweigend ändern.

---

**Leitprinzip:** Lichess und Chess.com sind gleichwertige Integrationsziele und werden parallel gegen ein gemeinsames Datenmodell entwickelt und getestet. Die öffentliche Freigabe jeder Plattform richtet sich nach ihren eigenen technischen, Zuverlässigkeits- und Permission-Gates.
