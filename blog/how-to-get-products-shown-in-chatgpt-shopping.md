---
title: "How to Get Your Products Shown in ChatGPT Shopping"
description: "A practical guide to getting products into ChatGPT Shopping: crawler access, Shopify Catalog or product feeds, structured data and how to measure what ChatGPT really shows."
canonical: https://trackbase.ai/blog/how-to-get-products-shown-in-chatgpt-shopping
markdown: https://content.trackbase.ai/blog/how-to-get-products-shown-in-chatgpt-shopping.md
language: en
alternate_language: nl-NL
alternate: https://trackbase.ai/nl/blog/how-to-get-products-shown-in-chatgpt-shopping
alternate_markdown: https://content.trackbase.ai/nl/blog/how-to-get-products-shown-in-chatgpt-shopping.md
date_published: 2026-12-21
date_modified: 2026-12-21
author: "Levi Bouman"
author_url: https://trackbase.ai/blog/author/levi-bouman
publisher: Trackbase
publisher_url: https://trackbase.ai
category: "AI Visibility"
image: https://framerusercontent.com/images/WBL5GjOFkHuJllUMM5dBVAYDbLI.png
word_count: 1165
reading_time_minutes: 5
---

# How to Get Your Products Shown in ChatGPT Shopping

> A practical guide to getting products into ChatGPT Shopping: crawler access, Shopify Catalog or product feeds, structured data and how to measure what ChatGPT really shows.

*By Levi Bouman · Published 2026-12-21 · Updated 2026-12-21 · Original article: https://trackbase.ai/blog/how-to-get-products-shown-in-chatgpt-shopping*

To get your products shown in [ChatGPT Shopping](https://trackbase.ai/glossary/chatgpt-shopping), make sure OpenAI's crawler can reach your site, give ChatGPT clean structured product data (through Shopify Catalog or a direct product feed), and keep price and availability accurate. ChatGPT does not sell placements here: according to OpenAI, merchants are ranked on factors such as availability, price, quality and whether you are the maker or primary seller. Then measure what actually appears, because getting listed once is not the same as being recommended for your prompts.

## How ChatGPT Shopping decides what to show

OpenAI's help page on [shopping with ChatGPT search](https://help.openai.com/en/articles/11128490-shopping-with-chatgpt-search) explains that ChatGPT looks at your query and context (such as memory and custom instructions), structured metadata like price and description from first- and third-party providers, and its own earlier responses. It does not show every matching product, so being eligible is only the first step.

Three things follow from that:

-   [**Structured data**](https://trackbase.ai/glossary/structured-data) **wins over prose.** Price, availability, brand and identifiers must be machine-readable.

-   **Freshness matters.** OpenAI notes that merchant price and shipping updates can take time to appear, so stale data hurts you twice: in ranking and in user trust.

-   **Prompts decide the shortlist.** A shopper asking "best quiet dishwasher under 800 euro" triggers a different set of products than "dishwasher". You compete per [prompt](https://trackbase.ai/glossary/prompt), not per keyword.

## Step 1: Let the crawler in

Several practical guides, including the one from [Searchable](https://www.searchable.com/blog/how-to-get-product-listed-chatgpt-shopping-guide), point out that a [robots.txt](https://trackbase.ai/glossary/robots-txt) rule blocking OAI-SearchBot keeps your products out of ChatGPT's search results. Check your robots.txt and your CDN or firewall rules. An optional [llms.txt](https://trackbase.ai/glossary/llms-txt) file helps describe your site to AI systems, and you can verify crawler visits in your server logs or in a crawler analytics tool such as [Trackbase crawler analytics](https://trackbase.ai/features/crawler-analytics).

## Step 2: Choose your data route

There are two main routes into ChatGPT Shopping, and which one applies depends on your platform:

| Route | Who it fits | What you do |
| --- | --- | --- |
| Shopify Catalog | Shopify stores | OpenAI states that no additional work is required from individual merchants; product data flows through Shopify Catalog |
| Direct product feed | WooCommerce, custom or marketplace-style shops | Apply at chatgpt.com/merchants and follow the Product Feed specification on OpenAI's developer site |
| Structured data on pages | Everyone | Add Product schema (JSON-LD) so crawlers can read price, availability and identifiers from your pages |

If you run WooCommerce or a custom shop, the feed route is the one to plan for. For all shops, Product schema is a cheap safety net. Our guide on [how to automate schema markup for AI citations](https://trackbase.ai/blog/how-to-automate-schema-markup-for-ai-citations) covers the technical side.

## Step 3: Get the feed right

Third-party guides summarising the feed specification, such as [Alhena's product feed guide](https://alhena.ai/blog/chatgpt-shopping-product-feed-guide/), list nine required fields per row: item ID, title, description, URL, brand, seller name, image URL, availability and price. Details worth knowing, as reported there (verify against OpenAI's current specification before you build):

-   Keep the item ID stable. If IDs are regenerated on every export, the catalog looks brand new each time.

-   Titles stay under 150 characters and should include the variant; descriptions stay under 5,000 characters and work best as plain-text specifications.

-   Price carries an ISO currency code, and availability only accepts defined values. An invalid value can reject the row.

-   GTINs must be valid (8, 12, 13 or 14 digits with a correct check digit).

-   A full catalog snapshot at least daily, with the API for intraday price and stock changes.

-   Test a sample of around 100 products before uploading the whole catalog.

Different guides list slightly different field names, which is a reminder that the specification evolves. Treat any third-party summary as a starting point and OpenAI's developer documentation as the source of truth.

## Step 4: Make product pages easy to quote

ChatGPT also reads your pages. Titles that describe benefits and use cases ("quiet dishwasher for small kitchens") are more useful to a language model than internal codes. Add a short FAQ to your best-selling product pages, state compatibility and what is in the box, and keep return policy and shipping information visible. Third-party presence counts too: reviews and marketplace listings are part of the picture an assistant builds of your brand.

## Step 5: Measure what ChatGPT actually shows

Here is the gap most guides leave open. Submitting a feed tells you nothing about the carousel a shopper sees. To manage this like a channel you need to know, per prompt:

1.  Which products appear, and in which position?

2.  Which merchant and price is shown for your product?

3.  Which competitor products sit next to yours?

4.  How does that change from week to week?

Searchable suggests running a fixed set of 20 to 30 prompts weekly and watching referral traffic tagged `utm_source=chatgpt.com`. That works at small scale. [Trackbase's ChatGPT Shopping monitoring](https://trackbase.ai/features/chatgpt-shopping) automates it: it tracks the product cards ChatGPT Shopping shows for your prompts, including carousel position, price, merchant, tags and destination URL, for your own and competitor products, with history and alerts. It is an add-on on the Professional plan (see [pricing](https://trackbase.ai/pricing)) and is available on request for Enterprise and Agency; it is not part of Essential. For Shopify and WooCommerce there are store integrations, and AI conversions are included in every plan. You can see how a real webshop approached this in the [Spoelbakhuis case study](https://trackbase.ai/case-studies/spoelbakhuis).

Pair this with the organic side: our post on [free and low-cost AI visibility trackers for small e-commerce teams](https://trackbase.ai/blog/free-and-low-cost-ai-visibility-trackers-for-small-ecommerce-teams) helps you decide where to start if budget is tight, and the [free AI visibility checker](https://trackbase.ai/free-ai-visibility-checker) gives a first snapshot in minutes.

## A realistic first 30 days

-   **Week 1:** audit robots.txt, confirm OAI-SearchBot access, check Product schema on your top 20 products.

-   **Week 2:** apply via chatgpt.com/merchants or confirm your Shopify Catalog setup; fix price and availability mismatches between feed and page.

-   **Week 3:** rewrite titles and descriptions of your top sellers for natural-language queries.

-   **Week 4:** define 20 to 30 shopping prompts, record a baseline of what ChatGPT shows, and repeat weekly.

Be wary of dramatic case-study numbers published by vendors. They are rarely independently verified, and your own prompt-level baseline is a better yardstick than anyone else's percentage.

## FAQ

### Do I have to pay to appear in ChatGPT Shopping?

No. According to OpenAI, results are driven by structured data and ranking factors such as availability, price, quality and whether you are the maker or primary seller. ChatGPT also has a separate ads product, which is a different channel with its own measurement.

### Do I need a product feed if I use Shopify?

OpenAI states that Shopify merchants get their product data included through Shopify Catalog without additional work. Merchants on other platforms can apply for direct feed access at chatgpt.com/merchants.

### How do I know whether my products actually show up?

Check the carousel for a fixed set of shopping prompts on a regular schedule, and track referral traffic from chatgpt.com in your analytics. A tool like Trackbase's ChatGPT Shopping monitoring records position, price and merchant per prompt so you can see changes over time instead of guessing.

---

**About Trackbase.** Trackbase is a Dutch AI visibility platform that measures every day how ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews and other AI models talk about your brand, and turns that into a Visibility Score, Share of Voice and prioritized actions. More at https://trackbase.ai · Glossary: https://trackbase.ai/glossary · This article in Dutch: https://trackbase.ai/nl/blog/how-to-get-products-shown-in-chatgpt-shopping
