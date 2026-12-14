# CLAUDE.md

Repo: baolse-bierdrinkers

## Wat dit is
Statische site over het schilderij De Baolse Bierdrinkers, met een schematische kaart van locaties waar het bier of een reproductie te vinden is.

## Live adres
https://baolsebierdrinkers.nl (uit de og:image-verwijzing in index.html)

## Opbouw
- index.html: de hele site in één bestand
- images/: afbeeldingen, met de bronfoto in images/source/
- scripts/generate_renditions.py: maakt de webversie en de Open Graph-afbeelding uit de bronfoto (Python met Pillow)
- favicon-bestanden en apple-touch-icon.png in de hoofdmap

## Techniek
Statische HTML met inline CSS en JavaScript, lettertypen zelf gehost in fonts/ (geen verzoek naar Google). Geen package.json en geen build.

## Externe diensten en namen van omgevingsvariabelen
Alleen een aantal uitgaande links (Facebook en websites van betrokkenen). Geen omgevingsvariabelen.

## Hoe het live gaat
Niet in de repo vastgelegd. Er is geen CNAME, vercel.json of workflow aanwezig.

## Regels en besluiten
Nog geen vastgelegd

Laatst nagelopen: 5 november 2026
