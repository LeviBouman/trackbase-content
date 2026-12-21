---
title: "Zo krijg je je producten in ChatGPT Shopping"
description: "Een praktische gids om producten in ChatGPT Shopping te krijgen: crawlertoegang, Shopify Catalog of productfeed, gestructureerde data en meten wat ChatGPT echt toont."
canonical: https://trackbase.ai/nl/blog/how-to-get-products-shown-in-chatgpt-shopping
markdown: https://content.trackbase.ai/nl/blog/how-to-get-products-shown-in-chatgpt-shopping.md
language: nl-NL
alternate_language: en
alternate: https://trackbase.ai/blog/how-to-get-products-shown-in-chatgpt-shopping
alternate_markdown: https://content.trackbase.ai/blog/how-to-get-products-shown-in-chatgpt-shopping.md
date_published: 2026-12-21
date_modified: 2026-12-21
author: "Levi Bouman"
author_url: https://trackbase.ai/blog/author/levi-bouman
publisher: Trackbase
publisher_url: https://trackbase.ai
category: "AI Visibility"
image: https://framerusercontent.com/images/WBL5GjOFkHuJllUMM5dBVAYDbLI.png
word_count: 1108
reading_time_minutes: 5
---

# Zo krijg je je producten in ChatGPT Shopping

> Een praktische gids om producten in ChatGPT Shopping te krijgen: crawlertoegang, Shopify Catalog of productfeed, gestructureerde data en meten wat ChatGPT echt toont.

*Door Levi Bouman · Gepubliceerd 2026-12-21 · Bijgewerkt 2026-12-21 · Oorspronkelijk artikel: https://trackbase.ai/nl/blog/how-to-get-products-shown-in-chatgpt-shopping*

Om je producten in [ChatGPT Shopping](https://trackbase.ai/nl/glossary/chatgpt-shopping) te krijgen, zorg je dat de crawler van OpenAI je site kan bereiken, geef je ChatGPT schone, gestructureerde productdata (via Shopify Catalog of een directe productfeed) en houd je prijs en beschikbaarheid kloppend. Plaatsing kun je hier niet kopen: volgens OpenAI worden aanbieders gerangschikt op onder meer beschikbaarheid, prijs, kwaliteit en of je de maker of primaire verkoper bent. Meet daarna wat er daadwerkelijk getoond wordt, want eenmaal gelist zijn is iets anders dan aanbevolen worden op jouw prompts.

## Hoe ChatGPT Shopping bepaalt wat te tonen

Op de helppagina over [winkelen met ChatGPT-zoekopdrachten](https://help.openai.com/en/articles/11128490-shopping-with-chatgpt-search) legt OpenAI uit dat ChatGPT kijkt naar je vraag en context (zoals geheugen en aangepaste instructies), naar gestructureerde metadata zoals prijs en omschrijving van eigen en externe partijen, en naar eerdere antwoorden van het model zelf. Niet elk passend product wordt getoond, dus geschikt zijn is pas de eerste stap.

Daaruit volgt:

-   **Gestructureerde data wint van lopende tekst.** Prijs, beschikbaarheid, merk en identificatiecodes moeten machineleesbaar zijn.

-   **Actualiteit telt.** OpenAI geeft aan dat wijzigingen in prijs en verzending tijd kunnen kosten voordat ze zichtbaar zijn. Verouderde data schaadt dus je ranking én het vertrouwen van de klant.

-   **Prompts bepalen de shortlist.** Wie vraagt naar "beste stille vaatwasser onder 800 euro" krijgt andere producten dan bij "vaatwasser". Je concurreert per [prompt](https://trackbase.ai/nl/glossary/prompt), niet per zoekwoord.

## Stap 1: laat de crawler binnen

Meerdere praktische gidsen, waaronder die van [Searchable](https://www.searchable.com/blog/how-to-get-product-listed-chatgpt-shopping-guide), wijzen erop dat een robots.txt-regel die OAI-SearchBot blokkeert je producten uit de zoekresultaten van ChatGPT houdt. Controleer je [robots.txt](https://trackbase.ai/nl/glossary/robots-txt) en de regels van je CDN of firewall. Een optioneel llms.txt-bestand helpt AI-systemen je site te begrijpen, en bezoeken van de crawler zie je in je serverlogs of in een tool voor crawleranalyse zoals [Trackbase crawler analytics](https://trackbase.ai/features/crawler-analytics).

## Stap 2: kies je dataroute

Er zijn twee hoofdroutes naar ChatGPT Shopping. Welke geldt, hangt af van je platform:

| Route | Voor wie | Wat je doet |
| --- | --- | --- |
| Shopify Catalog | Shopify-winkels | OpenAI stelt dat individuele merchants geen extra werk hoeven te doen; productdata loopt via Shopify Catalog |
| Directe productfeed | WooCommerce, maatwerk of marktplaatsachtige shops | Aanmelden via chatgpt.com/merchants en de Product Feed-specificatie op de ontwikkelaarssite van OpenAI volgen |
| Gestructureerde data op pagina's | Iedereen | Voeg Product-schema (JSON-LD) toe zodat crawlers prijs, beschikbaarheid en codes uit je pagina's lezen |

Draai je WooCommerce of een maatwerkshop, plan dan voor de feedroute. Voor alle shops is Product-schema een goedkoop vangnet. Onze gids over [schema markup automatiseren voor AI-citaties](https://trackbase.ai/blog/how-to-automate-schema-markup-for-ai-citations) behandelt de technische kant.

## Stap 3: zet de feed goed neer

Externe gidsen die de feedspecificatie samenvatten, zoals de [productfeedgids van Alhena](https://alhena.ai/blog/chatgpt-shopping-product-feed-guide/), noemen negen verplichte velden per regel: item-ID, titel, omschrijving, URL, merk, verkopersnaam, afbeeldings-URL, beschikbaarheid en prijs. Wat daar verder wordt gemeld (controleer dit altijd tegen de actuele specificatie van OpenAI):

-   Houd het item-ID stabiel. Als ID's bij elke export opnieuw worden gegenereerd, lijkt de catalogus steeds nieuw.

-   Titels blijven onder 150 tekens en bevatten de variant; omschrijvingen blijven onder 5.000 tekens en werken het best als platte-tekstspecificaties.

-   Prijs krijgt een ISO-valutacode en beschikbaarheid accepteert alleen vastgelegde waarden. Een ongeldige waarde kan de regel laten afketsen.

-   GTIN's moeten geldig zijn (8, 12, 13 of 14 cijfers met een correct controlegetal).

-   Minimaal dagelijks een volledige catalogussnapshot, met de API voor prijs- en voorraadwijzigingen gedurende de dag.

-   Test eerst ongeveer 100 producten voordat je de hele catalogus uploadt.

Gidsen noemen deels verschillende veldnamen. Dat laat zien dat de specificatie zich ontwikkelt. Zie een externe samenvatting als uitgangspunt en de documentatie van OpenAI als bron van waarheid.

## Stap 4: maak productpagina's makkelijk te citeren

ChatGPT leest ook je pagina's. Titels die voordelen en toepassingen beschrijven ("stille vaatwasser voor kleine keukens") zijn voor een taalmodel nuttiger dan interne codes. Zet een korte FAQ op je bestverkochte productpagina's, benoem compatibiliteit en wat er in de doos zit, en houd retourbeleid en verzendinfo zichtbaar. Ook aanwezigheid elders telt: reviews en marktplaatsvermeldingen vormen mee het beeld dat een assistent van je merk opbouwt.

## Stap 5: meet wat ChatGPT werkelijk toont

Hier laten de meeste gidsen een gat. Een feed indienen zegt niets over de carrousel die een shopper ziet. Wil je dit als kanaal sturen, dan moet je per prompt weten:

1.  Welke producten verschijnen, en op welke positie?

2.  Welke aanbieder en prijs worden bij jouw product getoond?

3.  Welke concurrerende producten staan naast die van jou?

4.  Hoe verandert dat van week tot week?

Searchable adviseert wekelijks een vaste set van 20 tot 30 prompts te draaien en het verwijzingsverkeer met `utm_source=chatgpt.com` te volgen. Op kleine schaal werkt dat. [De ChatGPT Shopping-monitoring van Trackbase](https://trackbase.ai/features/chatgpt-shopping) automatiseert het: de tool volgt de productkaarten die ChatGPT Shopping bij jouw prompts toont, inclusief carrouselpositie, prijs, aanbieder, tags en bestemmings-URL, voor je eigen en concurrerende producten, met historie en alerts. Het is een add-on op het Professional-abonnement (zie [prijzen](https://trackbase.ai/pricing)) en op aanvraag beschikbaar voor Enterprise en Agency; het zit niet in Essential. Voor Shopify en WooCommerce zijn er winkelkoppelingen en AI-conversies zitten in elk abonnement. Hoe een echte webshop dit aanpakte, lees je in de [case study van Spoelbakhuis](https://trackbase.ai/case-studies/spoelbakhuis).

Combineer dit met de organische kant: ons artikel over [gratis en goedkope AI-zichtbaarheidstrackers voor kleine e-commerceteams](https://trackbase.ai/blog/free-and-low-cost-ai-visibility-trackers-for-small-ecommerce-teams) helpt je kiezen waar te beginnen bij een klein budget, en de [gratis AI-zichtbaarheidscheck](https://trackbase.ai/free-ai-visibility-checker) geeft binnen minuten een eerste momentopname.

## Een realistische eerste 30 dagen

-   **Week 1:** controleer robots.txt, bevestig toegang voor OAI-SearchBot en check Product-schema op je 20 belangrijkste producten.

-   **Week 2:** meld je aan via chatgpt.com/merchants of bevestig je Shopify Catalog-setup; los verschillen in prijs en beschikbaarheid tussen feed en pagina op.

-   **Week 3:** herschrijf titels en omschrijvingen van je bestsellers voor natuurlijke zoekvragen.

-   **Week 4:** bepaal 20 tot 30 shopprompts, leg een nulmeting vast van wat ChatGPT toont en herhaal die wekelijks.

Wees voorzichtig met spectaculaire casecijfers die leveranciers zelf publiceren. Ze zijn zelden onafhankelijk geverifieerd, en je eigen nulmeting per prompt is een betere maatstaf dan andermans percentage.

## FAQ

### Moet ik betalen om in ChatGPT Shopping te verschijnen?

Nee. Volgens OpenAI wordt het resultaat bepaald door gestructureerde data en rangschikkingsfactoren zoals beschikbaarheid, prijs, kwaliteit en of je de maker of primaire verkoper bent. ChatGPT heeft daarnaast een apart advertentieproduct; dat is een ander kanaal met eigen meting.

### Heb ik een productfeed nodig als ik Shopify gebruik?

OpenAI stelt dat Shopify-merchants hun productdata via Shopify Catalog zonder extra werk laten opnemen. Merchants op andere platforms kunnen directe feedtoegang aanvragen via chatgpt.com/merchants.

### Hoe weet ik of mijn producten echt verschijnen?

Controleer de carrousel voor een vaste set shopprompts op een vast ritme en volg verwijzingsverkeer van chatgpt.com in je analytics. Een tool zoals de ChatGPT Shopping-monitoring van Trackbase legt per prompt positie, prijs en aanbieder vast, zodat je veranderingen in de tijd ziet in plaats van te gokken.

---

**Over Trackbase.** Trackbase is een Nederlands AI-zichtbaarheidsplatform dat dagelijks meet hoe ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews en andere AI-modellen over je merk praten, en dat vertaalt naar een Visibility Score, Share of Voice en concrete acties. Meer op https://trackbase.ai/nl · Begrippenlijst: https://trackbase.ai/nl/glossary · Dit artikel in het Engels: https://trackbase.ai/blog/how-to-get-products-shown-in-chatgpt-shopping
