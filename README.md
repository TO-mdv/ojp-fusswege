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

## ZVV-Haltestellenmodellierung: INT gegen PROD (`zvv-v2/`, `zvv/`)

**Ansehen:** Übersicht `zvv-v2/` (Kennzahlen, Verteilung, vermutete Ursachen je Umstieg, Fallliste mit Prüfstatus und CSV-Export); Karte je Fall unter `zvv/`.

Vergleich von 1500 OJP-2.0-TripRequests zwischen INT (mit ZVV-Haltestellenmodellierung: Bereiche,
Steigzuordnung, Fusswege) und PROD (ohne). 1000 Fahrten im ZVV-Gebiet: 200 zwischen ZVV-Haltestellen mit
Umstieg an einem modellierten Bahnhof, 800 zufällig zwischen zwei ZVV-Haltestellen (mindestens 2 km).
500 Fahrten schweizweit: 50 aus Bern, Basel SBB, Luzern, St. Gallen, Zug, Aarau, Olten, Baden, Chur und
Schaffhausen zu ZVV-Haltestellen, 450 zufällig zwischen zwei bedienten Haltestellen der Schweiz
(HRDF 2027, mindestens 5 km). Abfahrt 06:30–19:00, Reisetag 12.01.2027 (Fahrplan, ohne Echtzeit),
gemessen am 18.12.2026 09:22 UTC.

- `zvv-v2/index.html`: Übersicht mit Umschalter oben rechts auf die Karte (v1).
- `zvv/index.html`: Karte und Liste je Fall, Kategorien (gleich, andere Umsteigewege, andere Verbindung,
  INT früher/später), Umsteigefusswege mit Abweichung. PROD gestrichelt als Referenz, INT durchgezogen.
- `zvv/geo/`: Fahrten je Fall mit Linienverlauf (LegProjection) für die Karte.
- `zvv/vergleich.csv`: Ergebnis je Fall.

Ergebnis ZVV-Gebiet (1000): gleich 580, andere Umsteigewege 162, andere Verbindung 164, INT später 59,
INT früher 32, nur PROD 1, beide ohne Ergebnis 2 (mittlere Abweichung der Ankunft +0,11 min).
Schweizweit (500): gleich 419, andere Umsteigewege 10, andere Verbindung 27, INT später 6, INT früher 4,
beide ohne Ergebnis 34 (−0,10 min).
Umstiege, deren Zeit aus einer HRDF-Regel stammt (UMSTEIGZ Zugpaar, UMSTEIGL Linie/Kategorie, UMSTEIGV
Verwaltung) oder als garantierter Anschluss gilt, sind markiert und zählen nicht als Ursache der Modellierung
(HRDF Fahrplan 2027, Version vom 15.12.2026 20:44).

Beschreibung der Modellierung: openTdataCH/ojp-sdk#415.
