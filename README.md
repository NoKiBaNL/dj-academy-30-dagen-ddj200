# DJ Academy 30

Een Nederlandstalige DJ-cursus van 30 lessen voor kinderen vanaf ongeveer 10 jaar. Je leert mixen met een Pioneer DDJ-200, rekordbox op een Android-tablet en Spotify. Na dag 30 draai je een eigen show van 15 tot 20 minuten.

![Startscherm](docs/start.png)

| Een les | De eindshow |
| --- | --- |
| ![Les met knoplabels](docs/les.png) | ![Showkaart](docs/showkaart.png) |

## Wat zit erin?

| Fase | Dagen | Je leert | Badge |
| --- | --- | --- | --- |
| 1 | 1-7 | Knoppen leren en je eerste mix | Rookie DJ |
| 2 | 8-14 | BPM, tellen, beatmatchen en Beat Sync | Beat Master |
| 3 | 15-21 | EQ, baswissel, loops en effecten | Mix Master |
| 4 | 22-30 | Setlist, oefenen en de grote show | DJ Academy Graduate |

Elke les heeft een introductie, stappen om alles klaar te zetten, uitleg per knop, opdrachten en een korte quiz. De voortgang blijft bewaard in de browser.

## Wat heb je nodig?

- Een Pioneer DDJ-200
- Een tablet met rekordbox (Android 13 of hoger)
- Spotify Premium en internet
- Een webserver in huis, bijvoorbeeld een NAS

## Starten

Met Docker:

```sh
docker compose up -d
```

Open daarna `http://IP-VAN-SERVER:8080` op de tablet.

Zonder Docker: zet alle bestanden in een map van je webserver, of probeer het op je computer met `python3 -m http.server 8080`. Dubbelklikken op `index.html` werkt niet. Er is geen build nodig.

## Aanpassen

- `js/config.js`: de link naar je eigen Spotify-afspeellijst en eventueel een eigen foto van je controller.
- `data/dag-01.json` tot en met `dag-30.json`: teksten, nummers en vragen per les.
- `assets/knoppen.json`: de plek van elke knop op de tekening.
- `assets/rekordbox/`: plek voor eigen screenshots. Git negeert die bestanden.

## Voor volwassenen

- Zet in rekordbox **Auto Play when loaded** en **Smart Fader** uit.
- Luister de nummers eerst zelf. *Spijt komt later* is op Spotify gemarkeerd als expliciet.
- Houd het volume laag en neem pauzes.

## Nog niet getest

De lessen zijn doorlopen in een browser op de computer, niet met een echte DDJ-200. Controleer vooral:

- of een tik op het titelvak van een deck de muzieklijst opent;
- of AUTO LOOP en PAD FX werken met nummers van Spotify;
- of de CFX-knop als filter werkt.

De BPM-waarden komen van websites. rekordbox kan iets anders meten.

## Rechten

Dit is een onafhankelijk hobbyproject. Het is niet verbonden aan of goedgekeurd door AlphaTheta, Pioneer DJ, rekordbox of Spotify. Namen en merken zijn van hun eigenaren. De repository bevat geen muziek, alleen links naar Spotify.

De lettertypen Oxanium en Exo 2 vallen onder de SIL Open Font License, zie `assets/fonts/`.
