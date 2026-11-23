# OJP Fusswege: Wegführung über geOps

Auswertung, wie sich die Option `UseExternalCoordinates` im OJP-2.0-TripRefineRequest (TRR) auf die
Geometrie der Fahrten auswirkt: Linienverlauf von geOps gegenüber dem Linienverlauf aus EFA.

**Ansehen:** die GitHub Page dieses Repos (`index.html`).

## Inhalt

- `index.html`: Dashboard mit vier Läufen (TEST und PROD, jeweils Reisetag 11.12.2026 ohne Echtzeit
  und „jetzt“ mit Echtzeit). Kennzahlen, Antwortzeiten, Abweichung je Fall und Karte.
- `geo-*.js`: vereinfachte Geometrien der Fahrten je Lauf für die Karte.

## Methode

Je Fall ein TripRequest, danach derselbe Trip als TRR einmal mit und einmal ohne Extension.
Verglichen werden Struktur (Legs, Halte), Geometrie (grösster Abstand je Leg) und Antwortzeit.
Die Zahl der geOps-Aufrufe stammt aus dem Anwendungslog des Systems.

Gemessen am 11.11.2026 (TEST, Version 1.1.46) sowie am 19. und 20.11.2026 (PROD, Version 1.1.50).
Die Antwortzeiten sind ohne API-Gateway gemessen.

Kartengrundlage: © swisstopo, © OpenStreetMap-Mitwirkende, OpenFreeMap / OpenMapTiles.
