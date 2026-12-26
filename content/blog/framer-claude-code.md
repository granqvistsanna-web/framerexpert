---
slug: framer-claude-code
page_id: post35
category: tips
date: 2026-12-26
date_modified: 2026-12-26
date_display: 26 december 2026
readtime: 5 min läsning
thumbnail: thumb-framer-claude-code.svg
og_image: og-default.png
title: "Koppla Claude Code till Framer (2026): Steg för steg med Framer MCP"
meta_title: "Koppla Claude Code till Framer (2026): Så gör du med MCP"
description: "Koppla Claude Code till Framer med tre kommandon. Så fungerar Framer MCP, vad du kan be om, vad det kostar och hur du skyddar en sajt som är live."
og_description: "Tre kommandon, en säker första uppgift och reglerna som skyddar en sajt som redan är live."
excerpt: "Tre kommandon, en säker första uppgift och reglerna som skyddar en sajt som redan är live."
intro: "Med Framers officiella MCP-server kan Claude Code arbeta direkt i dina Framer-projekt. Kopplingen tar några minuter. Det som kräver eftertanke är vad du låter agenten ändra, särskilt i en sajt som redan har besökare."
related: framer-ai, framer-agent-prompter
faqs:
  - q: Behöver jag kunna koda för att koppla Claude Code till Framer?
    a: Nej, men du behöver kunna klistra in kommandon i en terminal. Vill du slippa terminalen kan du ansluta Framer i Claude-appen via Claude Directory.
  - q: Drar Claude Code Framers AI-krediter?
    a: Framer skriver att AI-användningen följer planen eller krediterna hos den agent du ansluter. Det är alltså din plan hos Claude som räknas. Framers MCP-server är gratis under förhandsperioden.
  - q: Kan Claude Code publicera min Framer-sajt?
    a: Ja, om du uttryckligen ber om det. Annars ligger ändringarna kvar i projektet tills någon publicerar.
  - q: Måste Framer vara öppet?
    a: Nej. Agenten arbetar i projektet även när editorn är stängd. Öppna Framer när du ska granska resultatet.
---

## Vad kopplingen ger dig

Med Framer MCP kan Claude Code läsa och ändra dina Framer-projekt direkt, utan att du klistrar in något för hand. MCP är ett öppet protokoll som låter AI-verktyg använda andra tjänster, och Framer driver en egen officiell server för det.

Claude kan skapa sidor, ändra layouten på desktop, tablet och phone, fylla CMS-samlingar och granska rubriker, metadata och alt-texter. Den återanvänder projektets stilar och komponenter om du ber om det, och allt den gör går att redigera på canvasen efteråt.

Framer har också en egen AI-agent i editorn, som vi beskriver i [översikten över Framers AI](/framer-ai.html). De två passar för olika saker:

| | Claude Code via Framer MCP | Framers inbyggda agent |
| --- | --- | --- |
| Var du arbetar | I terminalen, editorn kan vara stängd | I Framer, bredvid canvasen |
| Vad den kommer åt | Framer plus dina filer, skript och andra anslutna tjänster | Framer-projektet, det du bifogar och de tjänster du kopplat i Framer |
| Vad som förbrukas | Din plan hos Claude | Framers AI-krediter |
| Passar bäst för | Import, massändringar, granskningar | Design och justeringar där du vill se resultatet direkt |

## Så kopplar du Claude Code till Framer

Du behöver Claude Code installerat och ett Framer-konto med tillgång till projektet. Kör sedan kommandona i terminalen i den här ordningen:

- **Lägg till servern:** `claude mcp add --transport http --scope user framer https://mcp.framer.com/mcp` (`--scope user` gör att Framer finns i alla dina Claude Code-projekt)
- **Logga in:** `claude mcp login framer`. Webbläsaren öppnas och du godkänner åtkomsten. Stäng fönstret när det står "Authentication complete".
- **Kontrollera:** `claude mcp list`. Framer ska visas som anslutet.
- **Starta om:** öppna en ny Claude Code-session så att verktygen läses in.

Använder du Claude-appen i stället för terminalen installerar du Framer från [Claude Directory](https://claude.ai/directory/framer) och väljer **Connect to Claude**.

> ### Har du följt en äldre guide?
> Framer har stängt sitt lokala kommandoradsverktyg `@framer/agent`, enligt [paketets sida på npm](https://www.npmjs.com/package/@framer/agent). Instruktioner som bygger på det fungerar inte längre. Använd MCP-servern i stället.

## Codex, Cursor och andra verktyg

Samma server fungerar i andra AI-verktyg, så länge de stöder Streamable HTTP och inloggning med OAuth.

- **Codex:** kör `codex mcp add framer --url https://mcp.framer.com/mcp`, logga in och kontrollera med `codex mcp list`.
- **Cursor:** välj **Add to Cursor** i Cursor Marketplace, eller lägg till en server för hand med namnet `framer`, typen Streamable HTTP och adressen ovan.

Framer har fler guider, bland annat för VS Code och Windsurf, i [hjälpartikeln om att komma igång med Framer MCP](https://www.framer.com/help/articles/getting-started-with-framer-mcp/).

## Börja med uppgifter som bara läser

Låt första uppdraget vara något som inte ändrar projektet. Då ser du att kopplingen fungerar och att rätt projekt öppnas. Skicka alltid med hela projektlänken, eftersom projektets namn inte räcker.

- *Lista CMS-samlingarna i det här projektet och vilka fält de har: [projektlänk]. Ändra ingenting.*
- *Gå igenom alla sidor och lista dem som saknar titel, beskrivning eller H1. Ändra ingenting.*
- *Hitta bilder utan alt-text på startsidan och föreslå texter på svenska. Vänta med att lägga in dem.*

Gå sedan vidare till en liten ändring som är lätt att kontrollera:

- *Skapa en branch som heter metadata. Lägg in titlarna och beskrivningarna vi kom överens om, bara på de tre sidorna i listan. Publicera inte.*

Den stora vinsten kommer när uppgiften är lång och enformig, som att föra över hundra artiklar från ett kalkylark till CMS:et. Bygg samlingen först, importera två eller tre poster och granska dem innan resten körs. Hur du planerar fälten går vi igenom i [Framer CMS i praktiken](/blog/framer-cms-i-praktiken.html).

## Arbeta säkert i en sajt som är live

Agenten har samma behörighet som kontot du loggade in med. Kan du ändra startsidan kan den också göra det. Fem vanor minskar risken:

- **Arbeta på en branch.** Be om det uttryckligen i prompten och kontrollera i Framer att ändringarna hamnade där. Framer listar branches i Pro, inte i Basic.
- **Avgränsa uppdraget.** Skriv vilken sida eller samling som får ändras och att resten ska lämnas orört.
- **Dölj i stället för att radera.** Ett dolt lager går att ta fram igen. Be om en lista innan något tas bort.
- **Var försiktig med delade komponenter.** En ändring i menyn eller en knapp syns överallt där komponenten används.
- **Publicera själv.** Agenten kan publicera om du ber om det. Behåll det steget tills du har granskat alla brytpunkter.

Har du Basic och saknar branches kan du testa större ändringar i en kopia av projektet först.

## Om det inte fungerar

De flesta fel sitter i inloggningen eller i länken. Kontrollera i den här ordningen:

- **Framer visas inte som anslutet.** Se över adressen tecken för tecken och kör inloggningen igen.
- **Du stängde webbläsaren för tidigt.** Kör `claude mcp login framer` en gång till.
- **Agenten hittar inte projektet.** Ge den hela projektlänken och kontrollera att du loggade in med ett konto som har tillgång.
- **Kopplingen stoppas på jobbet.** Din organisation kan kräva att en administratör godkänner MCP-anslutningar.

## Vad det kostar

Framers MCP-server är märkt som förhandsversion och är gratis under den perioden, enligt prissidan i december 2026. AI-användningen räknas mot din plan hos det verktyg du kör, alltså Claude om du använder Claude Code.

Villkoren kan ändras när förhandsperioden är slut. Kontrollera prissidan innan du bygger in kopplingen i ett arbetsflöde som en kund betalar för.

## Vanliga frågor

### Behöver jag kunna koda för att koppla Claude Code till Framer?

Nej, men du behöver kunna klistra in kommandon i en terminal. Vill du slippa terminalen kan du ansluta Framer i Claude-appen via Claude Directory.

### Drar Claude Code Framers AI-krediter?

Framer skriver att AI-användningen följer planen eller krediterna hos den agent du ansluter. Det är alltså din plan hos Claude som räknas. Framers MCP-server är gratis under förhandsperioden.

### Kan Claude Code publicera min Framer-sajt?

Ja, om du uttryckligen ber om det. Annars ligger ändringarna kvar i projektet tills någon publicerar.

### Måste Framer vara öppet?

Nej. Agenten arbetar i projektet även när editorn är stängd. Öppna Framer när du ska granska resultatet.

## Sammanfattning

Tre kommandon räcker för att koppla Claude Code till Framer: lägg till servern, logga in och kontrollera anslutningen. Börja med en granskning som inte ändrar något, arbeta sedan på en branch med ett tydligt avgränsat uppdrag och publicera själv. Nästa steg är att bli bättre på själva instruktionerna, och det går vi igenom i [guiden om att skriva prompter till Framers agent](/blog/framer-agent-prompter.html).
