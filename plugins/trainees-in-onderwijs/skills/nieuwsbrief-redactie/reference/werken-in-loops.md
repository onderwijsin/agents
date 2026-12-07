# Werken in Loops

Gebruik voor Loops uitsluitend de geauthenticeerde MCP-app. Kies met `teams`
het team **Trainees in onderwijs**, geef het geverifieerde team-ID mee en volg
`search` en `describe` voor de relevante endpoints. Behandel een Loops-link als
identificatie van de mail en gebruik de MCP-lookup. Voor LMX gebruik je
`loops-lmx` en de daarbij aangewezen specificaties. Meld een ontbrekende tool,
verbinding of toestemming en lever zo mogelijk de tekst in de chat.

## Lees een bestaande mail als bron

Zoek op het opgegeven ID of de mailingnaam binnen het TIO-team. Identificeer
de campagne, workflow met mailnode of transactionele mail en lees de bedoelde
versie. Controleer bij meerdere mogelijke versies welke de gebruiker bedoelt.
Verifieer de toegestane versie volgens de controles hieronder zodra de mail
ook de opslagbestemming is. Lees onderwerp, previewtekst, de hele inhoud en
relevante personalisatie. Bij chatredactie dient de Loops-mail als leesbron.
Gebruik voor bewerkingen de Loops-versie die bij het gekozen object hoort.
Het openbare Nuxt-archief is bruikbaar voor redactionele voorbeelden.

## Bereid een gevraagde opslag voor

Gebruik de TIO-mailingstijl en linkregels in het geïnstalleerde pakket van
`nieuwsbrief-style-review` binnen deze plugin. Lees daar ook de blokpatronen
voor aanwezige agenda-, icoon-, interview-, team- of gespreksblokken. Pas de
gewone TIO-indeling met header en vrije sectiekeuze toe. Gebruik de stijlregels
bij iedere eigen Loops-bewerking en voer de volledige reviewworkflow uit
wanneer de gebruiker die vraagt.

- **Nieuwe campagne.** Gebruik het TIO-starttemplate uit de mailingstijlgids
  als leesreferentie. Maak via `createCampaign` een afzonderlijke draft met
  een herkenbare nieuwe naam. Bewaar de campagne-ID en `emailMessageId`.
  Controleer `Draft` en vergelijk de IDs met de bron vóór je de inhoud invult.
  Gebruik de themebinding, header en toepasselijke stijl uit het template.
  Neem alleen afzender-, taal- en terugvalinstellingen over die bij de nieuwe
  mail passen. Vul de nieuwe inhoud, het onderwerp en de previewtekst in.
  Vervang voorbeeldinhoud door feiten uit de brief of geverifieerde bronnen.
  Laat doelgroeptoewijzing en planning bij de gebruiker.
- **Bestaande mail.** Verifieer de toegestane versie op het bovenliggende
  object. Een campagne staat op `Draft`. Een workflow staat op `Draft`,
  `Paused` of `PausedAndQueueing` en de `emailMessageId` hoort bij de bedoelde
  mailnode. Voor een transactionele mail gebruik je de bestaande
  `draftEmailMessageId`. Meld een ontbrekende of ongeschikte versie en lever
  zo mogelijk de tekst in de chat.

## Sla op en verifieer

1. Lees vóór iedere update het actuele doelobject en de email-message. Controleer
   status, versie en zo nodig workflowmailnode opnieuw. Schrijf alleen de
   gevraagde velden met `updateEmailMessage` en geef de actuele
   `contentRevisionId` mee als `expectedRevisionId`. Behoud bij bestaande
   mails de betekenis van variabelen, terugvalwaarden en instellingen buiten
   de wijziging. Pas stijlen en links op mailniveau aan. Gebruik de gedeelde
   themes en componenten als leesbron.
2. Haal bij een revisieconflict opnieuw op en controleer of de gevraagde
   wijziging nog veilig past bij de tussentijdse wijzigingen. Hervat een
   onderbroken aanmaak op de al aangemaakte draft. Controleer bij een onzekere
   uitkomst eerst of de draft of wijziging is opgeslagen. Wacht met herhalen
   tot de uitkomst vaststaat. Meld een aangemaakt concept met link als je het
   niet kon vullen.
3. Lees de opgeslagen inhoud en status terug. Controleer onderwerp, previewtekst,
   inhoud, spelling en de toepasselijke TIO-opmaak en links. Herstel afwijkingen
   binnen de gevraagde wijziging. Stop bij ontbrekende rechten, een aanhoudend
   conflict of een inhoudelijke keuze buiten de opdracht. Geef de geverifieerde
   conceptlink, werkelijk toegepaste wijzigingen en eventuele open punten terug.

Laat verzenden, inplannen, publiceren, workflowbeheer en doelgroepwijzigingen
bij de gebruiker. Gebruik voor een expliciet gevraagde testpreview de route in
`nieuwsbrief-style-review` met haar eigen status- en ontvangercontrole.
