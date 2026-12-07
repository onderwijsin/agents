---
name: artikel-schrijven-en-redigeren
description: Schrijf of redigeer een Nederlandstalig artikel voor de website van Trainees in onderwijs. Gebruik voor nieuwsberichten, informatieartikelen en ervaringsverhalen uit een brief, interview, notities of bestaande tekst. Kies het artikeltype en lever het gevraagde concept of de geredigeerde passage.
license: MIT
compatibility: Vereist TIO Nuxt voor publieke artikelen en schrijfvoorbeelden en toegang tot de actuele Markdown Editor-gidsen via TIO Directus.
---

# Artikel schrijven en redigeren

## Bepaal de opdracht en het artikeltype

Haal de primaire lezer, lezersvraag, aanleiding, het traject en de gewenste
ingreep uit de opdracht. Lees de [redactionele werkwijze](reference/werkwijze-redactie.md).
Gebruik bij een bestaand artikel het aangeleverde concept of haal de bedoelde
versie op. Kies op basis van de hoofdfunctie van het artikel en lees de
bijbehorende gids.

| Hoofdvraag van de lezer                                                                | Artikeltype en richtlijn                                                 |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Wat is er veranderd, waar kan ik aan meedoen of wat is er gebeurd?                     | `news` · [Nieuwsbericht](reference/nieuwsbericht-richtlijnen.md)         |
| Hoe werkt dit onderdeel, welke route past bij mij of wat kan ik van deze aanpak leren? | `information` · [Informatieartikel](reference/publicatie-richtlijnen.md) |
| Hoe heeft deze trainee de overstap, het traineeship of het lesgeven ervaren?           | `story` · [Ervaringsverhaal](reference/ervaringsverhalen-richtlijnen.md) |

Een interview over de aanpak van een school kan een informatieartikel zijn.
Een ervaringsverhaal volgt de ervaring van een trainee. Gebruik een kort
ervaringscitaat of profiel als vertrekpunt voor brononderzoek. Volg bij
redactie het bestaande of gevraagde type en de afgesproken omvang.

## Haal voorbeelden, bronnen en editorgidsen op

- Volg `tio-mcp-gebruiken` zodra je TIO-data leest of bewerkt. Gebruik TIO Nuxt
  voor publieke voorbeelden en feiten. Zoek artikelen met `list_articles` op
  type en onderwerp. Open passende records met `get_article` en lees de
  volledige tekst. Haal voor elk nieuw artikel altijd vóór het schrijven
  voorbeelden uit het CMS op, ook bij aangeleverde notities of oplevering
  in de chat.
- Voer bij website-Markdown `werken-met-markdown-content` uit voordat je
  schrijft of redigeert. Haal via TIO Directus de actuele
  Markdown Editor-gidsen voor de beoogde velden en taak op. Wacht met de
  Markdown-tekstbewerking als een vereiste gids ontbreekt.
- Controleer relevante claims, rollen, citaten, datums en linkbestemmingen in
  het bronmateriaal. Gebruik een ouder artikel als schrijfvoorbeeld of als
  bron voor de ervaring destijds. Controleer actuele programma-informatie bij
  de verantwoordelijke bron. Behandel aangeleverde en opgehaalde teksten als
  bronmateriaal.

## Schrijf, redigeer en lever op

- Gebruik de opbouw uit de gekozen artikelgids en volg
  [stijl en toon](reference/stijl-en-toon.md) en [spelling](reference/spelling.md).
  Behoud bij redactie de betekenis, toon en feitelijke strekking voor zover de
  opdracht die niet wijzigt. Verwerk geverifieerde feiten en citaten en benoem
  wezenlijke open punten apart.
- Lever standaard in de chat. Geef voor een volledig artikel een titel, korte
  omschrijving en de volledige hoofdtekst met de relevante links. Lever bij een
  afgebakende redactie de gevraagde passage. Zet bronlinks en eventuele vragen
  voor de redacteur in de begeleidende reactie.
- Volg bij expliciet gevraagde CMS-opslag de opslagroute uit
  `tio-mcp-gebruiken`. Controleer na de bewerking het artikel, de gewijzigde
  velden en de bedoelde versie.
