# Chesslytics – Architekturentscheidungen

> **Zweck:** Festhalten der technischen Leitlinien und verbindlichen Produktvorgaben für die Partieanalyse.  
> **Stand:** 28.12.2026  
> **Geltungsbereich:** MVP der Partieanalyse  
> **Wichtig:** Dieses Dokument legt die Architektur auf Komponenten- und Datenfluss-Ebene fest. Es legt noch kein konkretes Framework, Hostingprodukt oder Datenbanksystem fest.

## 1. Entscheidungsstatus

Die Einträge sind in drei Gruppen unterteilt:

- **Festgelegt:** Durch die Produktanforderungen bzw. die vorliegende Abstimmung bereits vorgegeben.
- **Architektur-Baseline:** Die technische Richtung, nach der Claude den MVP planen soll. Konkrete Implementierungsdetails müssen vor dem Coding mit dem tatsächlichen Prototyp abgeglichen werden.
- **Offen:** Benötigt weitere Prüfung oder eine ausdrückliche Entscheidung.

## 2. Festgelegte Produktvorgaben

### DEC-001 – Import ausschließlich per Benutzername

**Status:** Festgelegt

Nutzer wählen Chess.com oder Lichess und geben ihren Benutzernamen ein. Partien werden direkt über die jeweilige Plattform bezogen.

Nicht vorgesehen:
- PGN-Datei-Upload durch Nutzer
- manueller PGN-Import
- Import aus lokalen Dateien

PGN darf intern verarbeitet werden, wenn eine Plattform die Partiedaten in diesem Format bereitstellt.

### DEC-002 – Lichess zuerst, Chess.com erst nach Freigabe

**Status:** Festgelegt für die MVP-Reihenfolge

Lichess wird zuerst integriert. Der öffentliche Partienexport ist dokumentiert und kann ohne Nutzer-Login genutzt werden.

Die Chess.com-Integration bleibt blockiert, bis die konkrete Nutzung durch Chesslytics schriftlich mit Chess.com geklärt ist. Die KI-Beschränkungen in Abschnitt 4.D der Chess.com User Agreement dürfen nicht ignoriert werden.

Das ist eine technische Projektentscheidung zur Risikobegrenzung und keine rechtliche Bewertung.

## 3. Architektur-Baseline für den MVP

### DEC-003 – Getrennter Import-Layer

**Status:** Architektur-Baseline

Der Import wird in plattformspezifische Adapter aufgeteilt. Der erste Adapter ist Lichess. Ein späterer Chess.com-Adapter darf die Analysekomponenten nicht von plattformspezifischen API-Antworten abhängig machen.

Aufgaben des Import-Layers:
- Benutzernamen validieren und normalisieren, soweit die Plattformregeln dies erlauben.
- Partien über die offizielle Schnittstelle abrufen.
- API-Fehler, nicht existierende Nutzer, leere Ergebnisse und Rate Limits sauber behandeln.
- Plattformdaten an das interne Spielformat übergeben.

### DEC-004 – Serverseitiger Import-Proxy

**Status:** Architektur-Baseline

Der Lichess-Abruf soll über einen serverseitigen Endpunkt erfolgen, nicht direkt aus dem Browser.

Begründung:
- Lichess verlangt einen aussagekräftigen User-Agent.
- Der Server kann Anfragen serialisieren und Rate Limits zentral behandeln.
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
- Lichess-Anfragen seriell ausführen.
- Importumfang begrenzen und Fortsetzung ermöglichen.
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

1. **Frontend und Website-Plattform:** Wix/Velo, eigenständige Web-App oder eine Kombination.
2. **Backend-Hosting:** konkreter Anbieter und Framework.
3. **Datenbank und Persistenz:** ob importierte Partien dauerhaft gespeichert werden und welches System dafür geeignet ist.
4. **Stockfish-Ausführung:** Browser/WASM-Worker oder serverseitig.
5. **Importumfang:** Standardanzahl, vollständige Historie und Synchronisierungsstrategie.
6. **Konten und Datenschutz:** Nutzerkonten, Einwilligungen, Löschkonzept und Aufbewahrungsdauer.
7. **Chess.com:** Umfang und Bedingungen einer möglichen schriftlichen Freigabe.
8. **Zugklassifikationen:** Die zuletzt freigegebene Chesslytics-Klassifikationsspezifikation muss vor der Implementierung herangezogen werden.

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
      | Lichess (MVP)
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
| Chess.com-Nutzung schriftlich klären | Projektverantwortlicher | Schriftliche Rückmeldung bzw. Freigabe vor Implementierung |

## 7. Änderungsregel

Änderungen an diesen Entscheidungen müssen mit Datum, Begründung, Auswirkungen und Status dokumentiert werden. Claude darf technische Alternativen vorschlagen, aber keine der festgelegten Produktvorgaben stillschweigend ändern.

---

**Leitprinzip:** Erst einen zuverlässigen und überprüfbaren Lichess-Import mit sauber getrennter Analyse bauen. Weitere Plattformen und konkrete Infrastruktur folgen erst nach technischer bzw. rechtlicher Klärung.
