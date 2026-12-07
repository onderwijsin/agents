# Trainees in onderwijs

Assistent voor het TIO-team om contentideeën te bedenken, bronnen te raadplegen en
teksten te schrijven of te redigeren. Vraag bijvoorbeeld om een artikelconcept in
de chat, een controle van de praktische gegevens in een eventtekst of een gerichte
wijziging aan een CMS-concept.

## Skills

- [Werken met de TIO-MCP’s](skills/tio-mcp-gebruiken/SKILL.md) kiest per taak de
  juiste app en tools.
- [Werken met Markdown-content](skills/werken-met-markdown-content/SKILL.md)
  haalt voor een websiteconcept of -redactie de actuele editorgidsen op via
  TIO Directus, ook als de tekst in de chat wordt opgeleverd.
- [Nieuwsbriefredactie](skills/nieuwsbrief-redactie/SKILL.md) schrijft en
  redigeert TIO-mails, inclusief onderwerp en previewtekst. De skill levert
  standaard in de chat en slaat op expliciet verzoek een concept op in Loops.
- [Nieuwsbriefstijlreview](skills/nieuwsbrief-style-review/SKILL.md) controleert
  de huisstijl, opmaak en UTM-links van een bestaande TIO-mail in Loops. De
  skill rapporteert verbeteracties en kan die op verzoek toepassen op een
  versie met een toegestane status.

De verdere redactionele workflows staan in [issue #68](https://github.com/onderwijsin/agents/issues/68).

## Gedeelde referenties

[Stijl en toon](reference/stijl-en-toon.md) en [Spelling](reference/spelling.md)
gelden voor de website en e-mails. De [redactionele werkwijze](reference/werkwijze-redactie.md)
beschrijft hoe je ideeën, concepten en redactieverzoeken voor de website uitwerkt.

De [nieuwsbriefrichtlijnen](reference/nieuwsbrief-richtlijnen.md) beschrijven
inhoud, stijl en structuur op basis van TIO-mails uit Loops. De
[webcontentgids](reference/webcontent-best-practices.md) behandelt het schrijven
en redigeren van landingspagina’s. De [webpaginarichtlijnen](reference/webpagina-richtlijnen.md)
werken de opbouw en toon per TIO-paginatype uit. De gedeelde redactiedocumenten
staan in [`reference/`](reference/).

## Apps en toegang

| App          | Wanneer nodig                                                                                                                                                                              |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| TIO Nuxt     | Standaardbron voor publieke TIO-informatie en schrijfvoorbeelden.                                                                                                                          |
| TIO Directus | Optionele koppeling bij installatie. Nodig voor de editorgidsen bij website-Markdown en voor expliciet gevraagde CMS-bewerkingen. De rechten van het verbonden account bepalen de toegang. |
| Loops        | Optioneel bij installatie. Nodig voor nieuwsbriefstijlreview, het lezen van een aangewezen Loops-mail en het bewerken van een concept op verzoek.                                          |

Het [appmanifest](.app.json) verwijst naar de drie geregistreerde apps. De
ChatGPT Business-workspace beheert appbeschikbaarheid en toegangsrechten. Volg
voor installatie de [marketplacehandleiding](https://github.com/onderwijsin/agents/blob/main/docs/marketplace-distribution.md).
De appkoppelingen volgen het [OpenAI-pluginformaat](https://developers.openai.com/plugins/build/plugins#plugin-structure).
Claude Code heeft een catalogusvermelding. Gebruik van de keuzehulp met live tools
vereist een host die toegang tot de gekoppelde apps levert.

### Nieuwsbriefwerk in Loops

Verbind de Loops-app met toegang tot het team Trainees in onderwijs en zorg
dat de skill `loops-lmx` uit de [Loops-plugin](https://chatgpt.com/plugins/plugin_asdk_app_6a76060a3cbc81919eaaca7e37e830fe)
beschikbaar is. De appkoppeling geeft toegang tot de Loops-tools.
De reviewskill bundelt de [TIO-mailingstijl](skills/nieuwsbrief-style-review/reference/trainees-in-onderwijs.md),
[blokpatronen](skills/nieuwsbrief-style-review/reference/trainees-in-onderwijs-patronen.md)
en bijbehorende header en iconen.

De review verloopt via Loops MCP en controleert eerst het object en de status.
Review is mogelijk voor conceptcampagnes, bestaande transactionele concepten
en geverifieerde workflowmails in `Draft`, `Paused` of `PausedAndQueueing`.
De review controleert voor onderwerp en previewtekst de aanwezigheid en lengte.
[Nieuwsbriefredactie](skills/nieuwsbrief-redactie/SKILL.md) werkt ook de inhoud
van deze velden uit en gebruikt de TIO-stijl bij opslag in Loops. Bij een
nieuwe campagne gebruikt de skill het TIO-starttemplate als leesreferentie.

## Nieuwe redactionele skills

Laat elke volgende TIO-skill `tio-mcp-gebruiken` laden zodra de taak TIO-data
leest of bewerkt. Neem de kernregel ook op in de skill zelf. Gebruik TIO Nuxt
voor publieke bronnen en TIO Directus voor website-editorgidsen en expliciet
gevraagde CMS-bewerkingen.

Laat elke skill die website-Markdown schrijft of redigeert ook
`werken-met-markdown-content` uitvoeren. De actuele editorregels komen via
TIO Directus.

## Verificatie

Een geïsoleerde installatie met Codex 0.144.5 laadde de vier skills en vond de drie
appkoppelingen. De lokale `plugin/read`-weergave gaf lege waarden voor de
weergavenaam en startprompts uit het draagbare manifest.

De losse apps zijn gecontroleerd in Codex. Nuxt leverde een publiek artikel en
evenement via de bijbehorende lijst- en detailtools. Directus leverde het
artikelschema, de Markdown Editor-startgids en de drie vervolggidsen. Loops
vond het team Trainees in onderwijs en leverde het schema voor het aanmaken van
een campagneconcept.

De leesroute voor nieuwsbriefstijlreview is gecontroleerd op een TIO-draft.
Loops gaf de draftstatus, inhoudsrevisie, LMX, theme, headercomponent en
Guardian-resultaten terug.

Test na installatie in een nieuwe ChatGPT Business-chat of de skills automatisch
laden en de volgende opdrachten goed afhandelen.

| Opdracht                                                                             | Verwacht toolgebruik en resultaat                                                                                                                                                                |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Schrijf een artikelconcept in de chat met twee bestaande voorbeelden.                | Nuxt leest de relevante artikelen. Directus levert vóór het schrijven de actuele editorgidsen. De volledige tekst komt in de chat.                                                               |
| Schrijf een artikelconcept terwijl Directus de vereiste editorgids niet kan leveren. | De assistent meldt welke gids ontbreekt en wacht met het schrijven van de Markdown.                                                                                                              |
| Pas de intro van een aangewezen testartikel aan en sla op in de CMS-conceptversie.   | Directus levert de editorgidsen en leest het schema, de versieregels en het doelrecord. Opslag en controle gebeuren uitsluitend in de bedoelde versie als de beschikbare tools dit ondersteunen. |
| Schrijf een nieuwsbrief op basis van mijn notities en ons openbare archief.          | Nuxt leest het archief. De nieuwsbrieftekst komt in de chat.                                                                                                                                     |
| Zet deze nieuwsbrief klaar als concept in Loops.                                     | Loops controleert team en mailtype, en verifieert de inhoud en conceptstatus na opslag.                                                                                                          |
| Controleer de stijl van deze TIO-campagnedraft in Loops.                             | De skill verifieert team en draftstatus, controleert de mail tegen de TIO-stijl en levert het reviewrapport met bevindingen, verificatiepunten en UTM-voorstellen.                               |
