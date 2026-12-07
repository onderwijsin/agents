---
name: evenementtekst-schrijven-en-redigeren
description: Schrijf of redigeer een Nederlandstalige evenementpagina voor Trainees in onderwijs. Gebruik voor webevents, meeloopdagen, in-houseavonden, selectie, matching, startbijeenkomsten, symposia, partnerbijeenkomsten en uitreikingen. Gebruik ook om de praktische gegevens van een evenement te controleren.
license: MIT
compatibility: Vereist TIO Nuxt voor publieke evenementen en CMS-voorbeelden. Website-Markdown vereist toegang tot de actuele editorgidsen via TIO Directus.
---

# Evenementtekst schrijven en redigeren

## Bepaal de activiteit en de gewenste ingreep

Lees de [evenementrichtlijnen](reference/event-richtlijnen.md) voor de
invalshoek en opbouw. Stel vast om welke editie, doelgroep en welk traject
het gaat, en of de gebruiker een nieuwe pagina, redactie of alleen een
gegevenscontrole vraagt. Gebruik voor een nieuwsbericht over een evenement
of reeks de skill `artikel-schrijven-en-redigeren`.

## Lees voorbeelden en verifieer gegevens

1. Volg `tio-mcp-gebruiken` zodra je TIO-data leest of bewerkt. Zoek een
   bestaand evenement via TIO Nuxt met `list_events` en gebruik `get_event`
   met het ID van de bedoelde editie. Controleer bij gelijknamige resultaten
   datum, sessie, locatie en traject. Gebruik een aangewezen CMS-conceptversie
   als bron wanneer die de bestemming van de bewerking is.
2. Haal vóór het schrijven van elk nieuw evenement altijd passende
   gepubliceerde CMS-voorbeelden op via TIO Nuxt, ook bij oplevering in de chat.
   Zoek op categorie, doelgroep of traject en lees de volledige tekst van
   vergelijkbare evenementen. Neem actuele gegevens voor de nieuwe editie uit
   de bevestigde planning en de aangeleverde brief. Meld het als je na
   verbreden geen passend voorbeeld vindt of als de bron onbereikbaar is.
3. Gebruik de [controle voor praktische gegevens](reference/eventgegevens-controleren.md).
   Vergelijk datum en tijden, deelnamevorm, locatie, doelgroep en aanmeldstatus
   tussen tekst, evenementvelden en de actuele informatie van de organisator.
   Zet ontbrekende of tegenstrijdige gegevens apart. Benoem bij een afwijking
   of de hoofdtekst, weergavetitel of een agendaveld moet worden aangepast.
   Vraag om bevestiging als het verschil de deelname bepaalt.
4. Voer bij website-Markdown `werken-met-markdown-content` uit voordat je
   schrijft of redigeert. Haal via TIO Directus de actuele gidsen voor de
   beoogde velden en taak op. Wacht met de Markdown-tekstbewerking als een
   vereiste gids ontbreekt.

## Schrijf, redigeer en lever op

- Gebruik [stijl en toon](reference/stijl-en-toon.md) en
  [spelling](reference/spelling.md). Laat de lezer zien wat die gaat doen,
  met wie en hoe die kan deelnemen. Sluit aan bij de bevestigde status van
  de aanmelding of uitnodiging.
- Lever standaard in de chat. Geef voor een volledige pagina de titel,
  korte omschrijving, hoofdtekst en de geverifieerde agendagegevens en
  aanmeldbestemming voor zover van toepassing. Geef bij een afgebakende
  redactievraag de aangepaste passage. Geef bij een gegevenscontrole de
  bevindingen en de benodigde correcties. Zet bronlinks en open punten
  in de begeleidende reactie.
- Volg bij expliciet gevraagde CMS-opslag de opslagroute uit
  `tio-mcp-gebruiken`. Controleer na de bewerking de editie, de gewijzigde
  velden en de bedoelde versie.
