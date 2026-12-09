# Trainees in onderwijs

Assistent voor het TIO-team om publieke informatie op te zoeken en content te
bedenken, schrijven en redigeren. Vraag bijvoorbeeld om een vergelijking van
trajecten met bronlinks, een artikelconcept in de chat of een gerichte wijziging
aan een CMS-concept.

## Skills

- [TIO-informatie opzoeken](skills/tio-informatie-opzoeken/SKILL.md) beantwoordt
  vragen, leest specifieke webpagina’s en vergelijkt trajecten of
  programmaonderdelen met publieke bronnen uit TIO Nuxt.
- [Artikel schrijven en redigeren](skills/artikel-schrijven-en-redigeren/SKILL.md)
  schrijft en redigeert TIO-nieuwsberichten, informatieartikelen en
  ervaringsverhalen met voorbeelden uit het CMS en de actuele editorgidsen.
- [Evenementtekst schrijven en redigeren](skills/evenementtekst-schrijven-en-redigeren/SKILL.md)
  schrijft en redigeert afzonderlijke evenementpagina’s en controleert de
  praktische gegevens voor de bedoelde editie.
- [Documenten schrijven en redigeren](skills/documenten-schrijven-en-redigeren/SKILL.md)
  schrijft en redigeert handboeken, notities en brochures voor Trainees in
  onderwijs.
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
- [Socialmediapost schrijven](skills/socialmediapost-schrijven/SKILL.md) bedenkt,
  schrijft en redigeert TIO-posts voor Instagram en LinkedIn.

De verdere redactionele workflows staan in [issue #68](https://github.com/onderwijsin/agents/issues/68).

## Gedeelde referenties

[Stijl en toon](reference/stijl-en-toon.md) en [Spelling](reference/spelling.md)
gelden voor de website, e-mails, social media en documenten. De [redactionele werkwijze](reference/werkwijze-redactie.md)
beschrijft hoe je ideeën, concepten en redactieverzoeken voor de website uitwerkt.

De artikelgidsen behandelen [nieuwsberichten](reference/nieuwsbericht-richtlijnen.md),
[informatieartikelen](reference/publicatie-richtlijnen.md) en
[ervaringsverhalen](reference/ervaringsverhalen-richtlijnen.md).

De [evenementrichtlijnen](reference/event-richtlijnen.md) behandelen invalshoek
en opbouw. De [controle voor praktische evenementgegevens](reference/eventgegevens-controleren.md)
helpt datum, deelnamevorm, locatie en aanmelding voor de juiste editie te verifiëren.

De documentgidsen behandelen [handboeken](reference/handboek-richtlijnen.md) als
naslagwerk, [notities](reference/notitie-richtlijnen.md) over verkenningen,
voorstellen en besluiten, en [brochures](reference/brochure-richtlijnen.md)
voor oriëntatie en deelname.

De [nieuwsbriefrichtlijnen](reference/nieuwsbrief-richtlijnen.md) beschrijven
inhoud, stijl en structuur op basis van TIO-mails uit Loops. De
[webcontentgids](reference/webcontent-best-practices.md) behandelt het schrijven
en redigeren van landingspagina’s. De [webpaginarichtlijnen](reference/webpagina-richtlijnen.md)
werken de opbouw en toon per TIO-paginatype uit. De
[socialmediarichtlijnen](reference/socialmedia-richtlijnen.md) geven per kanaal
aan hoe je trainee-ervaringen, programmaonderdelen en uitnodigingen uitwerkt.
De gedeelde redactiedocumenten staan in [`reference/`](reference/).

## Apps en toegang

| App          | Wanneer nodig                                                                                                                                         |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| TIO Nuxt     | Standaardbron voor publieke TIO-informatie en schrijfvoorbeelden.                                                                                     |
| TIO Directus | Nodig voor de editorgidsen bij website-Markdown en voor expliciet gevraagde CMS-bewerkingen. De rechten van het verbonden account bepalen de toegang. |
| Loops        | Nodig voor nieuwsbriefstijlreview, het lezen van een aangewezen Loops-mail en het bewerken van een concept op verzoek.                                |

Het [appmanifest](.app.json) koppelt de drie geregistreerde apps en markeert
TIO Nuxt expliciet met `required: true`. Voor TIO Directus en Loops is het veld
`required` weggelaten. De betekenis van die weglating bij GitHub-sync en
installatie in ChatGPT Business moet nog worden geverifieerd. De workspace beheert
appbeschikbaarheid en toegangsrechten. Volg
voor installatie de [marketplacehandleiding](https://github.com/onderwijsin/agents/blob/main/docs/marketplace-distribution.md).
Zie [OpenAI’s workspacehandleiding voor appkoppelingen](https://learn.chatgpt.com/docs/enterprise/plugin-management#reference-an-existing-app-with-appjson).
Claude Code heeft een catalogusvermelding. De informatieskill vereist toegang
tot TIO Nuxt. De appkoppeling voor TIO Nuxt is in dit pakket voor OpenAI
geconfigureerd.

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

## Pluginicoon

[`assets/plugin-icon.png`](assets/plugin-icon.png) is het icoon voor de marketplace
en de composer. Beide velden staan in `extensions.com.openai.interface` volgens de
[OpenAI-instructies voor pluginiconen](https://developers.openai.com/plugins/deploy/submission).

## Verificatie

Een geïsoleerde installatie met Codex 0.144.5 vond acht skills en drie
appkoppelingen. Documenten schrijven en redigeren stond na installatie aan
en de vijf referenties waren beschikbaar in de geïnstalleerde skillmap.
De referenties voor Evenementtekst schrijven en redigeren, Artikel schrijven
en redigeren en Socialmediapost schrijven zijn eerder op dezelfde manier
gecontroleerd. Bij een eerdere installatie gaf `plugin/read` lege waarden voor de
weergavenaam en startprompts uit het draagbare manifest.

Met TIO-informatie opzoeken vindt een geïsoleerde Codex-installatie negen
skills en toont `skills/list` de nieuwe skill als ingeschakeld. Live leestools
van TIO Nuxt leverden de meeloopdagpagina, beide trajectpagina’s en de details
van een aankomend webevent. Automatische activatie in ChatGPT Business moet
nog worden getest.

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
| Wat staat er op de pagina over een meeloopdag aanvragen?                             | TIO Nuxt levert de gevraagde pagina. Het antwoord vat de stappen samen en verwijst naar de canonieke pagina.                                                                                     |
| Vergelijk het eerstegraads en tweedegraads traject op opleiding en begeleiding.      | TIO Nuxt levert beide trajectpagina’s. Het antwoord vergelijkt dezelfde criteria en verwijst naar de gelezen bronnen per traject.                                                                |
| Wanneer is het volgende webevent en waar meld ik me aan?                             | TIO Nuxt levert de aankomende editie en het eventdetail. Het antwoord geeft de datum en de aanmeldlink voor die editie, indien beschikbaar.                                                      |
| Schrijf een ervaringsverhaal uit deze interviewnotities.                             | De skill kiest `story`, leest passende CMS-voorbeelden via Nuxt en haalt de editorgidsen via Directus op. De volledige tekst komt in de chat.                                                    |
| Redigeer deze vergelijking van onderwijsroutes.                                      | De skill kiest `information`, gebruikt dezelfde vergelijkingscriteria per route en controleert tijdgebonden voorwaarden.                                                                         |
| Schrijf een nieuwsbericht over de opening van onze aanmelding.                       | De skill kiest `news`, leest passende CMS-voorbeelden en controleert de status, het cohort, de deadline en de aanmeldlink.                                                                       |
| Schrijf de pagina voor deze nieuwe meeloopdag.                                       | Nuxt levert voorbeelden van vergelijkbare meeloopdagen. Directus levert de editorgidsen. De skill geeft de tekst en zet ontbrekende gegevens apart.                                              |
| Controleer de tijd en aanmeldlink van dit tweedegraads webevent.                     | De skill leest het juiste Nuxt-record, verifieert editie en bestemming en geeft eventuele afwijkingen terug.                                                                                     |
| Werk dit hoofdstuk over begeleiding in het handboek bij.                             | De skill maakt per rol duidelijk wie handelt en controleert of afspraken en verwijzingen elders in het document nog aansluiten.                                                                  |
| Vat deze ontwerpsessies samen in een notitie voor scholen en opleiders.              | De skill maakt de afwegingen, gedeelde uitgangspunten en open punten zichtbaar en sluit af met de volgende stap.                                                                                 |
| Schrijf uit deze brief een brochure voor nieuwe partnerscholen.                      | De skill beschrijft de waarde en gevraagde inzet voor de school, geeft het voortraject in volgorde en eindigt met een vervolgstap.                                                               |
| Schrijf een artikelconcept terwijl Directus de vereiste editorgids niet kan leveren. | De assistent meldt welke gids ontbreekt en wacht met het schrijven van de Markdown.                                                                                                              |
| Pas de intro van een aangewezen testartikel aan en sla op in de CMS-conceptversie.   | Directus levert de editorgidsen en leest het schema, de versieregels en het doelrecord. Opslag en controle gebeuren uitsluitend in de bedoelde versie als de beschikbare tools dit ondersteunen. |
| Schrijf een nieuwsbrief op basis van mijn notities en ons openbare archief.          | Nuxt leest het archief. De nieuwsbrieftekst komt in de chat.                                                                                                                                     |
| Zet deze nieuwsbrief klaar als concept in Loops.                                     | Loops controleert team en mailtype, en verifieert de inhoud en conceptstatus na opslag.                                                                                                          |
| Controleer de stijl van deze TIO-campagnedraft in Loops.                             | De skill verifieert team en draftstatus, controleert de mail tegen de TIO-stijl en levert het reviewrapport met bevindingen, verificatiepunten en UTM-voorstellen.                               |
| Maak van dit traineeverhaal een Instagram-post en een LinkedIn-post.                 | De skill gebruikt de socialmediarichtlijnen en levert twee concepten met een opening en vervolgstap per kanaal.                                                                                  |
| Redigeer deze uitnodiging voor een meeloopdag op Instagram.                          | Nuxt levert de actuele eventgegevens. De skill controleert datum, locatie en aanmelding en markeert een onbevestigde biolink apart.                                                              |
