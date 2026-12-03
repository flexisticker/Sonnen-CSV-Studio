# Sonnen-CSV-Studio – Projektgedächtnis

Kunde: Flexisticker (Michael), Kommunikation auf **Deutsch, Du-Form**. Gleicher Kunde wie Flex-Studio (`flexisticker/tassenanimierer`),
Arbeitsweise siehe dort: Pläne erst erklären, bei „leg los“ ohne Rückfragen bauen; am Ende kurz: was gebaut, wie bedienen, was offen;
Docker-Update in Unraid erwähnen. **Keine Zugangsdaten und keine echten Verbrauchsdaten ins Repo – das Repo ist öffentlich.**

**Regel (Kundenvorgabe 30.11.2026, gilt für alle Projekte): Sicherheits-Checkliste bei jeder Änderung mitdenken** – neue Routen/Funktionen
vor dem Ausliefern gegen diese 20 Punkte prüfen: Auth nicht nur in Middleware/Frontend (Pfad-Tricks), keine internen Dateien ausliefern
(.git, .env, data, .map), Datei-/Upload-Ordner nur mit Auth, Preise/Rollen/IDs nie vom Client übernehmen, Login/Codes mit Fehlversuch-Sperre,
keine offenen DB-/Admin-Ports, Fremdskripte mit fester Version + CSP/kein innerHTML mit Fremddaten, kostenpflichtige Aufrufe (KI, fal, Mail, SMS)
nur mit Auth + Limit, Fremdtext in KI-Prompts als Daten behandeln (KI-Ausgabe nie ungeprüft in Shell/Pfade/HTML), starke Zufalls-Tokens
(crypto) + HttpOnly/SameSite-Cookies + zeitkonstanter Vergleich, Race Conditions (gleichzeitige Anfragen), keine unbestätigten E-Mails
verknüpfen, keine verwaisten DNS-Ziele, SSRF (Nutzer-URLs nicht auf LAN/localhost), Path Traversal/ZIP-Slip, Links nie aus Host-Header,
keine Stacktraces/Interna an den Client, Clickjacking-Schutz (frame-ancestors), keine offenen Redirects, gleiche Fehlermeldung egal ob
Benutzer existiert. Dazu: keine Shell mit Nutzertext, CSRF-Schutz, keine Secrets im Repo.
**Ergänzt 03.12.2026 (Michael) – Punkte 21–27:** (21) keine Geheimnisse im Browser-Code: alles mit öffentlichem Präfix (`VITE_`, `NEXT_PUBLIC_`, `REACT_APP_` …) oder per `define` steht lesbar im
ausgelieferten JavaScript – Schlüssel für KI, fal, Mail, Bezahlen, Webhooks nur im Server; (22) Lieferkette: Lockfile + feste Versionen, Paketprüfung (`npm audit` o. Ä.)
als eigener Schritt, der nicht hinter anderen Tests übersprungen wird, Basis-Image aktuell halten; (23) Datenbankabfragen nur mit Parametern, nie
Nutzertext in SQL zusammensetzen (auch LIKE/ORDER BY); (24) Protokoll + Alarm: Anmeldefehler, Sperren und Admin-Aktionen protokollieren, bei
Auffälligkeiten jemanden benachrichtigen, nie Passwörter/Tokens/Schlüssel in Logs; (25) eingehende Webhooks nur mit geprüfter Signatur, CORS nie `*`
zusammen mit Anmeldung/Cookies – nur die eigene Herkunft; (26) Geheimnisse nie in der Git-Historie (`.env` gitignored, Historie prüfen, z. B. gitleaks;
Fund = Schlüssel beim Anbieter erneuern); (27) im Fehlerfall sperren statt öffnen: wirft eine Prüfung (Anmeldung, Lizenz, Limit, Signatur) einen Fehler,
gilt die Anfrage als abgelehnt.

## Zweck

Auswertung der sonnenBatterie-Exporte → Dashboard + PDF für Steuerberater/Finanzamt. Kernfall: PV-Anlage ca. 2015/2016 mit
Vorsteuerabzug gekauft, gehört zum Unternehmen → **privater Eigenverbrauch = unentgeltliche Wertabgabe, 19 % USt**
(gilt unabhängig vom Alter; Nullsteuersatz 2023 betrifft nur neue Anlagen). Firma und Haushalt am selben Zähler →
**Firmenanteil als Pauschale** (Prozent oder kWh/Jahr, Wert vom Steuerberater). Stromlieferant **EnBW** (Grün und Sicher Privatstrom,
Rechnung 02/2024–01/2025: 28,76 ct/kWh netto, Grundpreis 122,52 €/Jahr netto); Netzbetreiber **Netze BW** (Zählerstände, Einspeisevergütung).

## Daten 2025 (Beispieldatei, nicht im Repo)

Tageswerte in Wh, 353 Tage; Lücke 25.05.–05.06.2025 (12 Tage, wird geschätzt), Teiltage 01.01./30.01./06.06., Netzladung an 4 Tagen
(Kalibrierladung). Erzeugung 6.883 kWh gemessen (7.257 inkl. Schätzung), Eigenverbrauch 4.283 (4.446).

## Architektur

- `server/parse.js` CSV/XLSX → Tageswerte (Spalten-Aliase, Einheit kWh/Wh, Semikolon/Komma).
- `server/store.js` Ablage in `DATA_DIR`: `settings.json`, `files.json`, `files/<sha>.json` (Tage je Datei), `archiv/` (Originale).
  Zusammenführen: je Tag gilt der vollständigere Eintrag (größte Summe).
- `server/calc.js` `analyzeYear()`: Lücken (innerhalb = schätzen aus ≤ 7 Tagen davor/danach, Ränder = fehlend), Teiltage (< 30 % Median),
  Netzladung (geladen > erzeugt + 0,5 kWh), Eigenverbrauch (`method` feedin = P − F, battery = zusätzlich − (geladen − entladen)),
  Firmenanteil, Preis = Arbeitspreis + Grundpreis/Jahr ÷ Umlage-kWh (`baseShare` grid/total/none), Monate, Zeiträume, Jahr.
  Jahres-USt aus der Jahres-Bemessungsgrundlage (`vatPeriods` = Summe der Voranmeldungen, kann um Cent abweichen). `meterChecks()`.
- `server/report.js` PDFs (pdfkit, Helvetica/WinAnsi → **kein U+2212 „−“ und kein „→“ in PDF-Texten**, Halbgeviertstrich nehmen).
- `server/backup.js` ZIP-Sicherung (settings, files, archiv) nach `BACKUP_DIR` (Standard `IMPORT_DIR/sicherung`), nach jedem Import
  und stündlich geprüft (nur bei Änderung, je Tag eine Datei, 30 behalten); `GET /api/backup.zip`, `POST /api/restore` (sichert vorher).
- `server/watch.js` Eingangsordner (`IMPORT_DIR`), Datei erst bei gleicher Größe in zwei Durchläufen.
- `server/index.js` HTTP ohne Framework, optional Basic-Auth (`PASSWORD`), CSRF-Kopf `X-Sonnen-Studio: 1`, CSP ohne Inline-Styles
  (**keine `style="…"`-Attribute in `public/app.js`**, Klassen nutzen).
- `public/` Oberfläche ohne Build; Diagrammfarben `--series-1..4` (geprüfte Palette hell/dunkel), Tabellenansicht als Ersatz.
- Tests: `npm test` (erfundene Daten). Docker: `ghcr.io/flexisticker/sonnen-csv-studio:latest`, Action `.github/workflows/docker.yml`.

## Stand

- 1.0.0 (17.10.2026): Erstversion. Getestet mit der echten 2025er-Datei (lokal, Playwright 1280/390 px, PDFs angesehen).
  **Nicht getestet:** echte XLSX von sonnen, Unraid-Container, Zählerabgleich mit echten Netze-BW-Ständen.
- 1.1.0 (17.10.2026): Wunsch Kunde „Daten immer haben“ → automatische Sicherung + Download/Einspielen; Startwerte EnBW-Preis und
  Name Flexisticker (gelten nur, solange noch keine `settings.json` existiert). Ohne Firmenanteil ergibt 2025: 276,24 € USt.
- 1.2.0 (17.10.2026): Knopf „Datei hochladen“ in der Kopfleiste + Ziehen ins ganze Fenster (springt danach zur Übersicht/zum Jahr).
  Unraid-WebUI: Labels `net.unraid.docker.webui/icon` im Dockerfile, Vorlage `unraid/sonnen-csv-studio.xml`, Icon `public/icon.png`
  (aus icon.svg gerendert). Ein schon angelegter Container übernimmt WebUI nur über die Vorlage bzw. Advanced View → WebUI.
- 1.3.0 (17.10.2026): Jahresauswahl immer aktuelles Jahr bis 2000 (`yearsOf`, `FIRST_YEAR`), Jahre mit Daten mit ✓ (`dataYears`);
  ohne Auswahl neuestes Jahr mit Daten, sonst Vorjahr; Auswahl je Browser gemerkt (`localStorage scs-year`).
- 1.4.0 (17.10.2026): Umbenannt in **Steuer-Studio** (nur Anzeige: Titel, Kopfleiste, PDFs, Anmeldung). Bewusst unverändert: Repo
  `flexisticker/Sonnen-CSV-Studio`, Image `ghcr.io/flexisticker/sonnen-csv-studio`, Health-ID `sonnen-csv-studio`, Sicherungsnamen
  `sonnen-csv-studio-*.zip`, Unraid-Vorlage. PV-Reiter heißen jetzt PV-Übersicht/PV-Umsatzsteuer/PV-Daten (Platz für weitere Bereiche).
- 1.4.1 (17.10.2026): Umbenennung zurückgenommen (Wunsch Kunde „wie vorher“) – heißt wieder **Sonnen-CSV-Studio**, Reiter wieder
  Übersicht/Umsatzsteuer/Daten.
- 1.4.2 (30.11.2026): Sicherheitsprüfung: Basic-Auth mit **Fehlversuchsbremse** (10 falsche Anmeldungen je IP → 15 Min. 429 mit `Retry-After`,
  im Speicher; fehlender Authorization-Kopf zählt nicht), Benutzer- und Passwortvergleich immer beide zeitkonstant. Ohne `PASSWORD`: Warnung im Log
  beim Start und gelber Hinweis in der Übersicht (`passwordSet` in `/api/state`), weiterhin ohne Anmeldung nutzbar. Getestet per curl (11. Versuch 429,
  `/api/health` frei), `npm test` grün.
- Bereich **Konten** (Lexware-Finanzmanager-Export → Schuldzinsen, Kontoführung Mietkonto, Kaltmiete 380 € + 150 € NK für Wohnung 2)
  wurde geplant; Kunde macht das am 17.10.2026 **separat** („wir lassen es so, wie es war“) – hier nicht bauen, außer er fragt erneut.
- Offen/Ideen: Netze-BW-Gutschriften (tatsächliche Vergütung) erfassen, Teiltage optional schätzen, Vorjahresvergleich.
