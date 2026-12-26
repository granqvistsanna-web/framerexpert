---
slug: framer-agent-prompter
page_id: post36
category: tips
date: 2026-12-26
date_modified: 2026-12-26
date_display: 26 december 2026
readtime: 6 min läsning
thumbnail: thumb-framer-prompter.svg
og_image: og-default.png
title: "Prompter för Framer AI (2026): Så får du agenten att bygga rätt"
meta_title: "Prompter för Framer AI (2026): Mall och exempel"
description: "Så skriver du prompter till Framers AI-agent. En mall att kopiera, vaga prompter jämförda med tydliga, fem färdiga exempel och tips som sparar krediter."
og_description: "En mall att kopiera, fem färdiga exempel och vanorna som ger färre omtag och sparar krediter."
excerpt: "En mall att kopiera, fem färdiga exempel och vanorna som ger färre omtag och sparar krediter."
intro: "Framers AI-agent bygger det du ber om, och gissar resten. Den här guiden visar hur du skriver instruktioner som lämnar mindre åt gissningar, med en mall och färdiga prompter på svenska."
related: framer-ai, framer-claude-code
faqs:
  - q: Kan jag skriva prompter på svenska till Framers agent?
    a: Ja, det går bra att skriva på svenska. Behåll Framers engelska namn på funktioner, som desktop, tablet, phone och Skills, så att det inte råder tvekan om vad du menar.
  - q: Hur lång ska en prompt vara?
    a: Så lång som besluten kräver. Två till fem meningar räcker ofta för en sektion. Färdiga texter får gärna vara längre, eftersom agenten då slipper hitta på innehåll.
  - q: Vad är en Skill i Framer?
    a: En Skill är en sparad instruktion som agenten kan återanvända, till exempel regler för designsystem eller tonläge. Du kör den i chatten med ett kommando.
  - q: Vad gör jag om agenten ändrar fel sak?
    a: Markera rätt sektion på canvasen och skriv vad som ska lämnas orört innan du försöker igen. Gör större ändringar på en branch, så påverkas inte huvudversionen.
---

## Vad en bra prompt innehåller

En bra prompt säger vad som ska byggas, vad det ska innehålla, hur det ska se ut och vad som inte får ändras. Agenten fyller i allt du utelämnar med egna gissningar, och det är gissningarna som brukar kosta en extra runda.

> ### Mall att kopiera
> - **Vad:** vilken sektion eller vilket element det gäller
> - **Innehåll:** färdiga texter, antal kort eller frågor
> - **Layout:** kolumner, ordning och justering
> - **Stil:** vilka av projektets stilar och komponenter som ska användas
> - **Rör inte:** det som ska vara kvar som det är
> - **Klart när:** det du tänker kontrollera

Du behöver inte fylla i alla sex varje gång. För en liten ändring räcker ofta *vad* och *rör inte*.

## Bygg en sektion i taget

Framer rekommenderar att du börjar med en sektion i stället för en hel sida. En sektion är lättare att granska, och ett missförstånd hinner inte sprida sig till resten av sidan.

Agenten finns under **Agent** i panelen till höger. Markera sektionen på canvasen innan du skriver nästa prompt, så håller sig agenten till det markerade området. Starta en ny chatt när du byter uppgift.

## Från vag till tydlig prompt

Skillnaden är sällan längden. Den tydliga versionen innehåller beslut som den vaga lämnar över till agenten.

| Vag prompt | Tydligare prompt |
| --- | --- |
| Gör en snygg hero | Skapa en mörk hero med centrerad rubrik, två rader grå stödtext och en primär knapp. Använd projektets textstilar. |
| Lägg till priser | Lägg till tre priskort i en rad: Bas, Plus och Premium. Fyra punkter per kort. Markera Plus som mest valt. |
| Fixa mobilen | Lägg priskorten under varandra på phone och ge knapparna full bredd. Ändra inget på desktop eller tablet. |
| Förbättra texten | Korta ingressen till högst två meningar. Behåll produktnamn, priser och länkar exakt som de är. |
| Lägg till animation | Låt korten tona in en gång när de syns. Använd samma tid och easing som i sektionen ovanför. |

## Visa i stället för att beskriva

En referens säger mer än en rad adjektiv. Agenten tar emot skärmdumpar, wireframes och handritade skisser, och Framer råder dig att bifoga riktiga logotyper och produktbilder i stället för att låta den hitta på platshållare.

Vill du återskapa en interaktion bifogar du både en skärmdump och en länk till en sida där den finns. Bilden visar utseendet, och länken ger sammanhang om rörelsen.

Med `@` pekar du på sidor, CMS-samlingar, stilar och tillgångar i projektet:

*Skapa en sektion med tre kundcase från @Case. Följ kortens stil på @Tjänster, med samma avstånd och hörnradie. Skapa inga nya färger.*

## Skriv vad agenten inte får röra

Gränsen är den del av prompten som flest glömmer. En mening räcker ofta:

*Ändra bara den markerade sektionen. Behåll texter, länkar, CMS-kopplingar och komponenter som de är.*

Det är särskilt viktigt för CMS-innehåll. Om agenten ersätter ett kopplat fält med vanlig text ser sidan rätt ut, men den slutar uppdateras när någon ändrar i CMS:et.

## Spara återkommande regler som Skills

Skriver du samma regler om och om igen ska de ligga i en Skill. Det är en sparad instruktion med namn, beskrivning och innehåll, som du kör i chatten med ett kommando, till exempel `/design-system`.

Framers råd för Skills går att sammanfatta så här:

- Skriv **must** för krav, **prefer** för förstahandsval och **can** där agenten får välja.
- Håll dig till en regel per punkt och ett jobb per Skill.
- Skriv vad som ska lämnas orört och hur agenten ska kontrollera sitt arbete.
- Testa på minst två riktiga uppgifter innan du litar på den.

En första Skill kan vara så här kort: *Använd alltid projektets text- och färgstilar. Skapa en ny komponent bara om ingen befintlig passar. Kontrollera desktop, tablet och phone innan du är klar.*

## Välj modell efter uppgift

Framers agent låter dig välja mellan modeller från bland annat OpenAI och Anthropic. Framer beskriver till exempel GPT 6 Luna som lämplig för rutinmässiga innehållsändringar, Sonnet 5 för layout och vardagliga ändringar och Fable 5 för kodkomponenter och detaljerade effekter. Listan ändras ofta, så utgå från det som står i modellväljaren.

Två inställningar till påverkar resultatet. **Reasoning** styr hur mycket modellen planerar innan den bygger: låg nivå räcker för små ändringar, högre passar när flera ändringar hänger ihop. **Fast Mode** ger snabbare svar men kan dra mer krediter.

## Fem prompter för vanliga jobb

Byt ut detaljerna mot dina egna.

### FAQ-sektion

*Skapa en FAQ-sektion under priserna med de sex frågor och svar jag klistrar in nedan. En fråga per rad, svaret öppnas vid klick. Använd rubrikstilen från sektionen ovanför. Skriv inte om svaren.*

### Mobilanpassning

*Granska sidan på phone. Lista text som klipps, element som går utanför skärmen och knappar som är svåra att träffa. Rätta dem utan att ändra desktop.*

### Titlar och beskrivningar

*Föreslå titel på högst 60 tecken och beskrivning på högst 155 tecken för varje sida. Visa förslagen i en lista först. Ändra ingenting förrän jag har godkänt dem.*

### Texter i CMS:et

*Gå igenom posterna i @Nyheter och lista dem som saknar ingress. Föreslå en ingress på två meningar per post, bara utifrån det som står i artikeln.*

### Länkgranskning

*Kontrollera alla länkar i menyn, sidfoten och knapparna. Lista de som saknar mål eller leder fel. Rätta inget ännu.*

Tre av fem ber om en lista före ändringen. Det kostar ett extra steg men gör att du kan säga nej innan något har hänt på canvasen.

## Håll nere krediterna

Varje prompt drar olika mycket beroende på modell, sammanhang och hur stort jobbet är. Basic ger 1 000 AI-krediter i månaden och Pro 3 000, och oanvända krediter följer inte med till nästa period.

Du sparar mest på att slippa göra om. Markera det du vill ändra, skriv vad som ska vara orört, byt chatt när du byter uppgift och granska resultatet innan du ber om nästa sak. Är det en enda marginal som är fel går det oftast fortare att ändra den själv.

Har du en stor och upprepad uppgift kan det passa bättre att [styra Framer från Claude Code](/blog/framer-claude-code.html), där användningen räknas mot din plan hos Claude i stället.

## Granska innan du publicerar

Titta på varje brytpunkt, klicka på alla länkar och läs texterna ord för ord. Agenten kan skriva saker om ditt företag som låter rimliga men inte stämmer. Kontrollera också rubrikordning och kontrast. Vår [guide om tillgänglighet i Framer](/framer-tillganglighet.html) visar vad du behöver testa för hand.

## Vanliga frågor

### Kan jag skriva prompter på svenska till Framers agent?

Ja, det går bra att skriva på svenska. Behåll Framers engelska namn på funktioner, som desktop, tablet, phone och Skills, så att det inte råder tvekan om vad du menar.

### Hur lång ska en prompt vara?

Så lång som besluten kräver. Två till fem meningar räcker ofta för en sektion. Färdiga texter får gärna vara längre, eftersom agenten då slipper hitta på innehåll.

### Vad är en Skill i Framer?

En Skill är en sparad instruktion som agenten kan återanvända, till exempel regler för designsystem eller tonläge. Du kör den i chatten med ett kommando.

### Vad gör jag om agenten ändrar fel sak?

Markera rätt sektion på canvasen och skriv vad som ska lämnas orört innan du försöker igen. Gör större ändringar på en branch, så påverkas inte huvudversionen.

## Sammanfattning

Ge agenten en sektion i taget, färdigt innehåll och en tydlig gräns för vad som ska lämnas orört. Använd referenser när utseendet är viktigt och spara regler du upprepar som Skills. Vill du veta mer om vad agenten klarar i stort börjar du med [översikten över Framers AI](/framer-ai.html), och Framers egna råd finns i [hjälpartikeln om agenten](https://www.framer.com/help/articles/how-to-use-agents/).
