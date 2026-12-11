---
title: "Schema markup valideren voor AI-zoekmachines: checklist"
description: "Valideer JSON-LD met de Rich Results Test en Schema Markup Validator, herstel de veelvoorkomende fouten en meet of AI-assistenten je pagina's echt citeren."
canonical: https://trackbase.ai/nl/blog/schema-markup-validation-checklist-for-ai-search
markdown: https://content.trackbase.ai/nl/blog/schema-markup-validation-checklist-for-ai-search.md
language: nl-NL
alternate_language: en
alternate: https://trackbase.ai/blog/schema-markup-validation-checklist-for-ai-search
alternate_markdown: https://content.trackbase.ai/blog/schema-markup-validation-checklist-for-ai-search.md
date_published: 2026-12-11
date_modified: 2026-12-11
author: "Bodrik Bakker"
author_url: https://trackbase.ai/blog/author/bodrik-bakker
publisher: Trackbase
publisher_url: https://trackbase.ai
category: "AI Visibility"
image: https://framerusercontent.com/images/9j0xZTnEaVi03dJIaBjJDTl7Fhc.png
word_count: 1152
reading_time_minutes: 5
---

# Schema markup valideren voor AI-zoekmachines: checklist

> Valideer JSON-LD met de Rich Results Test en Schema Markup Validator, herstel de veelvoorkomende fouten en meet of AI-assistenten je pagina's echt citeren.

*Door Bodrik Bakker · Gepubliceerd 2026-12-11 · Bijgewerkt 2026-12-11 · Oorspronkelijk artikel: https://trackbase.ai/nl/blog/schema-markup-validation-checklist-for-ai-search*

Je valideert [schema markup](https://trackbase.ai/nl/glossary/structured-data) voor AI-zoekmachines door elke belangrijke pagina door twee gratis tools te halen (de Rich Results Test van Google en de Schema Markup Validator), fouten en afwijkingen met de zichtbare tekst te herstellen en daarna te meten of AI-assistenten de pagina's daadwerkelijk citeren. Validatie bewijst dat je JSON-LD klopt. Het bewijst niet dat het helpt, dus de laatste stap is meten.

Op de prompts die Trackbase volgt, verwijzen ChatGPT en andere assistenten regelmatig naar de Rich Results Test en validator.schema.org wanneer gebruikers vragen hoe je via schema geciteerd wordt. Dit artikel maakt van die twee tools een herhaalbare checklist.

## Wat validatie wel en niet kan zeggen

Validatie beantwoordt één vraag: is deze markup correct opgebouwd en geschikt voor wat hij beweert te zijn? Het zegt niets over de vraag of een AI-model de markup gebruikt.

Wees eerlijk over het bewijs. In de documentatie over AI-functies in Google staat dat je geen speciale schema.org-markup nodig hebt om in AI Overviews of AI Mode te verschijnen, en dat gestructureerde data moet overeenkomen met de zichtbare tekst. Een [analyse van AI Ranked](https://airanked.ai/guides/schema-markup-for-ai-search) van een Ahrefs-onderzoek naar 1.885 pagina's die JSON-LD toevoegden, meldt een verandering in citaties van +2,4% in AI Mode en +2,2% in ChatGPT, beide statistisch niet te onderscheiden van nul. Dezelfde analyse citeert Fabrice Canel van Bing, die zegt dat schema de [LLM](https://trackbase.ai/nl/glossary/large-language-model)'s van Microsoft helpt content te begrijpen.

Schema is dus hygiëne en duidelijkheid over je entiteit, geen aan/uit-knop. Kapotte schema kan je wel rich results kosten en de zoekindexen verwarren waar AI-antwoorden op leunen. Daarom is een uur validatie per kwartaal de moeite waard.

## De twee tools en wanneer je welke gebruikt

| Tool | Wat het controleert | Gebruik het voor |
| --- | --- | --- |
| [Rich Results Test](https://search.google.com/test/rich-results) | Of Google de markup kan lezen en of de pagina in aanmerking komt voor rich results | Door Google ondersteunde types: Product, FAQ, Article, Organization, broodkruimels |
| [Schema Markup Validator](https://validator.schema.org/) | Of de markup het volledige schema.org-vocabulaire volgt, zonder Google-specifieke regels | Types die Google niet uitlicht, en syntaxis- en eigenschapsfouten in elke JSON-LD |

Draai beide. Een pagina kan de Rich Results Test halen en toch eigenschappen bevatten die niet in het vocabulaire bestaan, en de validator vertelt niet of Google de pagina geschikt vindt. Ze beantwoorden verschillende vragen.

Test de gerenderde pagina, niet alleen een geplakt fragment. Als je JSON-LD via JavaScript of een tag manager wordt toegevoegd, zegt een geslaagd fragment niets over wat crawlers ontvangen. Voer de live URL in.

## De validatiechecklist

Loop deze controles per paginatemplate langs, niet per pagina. Een fout in een template herhaalt zich op elke pagina die het gebruikt.

1.  **Syntaxis.** Eén geldig JSON-object of array per scriptblok. Komma's aan het eind en gekrulde aanhalingstekens zijn de meest voorkomende boosdoeners.

2.  **Verplichte eigenschappen.** Product heeft een naam en een aanbieding met prijs en valuta nodig; Article een kop, auteur en datums. Los eerst fouten op, daarna waarschuwingen.

3.  **Overeenkomst met zichtbare tekst.** Elke prijs, beoordeling, auteur en FAQ-antwoord in de markup moet op de pagina staan. Afwijkingen zijn precies waar de richtlijnen van Google voor waarschuwen.

4.  **Juiste datums.** `dateModified` mag alleen veranderen als de content verandert. Automatisch opgehoogde datums leren crawlers ze te wantrouwen.

5.  **Eén entiteit, één identiteit.** Organization-markup met een vaste `@id`, een logo en `sameAs`\-profielen moet overal op de site gelijk zijn.

6.  **Geen dubbelingen.** Een thema, een plugin en een handmatig fragment voegen vaak elk een eigen Organization- of Product-blok toe. Houd één bron aan.

7.  **De markup zit in de HTML die je serveert.** Bekijk de ruwe response, niet alleen de gerenderde DOM.

## Veelvoorkomende fouten en wat ze kosten

-   **Prijs of beschikbaarheid loopt niet gelijk met de pagina.** Typisch bij webshops waar de feed sneller bijwerkt dan het template. Een AI-assistent die een verouderde prijs noemt, verliest vertrouwen in je pagina.

-   **FAQPage op content die geen vraag-en-antwoord is.** Marketingtekst als FAQ markeren roept het afwijkingsprobleem hierboven op.

-   **Review- en ratingmarkup zonder echte reviews.** Zelf toegekende beoordelingen op je eigen organisatiepagina zijn tegen de richtlijnen van Google.

-   **Ontbrekende of generieke** `**author**`**.** Article-markup met "Admin" geeft geen entiteit om de content aan toe te schrijven.

-   **Meerdere tegenstrijdige Organization-blokken.** Het model ziet twee versies van je merk.

## Van geldig naar bewezen: meet het effect

Validatie is een poort. De echte vraag is of pagina's met schone schema vaker geciteerd worden. De eigen casestudy van Trackbase met webshop Spoelbakhuis is een bruikbare referentie: na een optimalisatie van gestructureerde data (JSON-LD) kwam de shop op #1 in de productlijst van ChatGPT voor de Quooker PRO3 Flex, tegen gemiddeld #5,2 daarvoor, gemeten met 20 koperprompts tussen 9 februari en 26 maart 2026 ([volledige casestudy](https://trackbase.ai/nl/case-studies/spoelbakhuis)). Dat is één klant en één wijziging tussen meerdere, dus zie het als signaal, niet als garantie.

Een praktische meetlus:

1.  Kies 10 tot 20 prompts waarop je pagina's geciteerd zouden moeten worden.

2.  Leg een nulmeting vast: welke pagina's worden geciteerd, in welke modellen, op welke positie.

3.  Herstel en valideer de schema en draai dezelfde prompts vier weken opnieuw.

4.  Vergelijk citaties en positie per pagina. De Page Tracker toont bezoeken van AI-crawlers en citaties per URL, naast de [crawleranalyse](https://trackbase.ai/nl/features/crawler-analytics).

Heb je geen tijd om de markup zelf te bouwen en te onderhouden, dan biedt Trackbase ook [automatisering van gestructureerde data](https://trackbase.ai/nl/features/structured-data) als add-on, en de [prijzen](https://trackbase.ai/nl/pricing) starten bij €49 per maand met 14 dagen gratis proberen. Wil je zien welke van je pagina's AI-modellen nu al citeren, draai dan de [gratis AI-zichtbaarheidscheck](https://trackbase.ai/nl/free-ai-visibility-checker).

Voor de kant van het genereren lees je [hoe je schema markup automatiseert zodat AI-assistenten je citeren](https://trackbase.ai/nl/blog/how-to-automate-schema-markup-for-ai-citations). Wat je als eerste oplost zodra je data binnen is, lees je in [hoe je content- en technische fixes prioriteert voor AI-aanbevelingen](https://trackbase.ai/nl/blog/how-to-prioritize-content-and-technical-fixes-for-ai-recommendations).

## Een kwartaalroutine voor teams en bureaus

Beheer je meerdere sites, maak validatie dan een terugkerende taak in plaats van een eenmalige audit:

-   Houd per klant een overzicht bij van paginatemplates (product, artikel, categorie, home, contact) met de schematypes die elk moet dragen.

-   Test één representatieve URL per template na elke release van thema, plugin of CMS.

-   Log fouten met de templatenaam, zodat één fix alle getroffen pagina's herstelt.

-   Controleer pagina's die citaties verloren opnieuw, want een kapot template is goedkoop uit te sluiten.

## FAQ

**Verhoogt schema markup het aantal AI-citaties?**Onafhankelijk bewijs is mager. Google zegt dat voor zijn AI-functies geen speciale markup nodig is, en een onderzoek met vergelijkingsgroepen dat AI Ranked aanhaalt vond geen meetbare stijging. Schema ondersteunt wel indexering, rich results en duidelijkheid over je entiteit, en Microsoft zegt dat het zijn LLM's helpt content te begrijpen.

**Welke tool gebruik ik: de Rich Results Test of de Schema Markup Validator?**Gebruik beide. De Rich Results Test laat zien of Google de markup voor rich results kan gebruiken. De Schema Markup Validator toetst de markup aan het volledige schema.org-vocabulaire, inclusief types die Google niet uitlicht.

**Hoe vaak moet ik mijn schema valideren?**Na elke wijziging van template, thema of plugin, en als kwartaalcontrole. Schema gaat meestal stuk doordat iemand de pagina aanpast, niet vanzelf.

---

**Over Trackbase.** Trackbase is een Nederlands AI-zichtbaarheidsplatform dat dagelijks meet hoe ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews en andere AI-modellen over je merk praten, en dat vertaalt naar een Visibility Score, Share of Voice en concrete acties. Meer op https://trackbase.ai/nl · Begrippenlijst: https://trackbase.ai/nl/glossary · Dit artikel in het Engels: https://trackbase.ai/blog/schema-markup-validation-checklist-for-ai-search
