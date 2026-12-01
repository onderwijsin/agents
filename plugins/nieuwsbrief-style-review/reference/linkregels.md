# Gedeelde linkregels

Deze regels gelden voor beide teams en voor campagnes, workflowmails en
transactionele drafts.

## UTM-01 — Domeinen en parameters

Controleer alle uitgaande HTTP(S)-linkbestemmingen, inclusief knoppen, gekoppelde
afbeeldingen en links in gebruikte componenten. Parse de URL en vergelijk de
hostname zonder hoofdlettergevoeligheid. Een interne hostname is exact een van
de volgende domeinen of eindigt op een punt gevolgd door dat domein.

- `traineesinonderwijs.nl`
- `onderwijsin.nl`
- `onderwijsloket.com`

Zo valt `www.onderwijsin.nl` binnen de regel en `neponderwijsin.nl` of
`onderwijsin.nl.example.org` erbuiten. Gebruik geen losse substringmatch op de URL.

Elke interne link moet UTM-parameters hebben. Controleer ook bestaande
UTM-links naar externe domeinen. Externe links zonder UTM-parameters hoeven
geen UTM-parameters te krijgen.

Elke UTM-link heeft precies deze vier UTM-parameters, elk één keer met een
niet-lege waarde.

| Parameter      | Verplichte waarde                                                                                                       |
| -------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `utm_source`   | `newsletter-oi` voor Onderwijs in, `newsletter-tio` voor Trainees in onderwijs. Het team van de mail bepaalt de waarde. |
| `utm_medium`   | Altijd `loops`.                                                                                                         |
| `utm_campaign` | De editie van de mail, bijvoorbeeld `deep-dive-2` of `netwerk-nieuwsbrief-13`.                                          |
| `utm_content`  | Een herkenbare naam voor het specifieke blok, bijvoorbeeld `verhaal-karim`, `plan-een-afspraak` of `introductie`.       |

Gebruik één `utm_campaign` voor alle UTM-links in de mail. Sluit zo nauw
mogelijk aan bij de campagnenaam in Loops. Ontbreekt een campagnenaam, gebruik dan
de naam van de mail als die de editie identificeert. Behoud een bestaande waarde
als die bij de editie past. Vraag om de editienaam als die onbekend blijft.

Kies voor `utm_content` een waarde waaraan iemand kan herkennen in welk blok
van de mail is geklikt. Links binnen hetzelfde blok mogen dezelfde waarde delen.
Kies onderscheidende waarden voor verschillende blokken.

Vervang spaties in UTM-waarden door koppeltekens, ook als ze in de URL als
`+` of `%20` zijn weergegeven.

## UTM-02 — Correcties en verificatie

Toon per afwijkende link de locatie en concrete voorgestelde URL. Corrigeer na
toestemming de UTM-waarden, verwijder dubbele en overtollige UTM-parameters en
vul de ontbrekende aan. Behoud het pad, overige queryparameters, fragmenten
en personalisatie, inclusief hun bestaande URL-encoding. Gebruik `?` of `&`
volgens de bestaande query. Escape `&` als `&amp;` bij serialisatie naar LMX.

Controleer bij dynamische bestemmingen de beschikbare expressie en veilige
voorbeeldwaarden zonder persoonsgegevens. Kan het domein of de uiteindelijke
query niet worden vastgesteld, meld de link als niet verifieerbaar en vraag om
de ontbrekende informatie; verzin geen bestemming en beschadig geen variabelen.
Wijzig gedeelde componenten nooit om een link lokaal te corrigeren: rapporteer
zulke punten voor handmatige oplossing als een veilige mailgebonden wijziging
niet beschikbaar is. Verifieer na opslaan opnieuw alle toepasselijke links.
