# Chesslytics – Rechercheergebnisse

> Zentrale Ablage für Rechercheergebnisse (gemäß „Verbindliche Teamregeln“, Abschnitt 6).

> **Aktualitätshinweis (2026-12-30):** Die Recherche wurde am 28.12.2026 erstellt. Technische Beobachtungen bleiben als historische Recherche dokumentiert; Empfehlungen zur Produktpriorität sind keine verbindlichen Projektentscheidungen. Die aktuelle bestätigte Entscheidung lautet: Lichess und Chess.com haben gleiche Produktpriorität. Keine Integration darf allein wegen des noch nicht erfolgten öffentlichen Launches entfernt oder deaktiviert werden. Für Chess.com bleibt nur die öffentliche Produktionsfreigabe bis zur Klärung der Nutzungsbedingungen gesondert gesperrt.

---

## R-001 · Partieimport über Benutzernamen: Chess.com- und Lichess-API

| Feld | Inhalt |
|---|---|
| Aufgaben-IDs | CH-001 (Chess.com), CH-002 (Lichess); Input für CH-003, CH-005, CH-006, CH-007 |
| Bearbeitet von | Perplexity (Recherche) |
| Stand der Recherche | 28.12.2026 |
| Status | Zur Prüfung durch ChatGPT |
| Verbindliche Vorgabe | Import **ausschließlich** über Benutzernamen. Kein PGN-Upload, kein manueller PGN-Import, kein Import aus lokalen Dateien. PGN, das die APIs liefern, darf intern verarbeitet werden. |

### Kennzeichnung der Aussagen

| Kennzeichnung | Bedeutung |
|---|---|
| **[BESTÄTIGT-DOKU]** | Steht so in der offiziellen Dokumentation (Quelle verlinkt) |
| **[BESTÄTIGT-TEST]** | Am 28.12.2026 selbst per `curl` gegen die Live-API geprüft (Stichprobe, kein Garantieversprechen) |
| **[EMPFEHLUNG]** | Technische Empfehlung von Perplexity, keine Projektentscheidung |
| **[UNSICHER]** | Nicht eindeutig belegt, widersprüchlich dokumentiert oder nur beobachtet |
| **[ANNAHME]** | Nicht überprüfte Annahme, muss vor der Umsetzung verifiziert werden |

---

## 1. Zusammenfassung

1. **Beide Plattformen erlauben den Import über den Benutzernamen ohne Login des Nutzers.** Der Abruf öffentlicher Partien braucht weder bei Chess.com noch bei Lichess eine Authentifizierung. [BESTÄTIGT-DOKU] [BESTÄTIGT-TEST]
2. **Chess.com:** Lesezugriff über die PubAPI (Published-Data API). Partien werden **monatsweise** abgerufen. Zuerst kommt die Liste der Monatsarchive, danach jeder Monat einzeln als JSON (mit PGN in jedem Partieobjekt) oder als Multi-PGN. Ältere Partien sind vollständig abrufbar. Parallele Anfragen können ein `429` auslösen, serielle sind laut Doku unbegrenzt. [BESTÄTIGT-DOKU]
3. **Lichess:** Ein einziger Streaming-Endpunkt `GET /api/games/user/{username}` liefert alle Partien als PGN oder NDJSON. Er bietet viele Filter (`since`, `until`, `max`, `perfType`, `rated`, `sort` …). Der Stream ist gedrosselt (anonym 25 Partien/s). Es darf nur **eine Anfrage gleichzeitig** laufen, und ein `User-Agent` ist Pflicht. [BESTÄTIGT-DOKU]
4. **Einfacher anzubinden:** Lichess (ein Endpunkt, Filter, inkrementeller Abruf per `since`, freie Nutzung laut ToS). **Rechtlich klarer:** ebenfalls Lichess. Bei Chess.com gibt es rechtliche Punkte, die vor dem Livegang geklärt werden müssen (Markenrechte, Bewertungssymbole, KI-Klausel in der User Agreement, Hinweis auf fehlende Verbindung zu Chess.com). [EMPFEHLUNG]
5. **Wix/Velo:** Der Abruf über Velo-Backend (`wix-fetch`) ist technisch möglich, aber durch **14 Sekunden pro Backend-Aufruf** und begrenzte Datenspeicherung eingeschränkt (Free-Site: 1.000 Collection-Items). Für Massenimport und Persistenz größerer Partiemengen ist Velo allein nur bedingt geeignet. [BESTÄTIGT-DOKU] → Architekturentscheidung liegt bei ChatGPT/Projektverantwortlichem.
6. **Historischer Prototypbefund:** Die frühere Recherche beschrieb einen Browser-Import beider APIs und Stockfish 18 lite (WASM/Web Worker) im damaligen Prototyp. Das referenzierte Archiv `codes/gamereview/chesslyt-analyse-gefixt.zip` wurde am 28.12.2026 mit Commit `24f3da77930c6300eefcba753cac5d8bdb65f5f4` aus GitHub entfernt. Auf dem aktuellen `main` liegen sechs extrahierte Prototypdateien unter `features/game-analysis/prototype/`. Deren Vorhandensein bestätigt weder den exakten Inhalt des gelöschten ZIP-Archivs noch Browser-/WASM-Laufzeit oder Produktionsreife.

---

## 2. Chess.com API (PubAPI)

**Primärquelle:** [Chess.com – Published-Data API](https://www.chess.com/news/view/published-data-api) (Stand laut Seite: „Updated: Apr 22, 2026“)
**Ergänzend:** [Chess.com Help Center – What is the PubAPI and how do I use it?](https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it) (Stand: 27.10.2026)

### 2.1 Welche offizielle API gibt es?

- Die PubAPI ist eine **read-only REST-API**, die JSON-LD liefert (normal als JSON parsebar). Sie stellt nur **öffentliche Daten** bereit, also das, was auch ausgeloggte Besucher sehen. Private Daten wie Game-Chat oder bedingte Züge sind ausgeschlossen. [BESTÄTIGT-DOKU] – [PubAPI-Doku](https://www.chess.com/news/view/published-data-api)
- Basis-URL: `https://api.chess.com/pub/…` [BESTÄTIGT-DOKU]
- Für Apps, die **Nutzer authentifizieren** wollen, verweist Chess.com auf ein Antragsformular („please fill out this form, and we will get back to you with instructions“). Ein öffentlich dokumentiertes OAuth gibt es nicht. [BESTÄTIGT-DOKU] – [Help Center](https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it). Für die Produktentscheidung (nur Benutzername) wird das **nicht** benötigt.

### 2.2 Relevante Endpunkte für den Import über Benutzernamen

Alle Angaben: [BESTÄTIGT-DOKU] – [PubAPI-Doku](https://www.chess.com/news/view/published-data-api)

| Zweck | Endpunkt | Hinweis |
|---|---|---|
| Benutzername prüfen / Profil | `GET https://api.chess.com/pub/player/{username}` | Liefert u. a. `username`, `player_id` (unveränderlich), `status` (`closed`, `closed:fair_play_violations`, `basic`, `premium`, `mod`, `staff`), `joined`, `last_online` |
| Liste der Monatsarchive | `GET https://api.chess.com/pub/player/{username}/games/archives` | Array von URLs, aufsteigend chronologisch |
| Partien eines Monats (JSON) | `GET https://api.chess.com/pub/player/{username}/games/{YYYY}/{MM}` | Abgeschlossene Live- und Daily-Partien, aufsteigend nach Ende sortiert |
| Partien eines Monats (Multi-PGN) | `GET https://api.chess.com/pub/player/{username}/games/{YYYY}/{MM}/pgn` | `Content-Type: application/x-chess-pgn`, kein JSON |
| Laufende Daily-Partien | `GET https://api.chess.com/pub/player/{username}/games` | Für die Analyse abgeschlossener Partien nicht relevant |
| Live-Archiv nach Zeitkontrolle | `GET https://api.chess.com/pub/player/{username}/games/live/{BASETIME}/{INCREMENT}` | Optional |
| Statistiken / Ratings | `GET https://api.chess.com/pub/player/{username}/stats` | Für späteren Fortschritt nützlich, nicht für den Import nötig |

### 2.3 Zurückgegebene Partiedaten (Monatsarchiv, JSON)

Laut Doku pro Partie: `white`/`black` (je `username`, `rating` nach der Partie, `result`, `@id`), `accuracies` (falls von Chess.com berechnet), `url`, `fen` (Endstellung), `pgn` (vollständige PGN), `start_time` (nur Daily), `end_time`, `time_control`, `rules` (`chess`, `chess960`, `bughouse`, `kingofthehill`, `threecheck`, `crazyhouse`), `eco` (URL), `tournament`, `match`. [BESTÄTIGT-DOKU]

Im Live-Test (Archiv `hikaru/2026/11`, 587 Partien, ca. 2,5 MB) kamen zusätzlich vor: `uuid` (pro Partie und pro Spieler), `rated`, `time_class`, `initial_setup`, `tcn`. Die PGN enthält Header wie `UTCDate`, `UTCTime`, `WhiteElo`, `BlackElo`, `TimeControl`, `Termination`, `ECO`, `Link` sowie **Uhrzeiten pro Zug** als `{[%clk 0:02:58.7]}`. [BESTÄTIGT-TEST]
→ `tcn` und die Spieler-`uuid` im Monatsarchiv sind in der Doku für dieses Endpunkt **nicht** beschrieben. Nicht darauf verlassen. [UNSICHER]

Zeitangaben sind Unix-Timestamps in **Sekunden**. [BESTÄTIGT-DOKU]

### 2.4 Ältere Partien

- Die Archivliste reicht bis zum ersten Monat mit Partien zurück, im Test bei `erik` bis **2007/07**. Ältere Partien sind also vollständig monatsweise abrufbar. [BESTÄTIGT-DOKU] [BESTÄTIGT-TEST]
- Ein Monat ohne Partien (auch ein zukünftiger) liefert `200` mit `{"games":[]}`. [BESTÄTIGT-TEST]

### 2.5 Rate Limits und Caching

- **Serieller Zugriff ist unbegrenzt.** Bei **parallelen** Anfragen können einzelne mit `429 Too Many Requests` abgelehnt werden. Bei „abnormaler oder verdächtiger Aktivität“ kann die Anwendung ganz blockiert werden. Ein erkennbarer `User-Agent` mit Kontaktdaten wird empfohlen. [BESTÄTIGT-DOKU] – [PubAPI-Doku](https://www.chess.com/news/view/published-data-api), [Help Center](https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it)
- Beispiel-UA aus dem Help Center: `User-Agent: my-profile-tool/1.2 (username: your_username; contact: me@example.com)` [BESTÄTIGT-DOKU]
- Jede Antwort enthält `ETag` und `Last-Modified`. Mit `If-None-Match` bzw. `If-Modified-Since` kommt `304 Not Modified` zurück. [BESTÄTIGT-DOKU] Im Test geprüft: `304` bei passendem ETag. [BESTÄTIGT-TEST]
- `Accept-Encoding: gzip` spart bis zu 80 % Bandbreite. [BESTÄTIGT-DOKU]
- **Aktualität der Daten:** Die Doku widerspricht sich. Sie nennt „refresh at most once every 12 hours“ und „at most once every 24 hours, if not noted otherwise“. Im Test hatte das laufende Monatsarchiv `cache-control: max-age=5` und ein `Last-Modified` von etwa einer Stunde vorher. [UNSICHER] → Nutzer darauf hinweisen, dass gerade gespielte Partien verzögert erscheinen können.
- Etwa 3 % der Spieler nutzen noch die alte „v2“-Website. Deren Daten können veraltet sein. [BESTÄTIGT-DOKU]

### 2.6 Ungültige Benutzernamen (Fehlerbehandlung)

| Fall | Antwort | Quelle |
|---|---|---|
| Nicht existierender Nutzer | `404` mit JSON `{"code":0,"message":"User \"…\" not found."}` (Profil **und** Archivliste) | [BESTÄTIGT-DOKU] [BESTÄTIGT-TEST] |
| Großschreibung, z. B. `ERIK` | `301` mit `location: …/player/erik` → **Benutzernamen vor dem Abruf in Kleinbuchstaben umwandeln** | [BESTÄTIGT-TEST]; 301-Semantik [BESTÄTIGT-DOKU] |
| Daten dauerhaft weg | `410` → URL nie wieder abfragen | [BESTÄTIGT-DOKU] |
| Rate Limit | `429` | [BESTÄTIGT-DOKU] |
| Gesperrtes/geschlossenes Konto | Profil-`status` = `closed` bzw. `closed:fair_play_violations` | [BESTÄTIGT-DOKU]; ob dann noch Archive kommen: [UNSICHER] |
| Umbenannter Account | Über `player_id` erkennbar (unveränderlich, laut Doku aber „future availability … not guaranteed“) | [BESTÄTIGT-DOKU] |

Fehlermeldungen kommen immer auf **Englisch**. [BESTÄTIGT-DOKU]

### 2.7 Authentifizierung

Für die genannten Endpunkte ist **keine** Authentifizierung nötig, und es gibt keinen API-Key. [BESTÄTIGT-DOKU] [BESTÄTIGT-TEST]

### 2.8 Nutzungsbedingungen (wichtig)

- „You may use our API, **including for commercial purposes**, as long as you do not abuse/spam our users, disrupt/harm our service, or copy our features or IP. You must also **clearly state that your product and/or service is not affiliated with Chess.com**.“ [BESTÄTIGT-DOKU] – [Help Center](https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it)
- **Geschütztes IP von Chess.com** (nicht kopieren): Brett-Farbpaletten, Figurendesigns, Soundeffekte, **Symbole für Zugklassifikationen („move classification glyphs“)**, **Funktionsnamen (z. B. „Game Review“)**, UI/UX/Design. Bei Zweifeln: `legal@chess.com`. [BESTÄTIGT-DOKU] – [Help Center](https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it), [PubAPI-Doku](https://www.chess.com/news/view/published-data-api)
  → **Direkt relevant für CH-009 (Zugklassifikationen):** Eigene Symbole, Farben und Bezeichnungen müssen sich klar von Chess.com unterscheiden.
- Die [Chess.com User Agreement](https://www.chess.com/legal/user-agreement) („Last updated: March 25, 2026“), Abschnitt 4.D „Artificial Intelligence Restrictions“, verbietet den Einsatz automatisierter oder KI-Werkzeuge zum Zugriff auf Inhalte „for the purpose of developing training, or improving an AI model, machine-learning system, dataset, or competitive product or service“. Ausdrücklich genannt sind u. a. „develop or enhance chess engines, training models, **educational tools**, or game databases“ sowie Produkte, die mit Chess.com konkurrieren. [BESTÄTIGT-DOKU]
  → Wie diese Klausel auf ein Analyse- und Trainingstool mit KI-Erklärungen anzuwenden ist, das die offizielle PubAPI nutzt, ist **nicht eindeutig**. Die PubAPI-Seite erlaubt die kommerzielle Nutzung, die User Agreement schränkt KI-bezogene Nutzung ein. [UNSICHER] → **Offene rechtliche Frage, vor dem Livegang schriftlich bei Chess.com (legal@chess.com) klären.** Keine Rechtsberatung durch Perplexity.
  → Partiedaten von Chess.com dürfen auf keinen Fall zum Training oder Fine-Tuning von KI-Modellen oder für eine eigene Partiedatenbank verwendet werden. [EMPFEHLUNG, abgeleitet aus dem Wortlaut]

### 2.9 Mögliche technische Probleme

- Viele Requests bei aktiven Spielern: ein Request pro Monat, bei 15 Jahren Historie also rund 180 Requests (seriell). [BESTÄTIGT-TEST, Archivliste]
- Große Monatsantworten (Test: 2,5 MB für 587 Partien). Bei Velo-Backends kann das mit dem 14-s-Limit kollidieren. [BESTÄTIGT-TEST]; Auswirkung auf Velo: [ANNAHME]
- Varianten (`rules` ≠ `chess`) und Chess960 (`initial_setup`) müssen vor der Stockfish-Analyse gefiltert oder gesondert behandelt werden. [BESTÄTIGT-DOKU]
- Unterschiedliches Ergebnisvokabular (`result`-Codes, siehe Abschnitt „Game results codes“ der Doku). Am besten auf eigene interne Werte abbilden. [EMPFEHLUNG]
- Browser können den `User-Agent`-Header nicht frei setzen. Die empfohlene Kontakt-Kennung funktioniert also nur serverseitig. [ANNAHME, Browser-Standardverhalten]

---

## 3. Lichess API

**Primärquelle:** [Lichess API Reference](https://lichess.org/api). Die Quelle der Doku ist die OpenAPI-Spezifikation im Repository [lichess-org/api](https://github.com/lichess-org/api/blob/master/doc/specs/lichess-api.yaml) (Version **2.0.192**, letzter Commit 28.12.2026).
Endpunkt-Spezifikation: [`tags/games/api-games-user-username.yaml`](https://github.com/lichess-org/api/blob/master/doc/specs/tags/games/api-games-user-username.yaml)

### 3.1 Relevante Endpunkte

| Zweck | Endpunkt | Quelle |
|---|---|---|
| **Alle Partien eines Nutzers exportieren** | `GET https://lichess.org/api/games/user/{username}` | [BESTÄTIGT-DOKU] |
| Benutzername prüfen / öffentliches Profil | `GET https://lichess.org/api/user/{username}` (liefert u. a. `id`, `username`, `createdAt`, `disabled` bei geschlossenem Konto, `tosViolation`) | [BESTÄTIGT-DOKU] – [User.yaml](https://github.com/lichess-org/api/blob/master/doc/specs/schemas/User.yaml) |
| Einzelne Partie | `GET https://lichess.org/game/export/{gameId}` | [BESTÄTIGT-DOKU] |
| Bis zu 300 Partien per ID | `POST https://lichess.org/api/games/export/_ids` (IDs kommagetrennt im Body) | [BESTÄTIGT-DOKU] |

### 3.2 Parameter von `GET /api/games/user/{username}`

Alle [BESTÄTIGT-DOKU] laut [Spezifikation](https://github.com/lichess-org/api/blob/master/doc/specs/tags/games/api-games-user-username.yaml):

| Parameter | Typ / Default | Bedeutung |
|---|---|---|
| `since` | Integer (ms), min. `1356998400070` | Partien seit Zeitpunkt; Default: Kontoerstellung |
| `until` | Integer (ms) | Partien bis Zeitpunkt; Default: jetzt |
| `max` | Integer ≥ 1 | Maximale Anzahl; leer = alle |
| `vs` | String | Nur gegen diesen Gegner |
| `rated` | Boolean | Nur gewertet / ungewertet |
| `perfType` | Komma-Liste | `ultraBullet, bullet, blitz, rapid, classical, correspondence, chess960, crazyhouse, antichess, atomic, horde, kingOfTheHill, racingKings, threeCheck` |
| `color` | `white`/`black` | Nur mit dieser Farbe |
| `analysed` | Boolean | Nur mit bzw. ohne Lichess-Computeranalyse |
| `moves` | Default `true` | Züge mitliefern |
| `pgnInJson` | Default `false` | Volle PGN im Feld `pgn` (nur bei NDJSON) |
| `tags` | Default `true` | PGN-Tags |
| `clocks` | Default `false` | Uhrzeiten (PGN `%clk` oder JSON `clocks` in Zentisekunden) |
| `evals` | Default `false` | Lichess-Bewertungen, falls vorhanden |
| `accuracy` | Default `false` | Genauigkeit in Prozent (nur JSON) |
| `opening` | Default `false` | Eröffnungsname |
| `division` | Default `false` | Ply für Beginn von Mittel- und Endspiel (nur JSON) |
| `ongoing` | Default `false` | Laufende Partien (verzögert) |
| `finished` | Default `true` | Beendete Partien |
| `literate` | Default `false` | Textanmerkungen in der PGN |
| `lastFen` | Default `false` | Endstellung (nur NDJSON) |
| `withBookmarked` | Default `false` | Bookmark-Flag (nur mit Login) |
| `sort` | `dateDesc` (Default) / `dateAsc` | Sortierung |

Formatwahl über den `Accept`-Header: `application/x-chess-pgn` (Default) oder `application/x-ndjson`. [BESTÄTIGT-DOKU] [BESTÄTIGT-TEST]

### 3.3 Partiedaten (NDJSON)

Felder laut [GameJson.yaml](https://github.com/lichess-org/api/blob/master/doc/specs/schemas/GameJson.yaml): `id`, `rated`, `variant`, `speed`, `perf`, `createdAt`, `lastMoveAt`, `status`, `source`, `players` (mit `user`, `rating`, `ratingDiff`, ggf. `analysis`), `initialFen`, `winner`, `abortedBy`, `opening`, `moves` (SAN, leerzeichengetrennt), `pgn`, `daysPerTurn`, `analysis`, `arenaTour`, `swissTour`, `clocks`. [BESTÄTIGT-DOKU]
Der Live-Test mit `pgnInJson`, `clocks`, `opening` und `accuracy` lieferte genau diese Struktur, z. B. `"opening":{"eco":"B30","name":"Sicilian Defense: Old Sicilian","ply":4}`. [BESTÄTIGT-TEST]
Zeitangaben sind in **Millisekunden**, bei Chess.com dagegen in Sekunden. [BESTÄTIGT-DOKU]

### 3.4 Ältere Partien

Ohne `since` liefert der Endpunkt **alle Partien seit Kontoerstellung**. Laut Doku hat z. B. `german11` über 500.000 Partien. Lichess empfiehlt deshalb, die Antwort zu streamen. [BESTÄTIGT-DOKU]

### 3.5 Rate Limits

- „Only make **one request at a time**.“ Bei `429` reicht meist eine Minute Wartezeit, manche Limits brauchen länger. [BESTÄTIGT-DOKU] – [Lichess API](https://lichess.org/api)
- Gedrosselter Stream bei diesem Endpunkt: **anonym 25 Partien/s**, mit OAuth 30 Partien/s, eigene Partien mit OAuth 60 Partien/s. Die tatsächliche Rate kann niedriger sein. [BESTÄTIGT-DOKU]
- **`User-Agent` ist Pflicht** (Website-URL, App-Name oder Kontakt-E-Mail). Ohne ihn drohen Ablehnung oder Drosselung. [BESTÄTIGT-DOKU]
- Beobachtung im Test: `GET /api/user/{username}` antwortete aus der Recherche-Sandbox mehrfach mit `429`, während `/api/games/user/…` funktionierte. Wahrscheinlich ist die IP-Adresse geteilt. Man sollte damit rechnen, dass Lichess strenge IP-basierte Limits hat, die je nach Endpunkt unterschiedlich greifen. [UNSICHER]

### 3.6 Authentifizierung, öffentliche und private Daten

- Der Export öffentlicher Partien funktioniert **ohne Authentifizierung** (OAuth2 ist optional). [BESTÄTIGT-DOKU] [BESTÄTIGT-TEST]
- Optional gibt es Personal Access Tokens und OAuth2 PKCE („Login with Lichess“; Tokens etwa ein Jahr gültig, keine Refresh-Tokens). Tokens nie im Frontend oder Repository speichern. [BESTÄTIGT-DOKU]
- Mit Login stehen nur Zusatzfunktionen bereit, z. B. höhere Stream-Rate, Bookmarks (`withBookmarked`) und importierte Partien (`/api/games/export/imports`). Für die Produktentscheidung (nur Benutzername) ist **kein** Login nötig. [BESTÄTIGT-DOKU]
- Ob ein **serverseitiges App-Token** von Chesslytics für fremde Nutzer verwendet werden darf, um die höhere Rate zu bekommen, ist nicht dokumentiert. [UNSICHER] → Nicht ohne Rückfrage bei Lichess nutzen.

### 3.7 Exportformate

PGN (`application/x-chess-pgn`) und NDJSON (`application/x-ndjson`). Mit `pgnInJson=true` enthält das NDJSON beides. [BESTÄTIGT-DOKU]

### 3.8 Ungültige Benutzernamen

- `GET /api/games/user/{nichtexistent}` → **`404`** (HTML-Body, kein JSON). [BESTÄTIGT-TEST]
- Im OpenAPI-Spec ist für beide Endpunkte nur `200` beschrieben. Das 404-Verhalten ist also **nicht dokumentiert**. [UNSICHER] → Nur auf den Statuscode prüfen, nicht auf den Body.
- Geschlossene Konten erkennt man im Profil an `disabled: true`, ToS-Verstöße an `tosViolation: true`. [BESTÄTIGT-DOKU]

### 3.9 Nutzungsbedingungen

- Laut [Lichess Terms of Service](https://lichess.org/terms-of-service): „You can use our services for your own **personal or commercial use**, such as in your own applications, projects, research, or products.“ Zu den Services zählt ausdrücklich „API access“. [BESTÄTIGT-DOKU]
- „All use of our services are subject to reasonable caps, limits, restrictions … purely determined at Lichess' discretion.“ API-Missbrauch ist verboten, und Lichess kann den Zugang jederzeit entziehen. [BESTÄTIGT-DOKU]
- Fair Play: Engine-Hilfe während **laufender** Partien ist verboten. [BESTÄTIGT-DOKU] – [Fair Play](https://lichess.org/page/fair-play) → Chesslytics sollte nur **beendete** Partien analysieren (`ongoing=false`, also Default). [EMPFEHLUNG]

### 3.10 Mögliche technische Probleme

- Lange Streams, die abbrechen können: Fortsetzung über `until`/`since` und den letzten empfangenen Zeitstempel. [EMPFEHLUNG]
- Ob sich `since`/`until` auf `createdAt` oder `lastMoveAt` bezieht, beschreibt die Doku nur als „played since“. [UNSICHER] → Für Deduplizierung immer die Partie-`id` verwenden, nicht den Zeitstempel.
- Varianten und `initialFen` (Chess960, From Position) vor der Analyse filtern. [EMPFEHLUNG]
- Strenge Begrenzung auf eine gleichzeitige Anfrage: Bei vielen Nutzern zugleich braucht es eine **globale Warteschlange pro Server-IP**. [EMPFEHLUNG]

---

## 4. Vergleich beider Plattformen

| Kriterium | Chess.com | Lichess |
|---|---|---|
| Import über Benutzername | Ja, `archives` + Monats-Endpunkt [BESTÄTIGT-DOKU] | Ja, ein Endpunkt `/api/games/user/{username}` [BESTÄTIGT-DOKU] |
| Abruf älterer Partien | Ja, vollständig, **monatsweise** (1 Request/Monat) | Ja, vollständig, als **ein Stream** mit `since`/`until`/`max` |
| Filter | Nur Monat bzw. Zeitkontrolle (Live-Archiv); Rest clientseitig | Umfangreich: Zeitraum, Anzahl, Tempo/Variante, gewertet, Farbe, Gegner, Sortierung |
| Verfügbare Metadaten | Spieler, Ratings nach der Partie, Ergebnis, Zeitkontrolle, `time_class`, `rules`, ECO-URL, Endstellung, Accuracies (falls berechnet), Uhrzeiten in PGN | Spieler, Rating + Rating-Diff, Status, Gewinner, Tempo/Variante, Eröffnung (ECO + Name), Uhrzeiten, Lichess-Analyse/Accuracy (falls vorhanden), Mittel-/Endspiel-Grenze |
| Eindeutige Partie-ID | `url` bzw. `uuid` (`uuid` im Monatsarchiv nur beobachtet) | `id` (8 Zeichen) |
| Zeitformat | Sekunden | Millisekunden |
| Authentifizierung | Keine | Keine (OAuth optional) |
| Rate Limits | Seriell unbegrenzt, parallel → `429` | 1 Anfrage gleichzeitig; Stream 25 Partien/s anonym; `429` → ≥ 1 Min. warten |
| User-Agent | Empfohlen (mit Kontakt) | **Pflicht** |
| Exportformate | JSON (mit PGN je Partie), Multi-PGN pro Monat | PGN, NDJSON (optional mit PGN) |
| Caching | ETag / Last-Modified → `304` | Nicht dokumentiert |
| Datenaktualität | Verzögert (Doku: 12 h / 24 h widersprüchlich) | Beendete Partien direkt verfügbar |
| Ungültiger Name | `404` + JSON-Fehlertext; Großschreibung → `301` | `404` (HTML, nicht spezifiziert) |
| CORS (Browser-Abruf) | `Access-Control-Allow-Origin: *` [BESTÄTIGT-TEST] | `Access-Control-Allow-Origin: *` [BESTÄTIGT-DOKU/TEST] |
| Nutzungsbedingungen | Kommerziell erlaubt mit Auflagen (IP, Hinweis auf fehlende Verbindung, KI-Klausel unklar) | Persönlich und kommerziell erlaubt; Limits nach Ermessen |
| Technische Einschränkungen | Viele Requests bei langer Historie; große Monatsantworten; v2-Datenverzögerung | Lange Streams; strenge IP-Limits; undokumentierte Fehlerbodies |

**Bewertung [EMPFEHLUNG]:**
- **Einfacher anzubinden:** **Lichess**. Ein Endpunkt, serverseitige Filter, inkrementeller Abruf per `since` und klare Formate.
- **Zuverlässiger im Datenabruf:** Beide sind solide. Chess.com ist bei serieller Nutzung sehr tolerant und unterstützt sauberes Caching (`304`). Lichess ist strenger gedrosselt, liefert dafür aber aktuellere Daten.
- **Rechtlich klarer:** **Lichess**. Bei Chess.com sind IP- und KI-Klauseln vor dem Livegang zu klären.
- Reihenfolge der Umsetzung (Vorschlag, Entscheidung bei ChatGPT): beide parallel möglich, Lichess als Referenzimplementierung zuerst.

---

## 5. Empfohlene technische Importarchitektur

> Alles in diesem Abschnitt ist **[EMPFEHLUNG]**, sofern nicht anders gekennzeichnet. Architekturentscheidungen trifft ChatGPT bzw. der Projektverantwortliche und dokumentiert sie in `DECISIONS.md`.

### 5.1 Ablauf (entsprechend der Vorgabe)

```
[1] Nutzer öffnet Chesslytics
[2] Wählt Plattform: chesscom | lichess
[3] Gibt Benutzernamen ein
[4] Validierung
      - Eingabe trimmen, Format prüfen
      - chesscom: lowercase → GET /pub/player/{u}       → 404 = "nicht gefunden"; status=closed* = Hinweis
      - lichess:  GET /api/user/{u}                       → 404 = "nicht gefunden"; disabled/tosViolation = Hinweis
[5] Abruf
      - chesscom: GET …/games/archives → Monate (neueste zuerst) seriell → GET …/games/{YYYY}/{MM}
      - lichess:  GET /api/games/user/{u}?max=N&finished=true&pgnInJson=true&clocks=true&opening=true
                   Accept: application/x-ndjson  (streamen, Zeile für Zeile)
[6] Normalisierung in ein internes Partie-Modell (siehe 5.3)
[7] Vorbereitung für Stockfish: Variante = Standard, PGN mit vorhandener Lib (z. B. chess.js) parsen, Zugliste + FENs
[8] Analyse (Stockfish) → Speicherung der Ergebnisse → Anzeige
```

### 5.2 Benötigte Komponenten

| Komponente | Aufgabe |
|---|---|
| Frontend (Wix-Seite) | Plattformauswahl, Eingabe, Fortschrittsanzeige, Fehlermeldungen |
| Import-Service | Validierung, Abruf, Throttling/Queue, Retry/Backoff, Normalisierung |
| Partiespeicher | Partien + Importstatus pro Nutzer/Plattform |
| Analyse-Komponente | Stockfish (aktuell im Browser via WASM laut Prototyp) |
| Job-/Queue-Mechanismus | Nur nötig bei serverseitigem Massenimport |

### 5.3 Internes Partie-Modell (Vorschlag)

`source` (`chesscom` / `lichess`), `sourceGameId` (Lichess `id`; Chess.com: Partie-`url` als stabiler Schlüssel, optional `uuid`), `playerUsername`, `playerColor`, `opponentUsername`, `result` (eigene Werte), `rated`, `speed`/`timeClass`, `timeControl`, `variant`, `initialFen`, `endedAt` (UTC, einheitlich ms), `ratingWhite/Black`, `opening` (soweit vorhanden), `pgn` (Original), `importedAt`, `analysisStatus`.

### 5.4 Große Partiemengen effizient abrufen

- **Standardimport begrenzen**, z. B. die letzten 50–200 Partien. Den vollständigen Verlauf nur auf Wunsch und im Hintergrund laden.
- **Chess.com:** Archivliste von hinten (neueste Monate) seriell abarbeiten, bis die Zielzahl erreicht ist. `ETag`/`Last-Modified` pro Monats-URL speichern und bei erneutem Import `If-None-Match` senden. Vergangene Monate ändern sich praktisch nicht mehr, nur der laufende Monat muss erneut geladen werden.
- **Lichess:** NDJSON streamen, `max` nutzen und für Folgeimporte `since` = letzter bekannter Zeitstempel. Bei Abbruch mit `until` fortsetzen.
- `Accept-Encoding: gzip` immer senden.
- Nie parallel gegen dieselbe Plattform abfragen. Eine Warteschlange pro Plattform.

### 5.5 Doppelte Importe vermeiden

- **Eindeutiger Schlüssel** `(source, sourceGameId)` mit Unique-Constraint bzw. Upsert.
- Pro Nutzer und Plattform einen **Sync-Zustand** speichern: letzter importierter Zeitstempel und bei Chess.com die ETags je Monat.
- Laufende Importe pro `(source, username)` sperren, damit kein Doppelklick zwei Importe gleichzeitig startet.

### 5.6 API-Ausfälle und Fehler

| Situation | Behandlung |
|---|---|
| `404` | „Benutzer nicht gefunden“, kein Retry |
| Chess.com `301` | Der umgeleiteten URL folgen bzw. Namen klein schreiben |
| Chess.com `410` | Nie wieder abfragen |
| `429` | Chess.com: kurz warten, seriell weiter. Lichess: **≥ 60 s** warten, danach langsamer. Exponentielles Backoff mit Obergrenze |
| `5xx` / Timeout / Netzwerk | Begrenzte Retries mit Backoff, danach verständliche Meldung; bereits importierte Partien behalten |
| Konto geschlossen | Hinweis anzeigen, kein Import |
| Abgebrochener Stream (Lichess) | Ab dem letzten Zeitstempel fortsetzen |

Eigene Fehlermeldungen auf Deutsch anzeigen. Die APIs liefern englische bzw. HTML-Bodies.

---

## 6. Wix/Velo-Kompatibilität

### 6.1 Bestätigte Fakten

| Fakt | Quelle |
|---|---|
| Velo-Backend kann externe HTTPS-APIs per `fetch()` aus `wix-fetch` aufrufen. Bei CORS-Problemen empfiehlt Wix, den Aufruf ins Backend zu verlagern | [Velo – fetch](https://dev.wix.com/docs/velo/apis/wix-fetch/fetch) [BESTÄTIGT-DOKU] |
| Web-Module, HTTP-Funktionen und Router-Hooks dürfen **maximal 14 Sekunden** laufen, sonst kommt `504`. Das gilt für alle Pläne und lässt sich **nicht** erhöhen | [Wix Help – Backend Quotas](https://support.wix.com/en/article/velo-about-backend-quotas), [Compute Features](https://dev.wix.com/docs/develop-websites/articles/coding-with-velo/limits-and-optimization/compute-features) [BESTÄTIGT-DOKU] |
| Free-Site: 60 Backend-Requests/Min, 1 Micro-Container (1 vCPU, 400 MB RAM), **1.000 Collection-Items**, 60 Schreibzugriffe/Min, 5 s Timeout pro Datenanfrage | [Using Velo with a Free Wix Site](https://dev.wix.com/docs/develop-websites/articles/coding-with-velo/premium-plans/using-velo-with-a-free-wix-site) [BESTÄTIGT-DOKU] |
| Premium-Limits hängen vom Plan ab. Pläne vor Sept. 2023 haben Legacy-Limits | [About Premium Plans](https://dev.wix.com/docs/develop-websites/articles/coding-with-velo/premium-plans/about-premium-plans.md) [BESTÄTIGT-DOKU] |
| Scheduled Jobs: max. 20, mindestens stündlich (Elite: 30 Jobs, alle 5 Min.) | [Scheduling Recurring Jobs](https://dev.wix.com/docs/develop-websites/articles/workspace-tools/developer-tools/recurring-jobs/about-scheduling-recurring-jobs) [BESTÄTIGT-DOKU] |
| Externe Datenbanken lassen sich anbinden und zählen nicht zum Item-Limit | [Data Features](https://dev.wix.com/docs/develop-websites/articles/coding-with-velo/limits-and-optimization/data-features.md) [BESTÄTIGT-DOKU] |

### 6.2 Bewertung

- **Kleiner Import über Velo (z. B. die letzten 50 Partien): machbar.** Ein Chess.com-Monat pro Backend-Aufruf oder Lichess mit `max` in Blöcken. Bei 25 Partien/s schafft ein 14-s-Aufruf rechnerisch höchstens etwa 300 Lichess-Partien, in der Praxis weniger. [ANNAHME, rechnerisch abgeleitet]
- **Vollständiger Historienimport über Velo: problematisch.** Das 14-s-Limit erzwingt viele kleine, vom Frontend gesteuerte Aufrufe. Hinzu kommen die Datenlimits (Free: 1.000 Items gesamt), und eine globale Rate-Limit-Warteschlange ist in Velo schwer umzusetzen. [EMPFEHLUNG]
- **Option A – Browser-seitiger Abruf** (wie im bestehenden Prototyp): technisch funktionsfähig, weil beide APIs CORS erlauben [BESTÄTIGT-TEST]. Die Rate-Limits verteilen sich auf die IPs der Nutzer. Aber: Den **`User-Agent` kann der Browser nicht setzen**, obwohl Lichess ihn als Pflicht nennt. Ob Lichess Browser-Anfragen trotzdem akzeptiert, ist nicht dokumentiert, die CORS-Freigabe spricht aber dafür. [UNSICHER]
- **Option B – Velo-Backend für kleine Importe**, Persistenz in Wix-Collections oder einer externen DB. [EMPFEHLUNG für MVP]
- **Option C – Separater Backend-Dienst** (z. B. Node.js-Service mit Queue und Datenbank), Wix nur als Frontend. Sinnvoll für Hintergrund-Sync, große Historien und zentrale Rate-Limit-Kontrolle. [EMPFEHLUNG ab größeren Mengen]
- **Entscheidung offen:** Option A, B oder C muss ChatGPT festlegen (CH-003/CH-004) und in `DECISIONS.md` festhalten.

---

## 7. Datenschutz und Einschränkungen

> Keine Rechtsberatung. Die rechtliche Prüfung (DSGVO, ToS) muss der Projektverantwortliche veranlassen.

- **Personenbezug:** Benutzernamen, Ratings und Partien sind öffentlich, aber personenbezogene Daten im Sinne der DSGVO, auch die der **Gegner**, die in jeder Partie stehen. [ANNAHME, rechtlich zu prüfen]
- **Datenminimierung [EMPFEHLUNG]:** nur speichern, was für Analyse und Fortschritt nötig ist (PGN, Metadaten). Keine Profildaten wie Name, Ort oder Avatar ohne Bedarf.
- **Speicherdauer und Löschung [EMPFEHLUNG]:** Löschfunktion pro Nutzer (Partien und Analysen), festgelegte Aufbewahrungsfrist, und keine Aktualisierung mehr, wenn ein Konto als `closed`/`disabled` gemeldet wird.
- **Transparenz [EMPFEHLUNG]:** In der Datenschutzerklärung Quelle (Chess.com/Lichess), Zweck, Speicherort (Wix bzw. externer Dienst) und Speicherdauer nennen.
- **KI-Erklärungen:** Wenn Partiedaten an einen externen KI-Anbieter gehen, muss das in der Datenschutzerklärung stehen. Bei Chess.com ist die KI-Klausel (Abschnitt 2.8) zu klären. [UNSICHER]
- **Fremde Benutzernamen:** Die Produktentscheidung erlaubt die Eingabe jedes Benutzernamens, technisch lässt sich also jeder öffentliche Account importieren. Ob nur der eigene Account importiert werden soll, ist eine **Produktfrage** (siehe offene Fragen). Perplexity ändert hier nichts.
- **Hinweis auf fehlende Verbindung zu Chess.com** muss sichtbar sein (Pflicht laut Chess.com). [BESTÄTIGT-DOKU]
- **Keine Zugangsdaten im Repo:** Falls Lichess-Tokens genutzt werden, nur serverseitig in einem Secret Store (z. B. Wix Secrets Manager). [BESTÄTIGT-DOKU, Lichess Token Security]

---

## 8. Risiken und offene Fragen

### 8.1 Offene Fragen (Entscheidung durch ChatGPT bzw. Projektverantwortlichen)

1. **Architektur:** Browser-Abruf (A), Velo-Backend (B) oder separater Dienst (C)? Wo laufen Stockfish-Analysen dauerhaft (Browser wie im Prototyp oder Server)?
2. **Speicherort:** Wix-Collections (Plan-Limits) oder externe Datenbank?
3. **Importumfang:** Wie viele Partien standardmäßig? Ist der vollständige Verlauf optional?
4. **Eigener oder beliebiger Account:** Darf ein Nutzer jeden Benutzernamen importieren?
5. **Welche Partien:** Nur Standard-Schach oder auch Varianten/Chess960? Nur gewertete Partien? Welche Tempi (Bullet ja/nein)?
6. **Chess.com Legal:** Schriftliche Klärung mit `legal@chess.com` zu kommerzieller Nutzung mit KI-Erklärungen, Bewertungssymbolen und Feature-Namen.

### 8.2 Risiken

| Risiko | Wahrscheinlichkeit / Auswirkung | Gegenmaßnahme [EMPFEHLUNG] |
|---|---|---|
| Lichess `429` bei vielen gleichzeitigen Nutzern über eine Server-IP | Mittel / hoch | Globale Queue, Backoff ≥ 60 s, `User-Agent` mit Kontakt |
| Chess.com-Blockade bei parallelem Abruf | Niedrig bei seriellem Abruf / hoch | Strikt seriell, `User-Agent` mit Kontakt |
| Velo 14-s-Timeout bei großen Importen | Hoch / mittel | Chunking oder separater Dienst |
| Wix-Datenlimit überschritten | Hoch auf Free-Plan / hoch | Planwahl oder externe DB |
| Konflikt mit Chess.com IP/KI-Klauseln | Unklar / hoch | Rechtliche Klärung vor dem Livegang |
| Undokumentiertes Fehlerverhalten (Lichess 404 als HTML) | Mittel / niedrig | Nur Statuscodes auswerten |
| API-Änderungen | Mittel / mittel | Integrationstests gegen Live-API, Lichess-Changelog beobachten |
| Veraltete Chess.com-Daten (Cache, v2-Nutzer) | Mittel / niedrig | Hinweis im UI |

### 8.3 Nicht überprüfte Annahmen

- Browser-Anfragen ohne eigenen `User-Agent` werden von Lichess dauerhaft akzeptiert.
- Archive geschlossener Chess.com-Konten sind (nicht) abrufbar.
- Bezug von Lichess `since`/`until` (`createdAt` oder `lastMoveAt`).
- Stabilität der undokumentierten Chess.com-Felder `uuid`, `tcn`, `rated`, `time_class` im Monatsarchiv (`rated`/`time_class` sind nur für andere Endpunkte dokumentiert).
- Genaue Premium-Limits von Wix für den gewählten Plan (nicht geprüft, planabhängig).

---

## 9. Konkrete Empfehlungen für Claude

1. **Eine Adapter-Schnittstelle pro Plattform** (`validateUser`, `listGames`/`streamGames`) und ein gemeinsames internes Partie-Modell (Abschnitt 5.3). Zeiten in UTC-Millisekunden vereinheitlichen.
2. **Chess.com**
   - Benutzernamen vor dem Request `trim()` + `toLowerCase()` + `encodeURIComponent()`.
   - Erst `/pub/player/{u}` (404 → Fehler, `status` prüfen), dann `/games/archives`, dann die Monate **seriell** von neu nach alt bis zur Zielzahl.
   - ETag/Last-Modified je Monats-URL speichern. `301` folgen, `410` nie wiederholen.
   - Filter: `rules === "chess"`. Optional `rated`/`time_class` (nur beobachtet).
   - Schlüssel: Partie-`url`.
3. **Lichess**
   - Immer einen `User-Agent` mit Kontakt setzen (serverseitig).
   - `GET /api/games/user/{u}` mit `Accept: application/x-ndjson`, `max`, `pgnInJson=true`, `clocks=true`, `opening=true`, `finished=true`. Ggf. `perfType` nach Produktentscheidung.
   - NDJSON zeilenweise streamen. Nie mehr als eine Anfrage gleichzeitig. Bei `429` mindestens 60 s Pause.
   - Folgeimporte mit `since`. Schlüssel: `id`.
4. **Deduplizierung:** Unique `(source, sourceGameId)`, Upsert, Import-Lock pro `(source, username)`.
5. **Nur beendete Partien analysieren.** Varianten und `initialFen` ≠ Standard ausfiltern bzw. markieren.
6. **PGN aus der API intern parsen** (der Prototyp nutzt chess.js). **Keinen** PGN-Upload und **kein** Dateiformular bauen (verbindliche Produktentscheidung).
7. **Fehlerzustände** wie in Abschnitt 5.6 behandeln, mit deutschen UI-Meldungen. Keine Fehler verschleiern.
8. **Kein Chess.com-Branding:** Keine Chess.com-Symbole, Farben oder Namen wie „Game Review“ für Klassifikationen verwenden. Ein sichtbarer Hinweis, dass Chesslytics nicht mit Chess.com verbunden ist, ist Pflicht.
9. **Tests (CH-011):** gültiger Name, unbekannter Name (404), Großschreibung (Chess.com 301), leerer Monat, Konto ohne Partien, `429`-Simulation, abgebrochener Stream, Chess960-Partie, Doppelimport.
10. **Bevor Code entsteht:** Architektur (Abschnitt 6.2, Optionen A/B/C) muss in `DECISIONS.md` freigegeben sein.

---

## 10. Quellenverzeichnis

| # | Quelle | Stand | Inhalt |
|---|---|---|---|
| 1 | [Chess.com – Published-Data API](https://www.chess.com/news/view/published-data-api) | Updated 22.04.2026 | Endpunkte, Datenformate, Rate Limits, HTTP-Codes, Caching |
| 2 | [Chess.com Help Center – What is the PubAPI](https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it) | 27.10.2026 | Nutzungsbedingungen API, IP, User-Agent |
| 3 | [Chess.com User Agreement](https://www.chess.com/legal/user-agreement) | Last updated 25.03.2026 | Abschnitt 4.C/4.D (Automatisierung, KI) |
| 4 | [Lichess API Reference](https://lichess.org/api) | laufend | Authentifizierung, Rate Limits, User-Agent |
| 5 | [lichess-org/api – OpenAPI Spec](https://github.com/lichess-org/api/blob/master/doc/specs/lichess-api.yaml) | v2.0.192, Commit 28.12.2026 | Maschinenlesbare Doku |
| 6 | [Lichess – Export games of a user (Spec)](https://github.com/lichess-org/api/blob/master/doc/specs/tags/games/api-games-user-username.yaml) | Commit 28.12.2026 | Parameter, Drosselung |
| 7 | [Lichess – GameJson-Schema](https://github.com/lichess-org/api/blob/master/doc/specs/schemas/GameJson.yaml) / [User-Schema](https://github.com/lichess-org/api/blob/master/doc/specs/schemas/User.yaml) | Commit 28.12.2026 | Datenfelder |
| 8 | [Lichess Terms of Service](https://lichess.org/terms-of-service) | laufend | Nutzung der API |
| 9 | [Lichess Fair Play](https://lichess.org/page/fair-play) | laufend | Engine-Nutzung |
| 10 | [Wix Help – Velo Backend Quotas](https://support.wix.com/en/article/velo-about-backend-quotas) | 18.02.2025 | 14-s-Limit, RPM |
| 11 | [Wix Dev – Compute Features](https://dev.wix.com/docs/develop-websites/articles/coding-with-velo/limits-and-optimization/compute-features) | abgerufen 28.12.2026 | Timeouts, 429/504 |
| 12 | [Wix Dev – Using Velo with a Free Wix Site](https://dev.wix.com/docs/develop-websites/articles/coding-with-velo/premium-plans/using-velo-with-a-free-wix-site) | abgerufen 28.12.2026 | Free-Limits |
| 13 | [Wix Dev – Data Features](https://dev.wix.com/docs/develop-websites/articles/coding-with-velo/limits-and-optimization/data-features.md) | abgerufen 28.12.2026 | Speicherlimits, externe DB |
| 14 | [Wix Dev – Scheduling Recurring Jobs](https://dev.wix.com/docs/develop-websites/articles/workspace-tools/developer-tools/recurring-jobs/about-scheduling-recurring-jobs) | abgerufen 28.12.2026 | Jobs |
| 15 | [Velo – wix-fetch fetch()](https://dev.wix.com/docs/velo/apis/wix-fetch/fetch) | abgerufen 28.12.2026 | Externe HTTP-Aufrufe |
| 16 | Eigene Live-Tests per `curl` (api.chess.com, lichess.org) | 28.12.2026 | Statuscodes, Header, Felder (Stichprobe) |

---

## 11. Übergabe an Claude

- **Aufgaben-ID:** CH-001, CH-002 (Recherche) → Input für CH-005, CH-006, CH-007, CH-011
- **Bearbeitet von:** Perplexity
- **Geänderte Dateien:** `AI_TEAM/RESEARCH.md`
- **Umsetzung:** Keine Implementierung (Auftragsgrenze). Nur Recherche und Empfehlungen.
- **Tests und Ergebnisse:** Stichproben-`curl` gegen beide Live-APIs am 28.12.2026 (Abschnitte 2 und 3, Kennzeichnung [BESTÄTIGT-TEST]).
- **Offene Probleme:** Architekturwahl (A/B/C), Speicherort, Importumfang, Chess.com-Rechtsfragen, undokumentiertes Lichess-404-Verhalten.

**Kurzfassung für Claude:**
Beide Importe brauchen keine Authentifizierung. Chess.com: `player/{u}` → `games/archives` → Monate **seriell**, Benutzernamen kleinschreiben, ETags nutzen, Schlüssel = Partie-`url`. Lichess: ein NDJSON-Stream `GET /api/games/user/{u}` mit `max`/`since`, **Pflicht-User-Agent**, **eine Anfrage gleichzeitig**, bei `429` ≥ 60 s warten, Schlüssel = `id`. Beide Quellen auf ein internes Modell abbilden, nur beendete Standardpartien analysieren, per `(source, sourceGameId)` deduplizieren. Kein PGN-Upload. Keine Chess.com-Symbole oder -Namen. Velo hat ein hartes 14-s-Limit, deshalb große Importe in Blöcke teilen oder auslagern. Die endgültige Architektur wartet auf die Freigabe in `DECISIONS.md`.


---

## 12. Prüfung durch ChatGPT – Korrekturen und technische Einordnung

**Prüfdatum:** 28.12.2026  
**Prüfstatus:** Ergänzende Prüfung der Recherche; keine Rechtsberatung und keine Live-Freigabe.

### 12.1 Chess.com: KI-Nutzung ist ein Freigabeblocker

Die PubAPI-Dokumentation bzw. das Help Center beschreibt kommerzielle Nutzung unter bestimmten Bedingungen. Daneben enthält die Chess.com User Agreement in Abschnitt 4.D weitreichende Einschränkungen für automatisierte bzw. KI-gestützte Nutzung von Chess.com-Inhalten. Genannt werden unter anderem KI-Modelle, Trainingssysteme, Bildungswerkzeuge, Schachdatenbanken und konkurrierende Angebote.

**Einordnung für Chesslytics:** Ob und in welchem Umfang der geplante Abruf öffentlicher Partien für Engine-Analyse und KI-gestützte Erklärungen zulässig ist, lässt sich aus den Dokumenten nicht sicher abschließend ableiten. Die allgemeinere PubAPI-Erlaubnis darf nicht als automatische Freigabe für sämtliche KI-Funktionen verstanden werden.

**Folge:** Die Chess.com-Integration bleibt gesperrt, bis Chess.com die konkrete Nutzung schriftlich bestätigt oder eine entsprechende Genehmigung erteilt. Bis dahin keine produktive Chess.com-Anbindung und keine Verarbeitung von Chess.com-Partiedaten für Chesslytics. Eine Anfrage sollte den geplanten Ablauf präzise beschreiben: Abruf per Benutzername, Analyse mit Stockfish, Anzeige der Analyse und optionale KI-Erklärungen.  
Quellen: [Chess.com PubAPI Help Center](https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it), [Chess.com User Agreement, Abschnitt 4.D](https://www.chess.com/legal/user-agreement).

### 12.2 Lichess: keine feste Abrufrate voraussetzen

Die allgemeine Lichess-API-Dokumentation verlangt, dass nur eine Anfrage gleichzeitig ausgeführt wird. Nach einer 429-Antwort soll in der Regel mindestens eine Minute gewartet werden; Limits können je nach Endpunkt und Situation variieren.

Die in der Recherche genannten Werte wie 25 Partien pro Sekunde sollten nicht als garantierte oder dauerhaft verfügbare Rate in die Implementierung übernommen werden.

**Folge:** Serielle Abrufe, dynamische Drosselung, respektierte Antwort-Header und Backoff nach 429. Keine parallelen Importrequests für denselben Nutzer.

Quelle: [Lichess API-Dokumentation](https://lichess.org/api).

### 12.3 Lichess User-Agent und Browser

Die Lichess-API verlangt einen aussagekräftigen User-Agent. Das Verhalten beim Setzen dieses Headers aus Browser-JavaScript ist nicht in allen Browsern identisch und kann eingeschränkt sein. Die pauschale Aussage, Browser könnten den Header grundsätzlich nie setzen, ist zu weitgehend.

**Folge:** Für den geplanten Import wird ein serverseitiger API-Proxy bevorzugt. Er kann den vorgeschriebenen User-Agent zuverlässig setzen, Anfragen serialisieren und Rate Limits zentral behandeln.

### 12.4 Komprimierung

Ein Browser verhandelt HTTP-Komprimierung normalerweise selbst. Frontend-JavaScript sollte nicht versuchen, den browserkontrollierten Header Accept-Encoding manuell zu setzen.

**Folge:** Komprimierung dem HTTP-Client bzw. der Plattform überlassen. Sie ist keine manuelle Anforderung des Frontends.

### 12.5 Wix/Velo-Zeitlimits

Die recherchierten Wix/Velo-Grenzen sprechen gegen einen einzelnen Backend-Aufruf, der eine komplette, möglicherweise jahrelange Partiehistorie abruft und verarbeitet.

**Folge:** Imports müssen begrenzt, in Batches bzw. Streams verarbeitet und fortsetzbar sein. Die genaue Hosting- und Backend-Plattform ist damit noch nicht entschieden.

Quellen: [Wix Free Site Quotas](https://support.wix.com/en/article/wix-editor-understanding-free-site-quotas), [Wix Compute Features](https://dev.wix.com/docs/develop-websites/articles/coding-with-velo/limits-and-optimization/compute-features).

### 12.6 Prototyp-Status und Archivhistorie (aktualisiert 30.12.2026)

Die frühere Recherche verwies auf `codes/gamereview/chesslyt-analyse-gefixt.zip`. GitHub-Commit `24f3da77930c6300eefcba753cac5d8bdb65f5f4` (`Delete codes/gamereview/chesslyt-analyse-gefixt.zip`, 28.12.2026 14:49:57 UTC) entfernte dieses Archiv aus dem Repository. Ein erneuter Abruf des Pfads auf `main` und `research/ch-001-002-import-apis` liefert 404. Das Archiv ist außerdem in der aktuellen verbundenen Datei-/Library-Suche nicht auffindbar.

Auf `main` sind aktuell sechs Prototypdateien unter `features/game-analysis/prototype/` vorhanden: `index.html`, `chess.js`, `stockfish-18-lite-single.js`, `stockfish-18-lite-single.wasm`, `Copying.txt` und `chess-js-LICENSE.txt`. Das sind aktuell vorhandene Repository-Dateien; ohne das ursprüngliche ZIP kann daraus nicht bewiesen werden, dass sie byte-identisch oder vollständig mit dessen früherem Inhalt sind. Die historische Beschreibung des Browserimports ist daher nicht als aktuelle Laufzeitbestätigung zu verstehen. Browser-, Worker-, WASM- und UCI-Verhalten bleiben gesondert zu testen.

**Folge:** Für CH-013 darf der gelöschte ZIP-Inhalt nicht rekonstruiert oder erfunden werden. Der Audit muss die Archivlöschung und die tatsächlich verfügbaren aktuellen Dateien getrennt dokumentieren. Eine Prüfung der aktuellen Dateien ersetzt keine Prüfung des ursprünglichen ZIP-Archivs.

### 12.7 Zusammengefasste Konsequenzen — aktuelle Entscheidungsabgrenzung

Die folgenden Punkte aus der Recherche sind technische Empfehlungen bzw. historische Einschätzungen, keine Produktentscheidungen. Die bestätigte Decisions-Seite in Notion hat Vorrang:

- Lichess kann aufgrund des dokumentierten Exportendpunkts technisch einfacher anzubinden sein; daraus folgt **kein MVP- oder Produktprioritätsvorrang**.
- Lichess und Chess.com haben gleiche Produktpriorität. Beide Integrationen bleiben für Entwicklung und interne Tests erhalten.
- Für Chess.com bleibt die öffentliche Produktionsaktivierung bis zur Prüfung der aktuellen Bedingungen und schriftlicher Klärung/Autorisierung bei fortbestehender Unklarheit gesondert gated. Die interne Entwicklung wird dadurch nicht pauschal blockiert.
- Lichess-Import muss die dokumentierten User-Agent-, Serialisierungs-, Rate-Limit- und Backoff-Anforderungen erfüllen.
- Große Importe müssen begrenzt und fortsetzbar sein.
- Der konkrete Prototypstand ist anhand der tatsächlich verfügbaren Dateien zu prüfen; der gelöschte ZIP-Inhalt darf nicht als aktuell verfügbar vorausgesetzt werden.


---

## R-002 · Vergleichender Plattform-Audit: Lichess und Chess.com

| Feld | Inhalt |
|---|---|
| Bearbeitet von | Vergleichender Review-Bericht, vom Projektverantwortlichen zur Dokumentation freigegeben |
| Stand | 28.12.2026 |
| Status | Als Research Finding erfasst; offizielle Quellen und aktuelle Vertragslage vor Umsetzung erneut prüfen |
| Entscheidung | Lichess und Chess.com sind gleichwertige Produktziele; öffentliche Freigabe ist pro Plattform gate-driven |

### Kernergebnis

Der bereitgestellte Vergleich bewertet beide öffentlichen Importpfade als technisch machbar. Die wesentlichen Unterschiede liegen im Exportmodell und in der Klarheit der Nutzungsbedingungen:

- **Lichess:** gestreamter PGN-/NDJSON-Export mit Filtern; der Bericht bewertet die kommerzielle Nutzungsposition als klarer. Engineering-Schwerpunkte sind User-Agent, serielle Requests, Rate Limits, Streaming und Checkpointing.
- **Chess.com:** PubAPI mit Archivindex und Monatsarchiven; der Bericht beschreibt den technischen Abruf als machbar, weist aber auf mögliche Spannungen zwischen PubAPI-Hinweisen und User Agreement/Developer Agreement zu automatisiertem bzw. KI-bezogenem Zugriff hin. Schriftliche Klärung/Autorisierung bleibt vor dem Produktionseinsatz der geplanten Analyseverwendung erforderlich. Eine Erlaubnis ist nicht bestätigt.
- **Gemeinsame Architektur:** plattformspezifische Source-Adapter → kanonisches internes Spielformat → gemeinsame, plattformneutrale Stockfish-Analysepipeline.
- **Freigabereihenfolge:** nach Erfüllung der jeweiligen technischen, Zuverlässigkeits-, Datenschutz- und Permission-Gates. Das ist keine Lichess-first-Produktentscheidung.

### Wichtige Einschränkung

Dieser Eintrag dokumentiert den bereitgestellten Audit-Bericht und stellt weder eine unabhängige rechtliche Prüfung noch eine verbindliche Bestätigung sämtlicher API-Details dar. Rate-Limit-Werte, Cache-Zeiten, Datenfelder, Endpoint-Verhalten und Vertragsauslegung müssen vor der Implementierung anhand aktueller offizieller Quellen verifiziert werden. Keine Rechtsberatung.

Ausführlicher Bericht: `AI_TEAM/REVIEWS/COMPARATIVE-IMPORT-PLATFORM-AUDIT.md`.

### Offener Dokumentationspunkt

Das Repository weist CH-014 derzeit dem unabhängigen Prototyp-Review zu. In der jüngsten Projektkommunikation wurde CH-014 auch für den Plattformvergleich verwendet. Diese Aufgaben-ID-Kollision ist vor einer Statusänderung zu klären; die Reviews dürfen nicht stillschweigend zusammengelegt werden.
