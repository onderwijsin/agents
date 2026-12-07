---
name: tio-mcp-gebruiken
description: Kies de juiste MCP en tools voor Trainees in onderwijs. Gebruik bij publieke TIO-vragen, brononderzoek voor content en het ophalen van website-editorgidsen. Gebruik ook bij een expliciet CMS-verzoek of om een specifieke Loops-mail te lezen of als concept te bewerken.
license: MIT
compatibility: Vereist toegang tot TIO Nuxt voor publieke bronnen, TIO Directus voor website-editorgidsen en CMS-bewerkingen of Loops voor nieuwsbriefwerk in Loops.
---

# Werken met de TIO-MCP’s

Gebruik TIO Nuxt voor publieke bronnen, TIO Directus voor de editorgidsen bij
website-Markdown en voor expliciet gevraagde CMS-bewerkingen, en Loops voor
werk aan een specifieke mail in Loops. Lever schrijf- en redactiewerk standaard
op in de chat.

Schrijf of redigeer je Markdown voor de TIO-website, laad dan
`werken-met-markdown-content` als die skill nog niet actief is. Haal ook voor
een chatconcept de vereiste gidsen op via TIO Directus. Beperk Directus bij
chatoplevering tot de editorgidsen en de benodigde veldconfiguratie.

## TIO Nuxt voor publieke informatie

Kies de collectie op basis van de vraag. Zoek gericht met de bijbehorende
`list_*`-tool en lees de relevante treffers met `get_*` en het teruggegeven
`id`. Gebruik `get_filters` voor actuele filterwaarden en eventuele opzoektools.
Blader door zolang `has_more` waar is en de opdracht meer resultaten vereist.
Gebruik `list_collections` of `describe_collection` als de juiste collectie of
tool onduidelijk is. Volg het actuele toolschema.

| Taak                                       | Tools                                                                                                                                                                         |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Artikelonderzoek of schrijfvoorbeelden     | `list_articles` en `get_article`. Filter `type` op `news`, `information` of `story`.                                                                                          |
| Eventtekst of agenda controleren           | `list_events` en `get_event`. Gebruik `period: upcoming` voor aankomende events. Lees datum, deelnamevorm, locatie en aanmeldinformatie uit het detail.                       |
| Programmaonderdelen en veelgestelde vragen | `list_program_items` en `get_program_item`. Lees gekoppelde antwoorden met `get_faq`, of zoek losse vragen met `list_faqs`.                                                   |
| Trainees, scholen en opleiders             | `list_trainees` en `get_trainee` voor traineeprofielen, `list_schools` en `get_school` voor scholen, `get_organisation` met een bekend resource-ID voor een opleider.         |
| Traineeproject of ervaringscitaat          | `get_project` met een ID uit een gekoppeld traineeprofiel of een projectresource. Zoek korte ervaringscitaten met `list_testimonials` en lees de tekst met `get_testimonial`. |
| Webpagina opzoeken                         | `list_app_pages` en `get_app_page` met het exacte `path` voor Nuxt-pagina’s. Voor publieke CMS-pagina’s gebruik je `list_pages` en `get_page` met het record-ID.              |
| Eerdere nieuwsbrief als voorbeeld          | `list_newsletters` en `get_newsletter` voor het publieke archief.                                                                                                             |

Verwijs naar `source_url` waar die beschikbaar is. Verwijs bij een losse FAQ
of citaat zonder eigen URL naar de geverifieerde pagina waarop de tekst staat.
Probeer bij nul treffers een bredere zoekterm of een andere publieke collectie.
Benoem bij ontbrekende informatie of toegang wat je nog moet verifiëren en
werk verder met het beschikbare bronmateriaal. Gebruik schoolprofielen als
bron voor onderwijscontext en controleer beschikbaarheid van een traineeplek
via de actuele route. Gebruik `submit_quick_scan` uitsluitend voor een
expliciet gevraagde persoonlijke quickscan. Laad vooraf `quickscan-traineeship`
met `load_skill`.

## TIO Directus voor een expliciete CMS-bewerking

1. Stel vast welk record of welke collectie de gebruiker wil bewerken en welke
   versie de bestemming is. Lees `system_prompt` voor de beheerregels en
   `schema` voor de relevante collectie. Lees met `items` en `action: read`
   uitsluitend de velden en records die nodig zijn voor de bewerking.
2. Volg de gidsen waarnaar `system_prompt` verwijst. Volg bij een
   `markdown-editor`-veld de werkwijze van `werken-met-markdown-content`.
   Los onzekerheid over doel, versie, exacte velden of publiek effect op
   voordat je schrijft.
3. Gebruik `items` met `action: create` of `action: update` voor de gevraagde
   bewerking zodra het werkelijke toolschema en de Directus-rechten die
   toestaan. Gebruik bij een update de geverifieerde sleutel en alleen de
   gevraagde velden. Gebruik voor een conceptversie een schrijfoperatie die die
   versie expliciet ondersteunt. Publicatie en gewijzigde zichtbaarheid
   vereisen een expliciete opdracht.
4. Controleer het resultaat voor het bedoelde record, de velden en versie.
   Geef terug wat is opgeslagen en deel de recordlink als die beschikbaar is.
   Meld waar het werk strandt bij ontbrekende rechten, regels of
   versieondersteuning. Lever een uitgewerkt voorstel in de chat zodra de
   vereiste regels daarvoor beschikbaar zijn.

## Loops voor nieuwsbriefwerk in Loops

Gebruik voor schrijven of inhoudelijke redactie de skill `nieuwsbrief-redactie`
als die nog niet actief is. Volg daar de afleverroute voor chat of conceptopslag.
Gebruik voor controle van huisstijl, opmaak en UTM-links de skill
`nieuwsbrief-style-review` als die nog niet actief is. Volg voor die review
de statuschecks uit de reviewskill.

Gebruik Loops om een door de gebruiker aangewezen mail te lezen of om op
expliciet verzoek een concept aan te maken of te wijzigen. Zoek met `teams`
het team **Trainees in onderwijs** en geef het gevonden team-ID mee. Verifieer
bij een bestaande mail de doelmail en controleer vóór bewerken de conceptstatus.
Vind via `search` het juiste endpoint, lees met `describe` het schema en kies
`execute` voor lezen of `execute_write` voor de gevraagde conceptbewerking.
Verifieer het concept na opslag. Behandel verzenden, testmails en inplannen
als afzonderlijke opdrachten.

## Voorbeelden

- “Schrijf een artikelconcept over oriënteren op lesgeven.” Lees met Nuxt
  relevante artikelen en pagina’s. Haal via Directus de editorgidsen op en
  lever de tekst in de chat.
- “Sla deze aangepaste intro op in de conceptversie van dit artikel.” Gebruik
  Directus voor de veldregels, het doelrecord en de versiegerichte bewerking.
- “Schrijf een nieuwsbrief met twee voorbeelden uit het archief.” Lees de
  voorbeelden via Nuxt en lever de nieuwsbrief in de chat.
- “Zet deze nieuwsbrief klaar als concept in Loops.” Gebruik Loops voor het
  aanmaken, vullen en controleren van het concept.
