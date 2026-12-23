# ÖSD B1 Hören – Texttrainer V2

Unabhängiger textbasierter Übungstrainer, keine offizielle ÖSD-Publikation. Ohne Audiodateien und Audioplayer.

- 79 Übungssätze mit 627 Aufgaben (Teil 1: 270, Teil 2: 110, Teil 3: 125, Teil 4: 122).
- Lernen mit sofortiger Rückmeldung und Tests mit abschließender Auswertung.
- Merkliste, Fehlerwiederholung, lokaler Verlauf und Fortschritt.
- Mobile und Desktop, installierbare PWA mit Offline-App-Shell.

Datenbasis: vom Nutzer bereitgestelltes Übungsbuch, Quelle dethitiengduc.net. Aufgaben und Antwortoptionen folgen der Vorlage. Referenzlösungen sind als solche markiert. Teil 4, Satz 5, Aufgabe 9 hat keine sichtbare Lösung: Sie bleibt unbewertet. Die Übungen simulieren ohne Audiodateien keine vollständige Hörprüfung.

## Lokal starten

`python -m http.server 8000` im Repository ausführen und http://localhost:8000 im Browser öffnen. Kein Build erforderlich.

V2 verwendet einen separaten lokalen Speicher; alte Ergebnisse und arabische Übersetzungen werden nicht automatisch übernommen.

## Smoke-Test

`node test.cjs` prüft Datenbestand, Navigation, Bewertung und Merkliste mit einer simulierten Browser-Umgebung.

## Launch identity
Original app icon and illustrative Nador–Darmstadt launch map. Country geography: Natural Earth, public domain (https://www.naturalearthdata.com/). City locations: GeoNames. Route is symbolic, not navigation advice.
