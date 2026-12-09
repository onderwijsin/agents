---
name: tio-informatie-opzoeken
description: Zoek publieke informatie over Trainees in onderwijs op en beantwoord vragen met bronnen. Gebruik om een specifieke TIO-webpagina te lezen of samen te vatten, trajecten of programmaonderdelen te vergelijken, of informatie over deelname, evenementen en partners te vinden.
license: MIT
---

# TIO-informatie opzoeken

Beantwoord de informatievraag in de chat, standaard in het Nederlands. Laad
`tio-mcp-gebruiken` voor de publieke zoekroute en gebruik de leestools van TIO
Nuxt. Een vraag over aanmelden of de quickscan beantwoord je met publieke
informatie en de geverifieerde link zodra die beschikbaar is.

## Bronnen vinden en lezen

- Bij een specifieke pagina, titel of URL zoek je eerst de bedoelde pagina.
  Gebruik `list_app_pages` en lees het exacte gevonden pad met `get_app_page`.
  Zoek voor een pagina buiten deze lijst in de passende publieke collectie en
  controleer of de titel en `source_url` bij de vraag passen.
- Bij een vraag over een onderwerp kies je de bron die het antwoord kan geven.
  Gebruik trajectpagina’s of programmaonderdelen voor de opzet en voorwaarden,
  gekoppelde FAQ’s voor details en eventrecords voor datum, deelnamevorm en
  aanmelding. Lees de relevante details met de bijbehorende `get_*`-tool.
  Bij een vraag over een volgende editie filter je op aankomende evenementen.
- Bij een vergelijking lees je de bron voor elke optie. Gebruik dezelfde
  criteria per optie, afgestemd op de vraag. Volg zo nodig een gekoppelde FAQ
  of programmapagina om een verschil te verifiëren. Vergelijk alleen voorwaarden
  die op de bedoelde doelgroep, het traject en de editie van toepassing zijn.

Probeer bij nul treffers een bredere zoekterm of een andere publieke collectie.
Vraag alleen door als de bedoelde pagina, doelgroep of editie bepalend is en
onduidelijk blijft na het zoeken.

## Antwoord en bronnen

Geef eerst het antwoord op de vraag. Gebruik bij een paginaverzoek de inhoud
van de gevraagde pagina en bij een vergelijking een tabel als dat het verschil
duidelijker maakt. Verwijs bij de bevindingen naar de canonieke `source_url`
van de gelezen bronnen of naar een geverifieerde pagina waarop de gebruikte
FAQ staat.

Maak duidelijk welke informatie de bron bevestigt en waar je een gevolgtrekking
maakt. Benoem ontbrekende of tegenstrijdige informatie bij het betreffende punt.
Als TIO Nuxt niet beschikbaar is, meld welke informatie je daardoor niet kunt
verifiëren. Gebruik openbare toelatingscriteria om de voorwaarden uit te leggen
en laat een persoonlijke beoordeling aan de daarvoor bestemde procedure.
