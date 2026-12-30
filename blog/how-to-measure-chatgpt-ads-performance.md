---
title: "How to Measure ChatGPT Ads Performance (Step by Step)"
description: "Measure ChatGPT Ads in three layers: Ads Manager metrics, Pixel or API conversions, and your own analytics. Plus how to compare paid results with organic AI visibility."
canonical: https://trackbase.ai/blog/how-to-measure-chatgpt-ads-performance
markdown: https://content.trackbase.ai/blog/how-to-measure-chatgpt-ads-performance.md
language: en
alternate_language: nl-NL
alternate: https://trackbase.ai/nl/blog/how-to-measure-chatgpt-ads-performance
alternate_markdown: https://content.trackbase.ai/nl/blog/how-to-measure-chatgpt-ads-performance.md
date_published: 2026-12-30
date_modified: 2026-12-30
author: "Bodrik Bakker"
author_url: https://trackbase.ai/blog/author/bodrik-bakker
publisher: Trackbase
publisher_url: https://trackbase.ai
category: "AI Visibility"
image: https://framerusercontent.com/images/H8lRQTiCEH5r7V2OudZXTiEYg.png
word_count: 1314
reading_time_minutes: 6
---

# How to Measure ChatGPT Ads Performance (Step by Step)

> Measure ChatGPT Ads in three layers: Ads Manager metrics, Pixel or API conversions, and your own analytics. Plus how to compare paid results with organic AI visibility.

*By Bodrik Bakker · Published 2026-12-30 · Updated 2026-12-30 · Original article: https://trackbase.ai/blog/how-to-measure-chatgpt-ads-performance*

You measure [ChatGPT Ads](https://trackbase.ai/glossary/chatgpt-ads) campaign results in three layers: the delivery metrics in OpenAI's Ads Manager (impressions, clicks, CTR, CPC, CPM), the conversions that Ads Manager attributes through the OpenAI Pixel or Conversions API, and your own analytics and CRM, which show what those visitors were worth. Start with Ads Manager for the ad-side numbers, then reconcile them with your analytics and compare the same dates. Finally, look at paid results next to your organic [AI visibility](https://trackbase.ai/glossary/ai-visibility), because that is the only way to see what the ads add on top of what your brand already wins for free.

## What Ads Manager reports out of the box

According to [OpenAI's measurement guide for Ads Manager](https://help.openai.com/en/articles/20001214-measuring-campaign-performance-in-ads-manager), you can currently track these metrics at campaign, ad group and ad level:

| Metric | What it tells you |
| --- | --- |
| Impressions | How often your ads were shown |
| Clicks | How often users clicked an ad |
| CTR | Share of impressions that became clicks |
| Avg CPC | Average cost per click |
| Avg CPM | Average cost per thousand impressions |
| Conversions | Conversion events attributed to your campaigns, if conversion measurement is set up |

Spend-based metrics lag behind. OpenAI notes that impressions, clicks and CTR refresh roughly every 15 minutes, while spend is delayed by about 7 to 8 hours. A CPC you read at 9 a.m. for today is therefore not final. Judge cost metrics on complete days.

Ads Manager also offers a table view, charts for impressions, clicks and spend over time, a Products tab for product-feed campaigns and CSV export. The CSV export is the practical bridge to your own reporting.

## Set up conversion measurement before you spend

Clicks are cheap to count and easy to misread. Conversions are what justify budget, and they only appear if you set them up. OpenAI describes two routes:

-   **The JavaScript Pixel** for browser-side events on the pages where you want to measure ad activity. It can be deployed through Google Tag Manager, as long as the tag manager loads the Pixel snippet on the right pages and does not block or reorder initialization.

-   **The Conversions API** for server-side events, which matters for Shopify, headless storefronts and any purchase that is confirmed on the server. When you pass server-side conversions, keep the click reference values you receive, such as `oppref`, so the event can be matched to the ad.

One detail catches many teams: a conversion event can be firing and still show 0 in Ads Manager if it does not match the conversion event configured for the campaign. Check that the event type you send equals the event the campaign optimizes for.

## Pick attribution windows on purpose

Ads Manager lets you choose a 7-, 14- or 30-day click-through reporting window, combined with either no view-through window or a 1-day view-through window. The Conversions total then includes click-through conversions and, if enabled, eligible view-through conversions, where someone converts within a day after seeing an ad.

Two practical rules follow from that:

1.  Keep the window constant when you compare campaigns or weeks. Changing it mid-test changes the numbers without changing the performance.

2.  Report click-through and view-through separately in your own summary. View-through is useful context, but a click-through conversion is stronger evidence.

## Why Ads Manager and Google Analytics never match exactly

Expect a gap between ad clicks and analytics sessions. OpenAI explains that clicks measure ad interactions, while analytics sessions depend on page load, redirects, consent settings, browser blocking, UTM handling, attribution windows and time zones. [HubSpot's guide to measuring ChatGPT ads](https://blog.hubspot.com/marketing/chatgpt-ads-measurement) makes the same point from the marketer's side: separate paid, organic and unverified ChatGPT traffic, use consistent UTMs and connect the result to CRM outcomes.

A short reconciliation routine keeps this manageable:

-   Compare the same date range and the same time zone in both tools.

-   Check that the final landing URL, after any redirects, still carries your UTM parameters.

-   Confirm the analytics tag loads on that page and respects consent choices.

-   Tag paid traffic with its own UTM source so it never mixes with organic visitors from ChatGPT answers.

That last point matters more than it seems. Visitors arrive from ChatGPT in two very different ways: someone clicks your ad, or someone clicks a link in an organic answer. If both land in one "ChatGPT" bucket, you cannot tell whether the ad created demand or merely paid for a visit you would have received anyway. Our guide on [why you cannot measure AI search in Google Analytics alone](https://trackbase.ai/blog/why-you-cant-measure-ai-search-in-google-analytics-and-what-to-track-instead) covers the organic side.

## Weekly: what to review, and what to decide

A simple weekly rhythm is enough for a young channel:

1.  **Delivery:** impressions, CTR and CPC per ad group. Is anything stuck or not delivering?

2.  **Conversions:** attributed conversions and cost per conversion, using one fixed attribution window.

3.  **Quality:** what happened after the click, from your analytics or CRM: qualified leads, orders, revenue.

4.  **Context:** how visible the brand is organically for the same topics.

5.  **Decision:** continue, change creative or targeting, pause, or wait for more data.

Do not scale on a few days of data. Early results in a new ad channel are noisy, and attribution is not the same as incrementality. Attribution tells you which conversions the platform credits to an ad. Incrementality asks how many of those would have happened anyway. For a brand that is already recommended by ChatGPT, the honest answer to that second question can be uncomfortable.

## Measure paid next to organic AI visibility

This is where ChatGPT Ads differ from a typical search campaign. The same assistant that shows your ad also answers the question organically, and it may or may not mention your brand there. If you track the prompts behind your campaigns, you can see three situations:

-   **You are missing organically and paying for presence.** The ad fills a gap, and the question becomes whether content and citations could close it more cheaply over time.

-   **You already win organically and also pay.** Test whether the ad adds conversions or only duplicates them.

-   **A competitor is named in the answer and you are not.** A paid placement may be defensible for exactly those prompts.

Trackbase connects your OpenAI Ads account with read-only access, syncs your campaigns and shows spend, clicks and conversions next to your Visibility Score, mentions, citations and Share of Voice. You can see the setup on the [ChatGPT Ads feature page](https://trackbase.ai/features/chatgpt-ads) and in the [Academy guide](https://academy.trackbase.ai/chatgpt-ads). Leads and revenue from visitors arriving via AI assistants are covered by [AI conversions](https://trackbase.ai/product/ai-conversions), included in every plan, and plans are listed on the [pricing page](https://trackbase.ai/pricing). If you also sell products, read how to get [products shown in ChatGPT Shopping](https://trackbase.ai/blog/how-to-get-products-shown-in-chatgpt-shopping).

## A quick checklist before your first report

-   Pixel or Conversions API installed and tested, with the conversion event matching the campaign.

-   One fixed click-through window (7, 14 or 30 days) written down.

-   Paid traffic tagged with its own UTM source.

-   Same date range and time zone across Ads Manager, analytics and CRM.

-   Organic visibility for the same prompts tracked as a baseline.

-   A decision rule agreed in advance: what cost per conversion counts as success.

## FAQ

### Which metrics does ChatGPT Ads Manager show?

Impressions, clicks, CTR, average CPC, average CPM and conversions, at campaign, ad group and ad level. Conversions only appear when conversion measurement is set up with the Pixel or the Conversions API.

### Why are my Ads Manager clicks higher than my analytics sessions?

Clicks count ad interactions, while sessions depend on page loads, redirects, consent, browser blocking, UTM handling and time zones. Compare identical date ranges, check that UTMs survive redirects and confirm the analytics tag loads on the landing page.

### Can I see ChatGPT Ads results next to my organic AI visibility?

Yes. Connect your OpenAI Ads account to Trackbase and the campaign results appear in the same platform as your mentions, citations and Share of Voice, so you can judge what paid placement adds. A demo shows the setup for your brand.

---

**About Trackbase.** Trackbase is a Dutch AI visibility platform that measures every day how ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews and other AI models talk about your brand, and turns that into a Visibility Score, Share of Voice and prioritized actions. More at https://trackbase.ai · Glossary: https://trackbase.ai/glossary · This article in Dutch: https://trackbase.ai/nl/blog/how-to-measure-chatgpt-ads-performance
