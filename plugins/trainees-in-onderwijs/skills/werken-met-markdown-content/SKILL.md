---
name: werken-met-markdown-content
description: Schrijf of redigeer Markdown voor de website van Trainees in onderwijs, zoals een artikel, eventtekst of webpagina. Haal vóór het schrijven of redigeren altijd de relevante Markdown Editor-gidsen op via TIO Directus, ook als je de tekst in de chat oplevert.
license: MIT
compatibility: Vereist leesrechten op de Markdown Editor-gidsen via TIO Directus en toegang tot TIO Nuxt voor CMS-voorbeelden bij nieuwe content.
---

# Werken met Markdown-content

1. Bepaal voor welk websiteveld je schrijft, bijvoorbeeld `articles.body` voor
   een artikel. Raadpleeg zo nodig het veldschema via TIO Directus.
2. Haal voor elke opdracht vóór het schrijven of redigeren altijd
   `working-with-markdown-editor` op via TIO Directus. Gebruik de
   MCP-promptfunctie als die beschikbaar is. Anders lees je via Directus
   `items` met `action: read` de collectie `ai_prompts`, gefilterd op de
   exacte `name` en `archived: false`. Vraag `system_prompt` op.
3. Volg de route in de opgehaalde gids en lees via dezelfde MCP ook alle
   vervolggidsen die het veld en de taak vereisen. Ontbreekt een vereiste
   gids of de toegang ertoe, meld welke gids je nodig hebt en wacht met het
   schrijven of redigeren van de Markdown.
4. Haal bij elk nieuw item vóór het schrijven altijd gepubliceerde
   CMS-voorbeelden op via TIO Nuxt, ook bij oplevering in de chat. Volg
   `tio-mcp-gebruiken` en lees de volledige tekst van passende voorbeelden
   voor het contenttype, de doelgroep en de lezersvraag. Gebruik voor een
   actuele voorwaarde of datum de bron voor het juiste traject en de
   bedoelde editie. Meld het als je na verbreden geen passend voorbeeld
   vindt of als de bron onbereikbaar is.
   Gebruik `tio-mcp-gebruiken` ook als je bij redactie feiten of verwijzingen
   moet controleren.
5. Schrijf en controleer de tekst aan de hand van de opgehaalde gidsen. Lever de
   Markdown standaard in de chat. Volg bij expliciet gevraagde CMS-opslag
   de opslagroute uit `tio-mcp-gebruiken`.
