---
slug: framer-ai-sok
page_id: post37
category: seo
date: 2026-12-26
date_modified: 2026-12-26
date_display: 26 december 2026
readtime: 7 min läsning
thumbnail: thumb-framer-ai-sok.svg
og_image: og-default.png
title: "Synas i ChatGPT och AI-sökning med Framer (2026)"
meta_title: "Synas i ChatGPT och AI-sökning med Framer (2026)"
description: "Så syns din Framer-sajt i ChatGPT, Google AI Overviews och Perplexity. Vilka robotar du släpper in, om llms.txt behövs och hur du skriver svar."
og_description: "Vilka robotar du ska släppa in, om llms.txt behövs och vad Google, OpenAI och Anthropic själva skriver."
excerpt: "Vilka robotar du ska släppa in, om llms.txt behövs och vad Google, OpenAI och Anthropic själva skriver."
intro: "Allt fler frågar en AI i stället för att klicka sig genom sökresultat. Råden om hur du syns där är många, och en del är rena gissningar. Vi har gått igenom vad Google, OpenAI, Anthropic och Perplexity själva dokumenterar och vad det betyder för en Framer-sajt."
related: framer-seo-guide, framer-strukturerad-data
faqs:
  - q: Hur syns min hemsida i ChatGPT?
    a: Tillåt roboten OAI-SearchBot i robots.txt, se till att sidorna går att läsa utan JavaScript och skriv tydliga svar på frågor som dina kunder ställer. Det ger dig en möjlighet att visas, men ingen kan garantera det.
  - q: Kan jag blockera AI-träning och ändå synas i AI-sökning?
    a: Ja. OpenAI och Anthropic har separata robotar för träning och sökning. Blockera GPTBot och ClaudeBot men tillåt OAI-SearchBot och Claude-SearchBot.
  - q: Behöver en Framer-sajt llms.txt?
    a: Nej. Google Sök ignorerar filen, och nyttan hos andra tjänster är osäker. Vill du ha en laddar du upp den under Files i Framers hostinginställningar, vilket kräver Pro eller Enterprise.
  - q: Är AEO något annat än SEO?
    a: AEO står för Answer Engine Optimization och handlar om att bli källa i AI-svar. Grunden är densamma som i SEO: sidor som går att hitta, läsa och lita på.
---

## Det korta svaret

För att synas i AI-sökning behöver din sajt vara öppen för tjänsternas sökrobotar, gå att läsa utan JavaScript och innehålla tydliga svar. Framer löser det mesta av tekniken. Innehållet och valet av robotar är ditt jobb.

> ### Viktigast att veta
> - **Google** kräver ingen särskild kod. Sidan ska vara indexerad och kunna visas med ett textutdrag.
> - **ChatGPT** hittar sidor med roboten `OAI-SearchBot`. Blockerar du den visas du inte i söksvaren.
> - **Träning och sökning** styrs av olika robotar. Du kan säga nej till det ena och ja till det andra.
> - **llms.txt** ignoreras av Google och har osäker effekt i övrigt.

## Hur AI-tjänsterna hittar din sida

AI-svar med källor bygger i regel på sökning. Tjänsten letar upp sidor, läser dem och länkar till några av dem. En sida som inte går att hitta eller läsa kan därför inte heller bli källa.

För Google gäller samma grund som i vanlig sökning. En sida måste vara indexerad och kunna visas med utdrag för att komma med i AI Overviews och AI Mode, och Google skriver i sin [guide om AI-optimering](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) att det inte krävs någon särskild markup.

ChatGPT, Claude och Perplexity använder egna robotar. Alla tre bolagen beskriver vilka de är och vad de gör: [OpenAI](https://developers.openai.com/api/docs/bots), [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-prevent-crawling) och [Perplexity](https://docs.perplexity.ai/guides/bots).

## Vad Framer redan gör åt dig

Tekniken är till stor del klar när du publicerar. Framer skapar sitemap och robots.txt automatiskt och förrenderar sidorna, så robotar som inte kör JavaScript får en färdig version att läsa.

Du behöver fortfarande skriva titel och beskrivning för varje sida, hålla ordning på rubrikerna och se till att viktiga sidor inte är dolda för sökmotorer. Hela genomgången finns i vår [guide till SEO i Framer](/blog/framer-seo-guide.html).

## Vilka robotar ska du släppa in?

Släpp in sökrobotarna om du vill synas. Träningsrobotarna är en separat fråga, och svaret beror på hur du ser på att ditt innehåll används för att träna modeller.

| Robot | Används till | Om du blockerar den |
| --- | --- | --- |
| `OAI-SearchBot` | Sökning i ChatGPT | Sajten visas inte i söksvaren, men kan dyka upp som navigeringslänk |
| `Claude-SearchBot` | Sökning i Claude | Synligheten kan minska |
| `PerplexityBot` | Sökning i Perplexity | Perplexity kan inte använda roboten för att visa och länka sajten |
| `GPTBot` | Träning hos OpenAI | Innehållet ska inte användas för träning. Sökningen styrs separat |
| `ClaudeBot` | Träning hos Anthropic | Framtida innehåll ska inte användas för träning |
| `Google-Extended` | Träning och vissa andra Google-produkter | Påverkar varken synlighet eller ranking i Google Sök |

Det finns också hämtningar som en användare själv sätter i gång, till exempel genom att klistra in din länk i chatten. `Claude-User` följer robots.txt. OpenAI skriver att reglerna kanske inte gäller för `ChatGPT-User`, och Perplexity att `Perplexity-User` i regel bortser från dem.

## Så lägger du in en egen robots.txt i Framer

Du behöver bara en egen fil om du vill blockera något. Den automatiska räcker för de flesta. Egna filer kräver Pro eller Enterprise.

- Skapa en textfil som heter `robots.txt`.
- Öppna **Site Settings**, gå till **Hosting** och sedan **Files**.
- Klicka på **Add**, ladda upp filen och sätt sökvägen till `/`.
- Publicera sajten.
- Öppna `dindomän.se/robots.txt` och kontrollera innehållet.

Din fil ersätter Framers helt. Titta därför på den automatiska filen först och ta med det du vill behålla, framför allt raden som pekar ut din sitemap.

För att säga nej till träning men ja till sökning lägger du in två rader per robot:

- `User-agent: GPTBot` och på nästa rad `Disallow: /`
- `User-agent: ClaudeBot` och på nästa rad `Disallow: /`
- `User-agent: Google-Extended` och på nästa rad `Disallow: /`

OpenAI skriver att en ändring kan ta ungefär ett dygn att slå igenom i sökningen.

## Behöver du llms.txt?

Nej, men den skadar inte. En llms.txt är en textfil i roten som sammanfattar sajten för språkmodeller. I Framer laddar du upp den på samma sätt som robots.txt.

Uppgifterna om nyttan går isär. Google skriver att Sök ignorerar filen. Framers hjälpsida uppger att OpenAI, Claude och Perplexity använder den, men vi hittar inget om det i de sidor om robotar som bolagen själva publicerar.

Vår bedömning är att den är billig att göra och ska komma sist på listan. Vi har själva en på `framerexpert.se/llms.txt`, och vi räknar inte med att den avgör något.

## Skriv så att svaret går att lyfta ut

Här slutar dokumentationen och vår bedömning tar vid. Ingen av tjänsterna har publicerat ett recept för att bli citerad, men de här vanorna gör texten lättare att använda som källa, och bättre för läsaren:

- **Svara direkt under rubriken.** Förklara efteråt.
- **Skriv ut siffror, datum och villkor.** "Från 25 000 kr i december 2026" går att citera. "Prisvärt" gör det inte.
- **Låt varje avsnitt stå för sig självt.** Upprepa vad det gäller i stället för att skriva "som vi nämnde ovan".
- **Håll fakta i text.** Ett pris som bara finns i en bild är svårare att hitta.
- **Visa vem som står bakom och när sidan uppdaterades.**
- **Ha något eget.** Egna priser, mätningar och erfarenheter finns inte redan på hundra andra sidor.

En vanlig svaghet på företagssajter är att det viktigaste saknas i klartext: vad ni gör, för vem, var och vad det kostar. Börja där.

## Hjälper strukturerad data?

Den är inte ett krav. Google skriver uttryckligen att strukturerad data inte behövs för de generativa AI-funktionerna. Den fyller fortfarande en uppgift i vanlig sökning, för de typer av utökade resultat som Google stöder.

Ett råd har blivit gammalt. Google slutade visa utfällbara FAQ-resultat i maj 2026, så `FAQPage` ger inte längre större plats i Google. Frågor och svar på sidan kan ändå vara värda att ha för läsarens skull. Hur du lägger in schema går vi igenom i [artikeln om strukturerad data i Framer](/blog/framer-strukturerad-data.html).

## Så följer du upp

Du får ingen exakt siffra på hur ofta du nämns, men tre källor tillsammans ger en rimlig bild:

- **Trafikkällor.** Leta efter `chatgpt.com`, `perplexity.ai` och `claude.ai` i ditt analysverktyg.
- **Egna frågor.** Skriv ner tio frågor som en kund skulle ställa. Ställ dem en gång i månaden och notera vilka källor som visas.
- **Search Console.** Kontrollera att sidorna är indexerade och att sajten inte är bortvald i inställningen för generativ AI.

Svaren varierar mellan gånger och användare, så jämför över flera månader. Framer har också en gratis [AEO-skanner](https://www.framer.com/aeo). Poängen bygger på Framers egen metod, och de beskriver den själva som vägledning.

## Vanliga frågor

### Hur syns min hemsida i ChatGPT?

Tillåt roboten OAI-SearchBot i robots.txt, se till att sidorna går att läsa utan JavaScript och skriv tydliga svar på frågor som dina kunder ställer. Det ger dig en möjlighet att visas, men ingen kan garantera det.

### Kan jag blockera AI-träning och ändå synas i AI-sökning?

Ja. OpenAI och Anthropic har separata robotar för träning och sökning. Blockera GPTBot och ClaudeBot men tillåt OAI-SearchBot och Claude-SearchBot.

### Behöver en Framer-sajt llms.txt?

Nej. Google Sök ignorerar filen, och nyttan hos andra tjänster är osäker. Vill du ha en laddar du upp den under Files i Framers hostinginställningar, vilket kräver Pro eller Enterprise.

### Är AEO något annat än SEO?

AEO står för Answer Engine Optimization och handlar om att bli källa i AI-svar. Grunden är densamma som i SEO: sidor som går att hitta, läsa och lita på.

## Sammanfattning

Håll sökrobotarna välkomna, se till att varje sida är indexerad och skriv svar som går att förstå utan resten av texten. Lägg tiden på innehållet före llms.txt och extra schema. Börja med att gå igenom sajten mot vår [SEO-checklista för Framer](/blog/framer-seo-checklista.html), eftersom samma grund bär både vanlig sökning och AI-svar.
