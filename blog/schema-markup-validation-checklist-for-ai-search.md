---
title: "Schema Markup Validation Checklist for AI Search"
description: "Validate JSON-LD with the Rich Results Test and Schema Markup Validator, fix the common errors, then measure whether AI assistants actually cite your pages."
canonical: https://trackbase.ai/blog/schema-markup-validation-checklist-for-ai-search
markdown: https://content.trackbase.ai/blog/schema-markup-validation-checklist-for-ai-search.md
language: en
alternate_language: nl-NL
alternate: https://trackbase.ai/nl/blog/schema-markup-validation-checklist-for-ai-search
alternate_markdown: https://content.trackbase.ai/nl/blog/schema-markup-validation-checklist-for-ai-search.md
date_published: 2026-12-11
date_modified: 2026-12-11
author: "Bodrik Bakker"
author_url: https://trackbase.ai/blog/author/bodrik-bakker
publisher: Trackbase
publisher_url: https://trackbase.ai
category: "AI Visibility"
image: https://framerusercontent.com/images/9j0xZTnEaVi03dJIaBjJDTl7Fhc.png
word_count: 1137
reading_time_minutes: 5
---

# Schema Markup Validation Checklist for AI Search

> Validate JSON-LD with the Rich Results Test and Schema Markup Validator, fix the common errors, then measure whether AI assistants actually cite your pages.

*By Bodrik Bakker · Published 2026-12-11 · Updated 2026-12-11 · Original article: https://trackbase.ai/blog/schema-markup-validation-checklist-for-ai-search*

You validate [schema markup](https://trackbase.ai/glossary/structured-data) for AI search by running every important page through two free tools (Google's Rich Results Test and the Schema Markup Validator), fixing errors and mismatches with the visible text, and then checking whether AI assistants actually cite the pages. Validation proves your JSON-LD is correct. It does not prove that it helps, so the last step is measurement.

On the prompts Trackbase tracks, ChatGPT and other assistants regularly cite the Rich Results Test and validator.schema.org when users ask how to get cited through schema. This article turns those two tools into a repeatable checklist.

## What validation can and cannot tell you

Validation answers one question: is this markup well-formed and eligible for what it claims to be? It does not answer whether an AI model will use it.

Be honest about the evidence. Google's own AI features documentation says you do not need special schema.org markup to appear in AI Overviews or AI Mode, and that structured data must match the visible text. An [AI Ranked analysis](https://airanked.ai/guides/schema-markup-for-ai-search) of an Ahrefs study of 1,885 pages that added JSON-LD reports citation changes of +2.4% in AI Mode and +2.2% in ChatGPT, both statistically indistinguishable from zero. The same write-up quotes Bing's Fabrice Canel saying schema helps Microsoft's LLMs understand content.

So schema is hygiene and entity clarity, not a switch. Broken schema, however, can cost you rich results and confuse the search indexes that AI answers draw on. That is why validation is worth an hour per quarter.

## The two tools and when to use each

| Tool | What it checks | Use it for |
| --- | --- | --- |
| [Rich Results Test](https://search.google.com/test/rich-results) | Whether Google can read the markup and whether the page is eligible for rich results | Google-supported types: Product, FAQ, Article, Organization, breadcrumbs |
| [Schema Markup Validator](https://validator.schema.org/) | Whether the markup follows the full schema.org vocabulary, with no Google-specific rules | Types Google does not feature, and syntax and property errors in any JSON-LD |

Run both. A page can pass the Rich Results Test and still contain properties that do not exist in the vocabulary, and the validator will not tell you whether Google considers the page eligible. They answer different questions.

Test the rendered page, not only a pasted snippet. If your JSON-LD is injected by JavaScript or a tag manager, a pasted snippet passing says nothing about what crawlers receive. Enter the live URL.

## The validation checklist

Work through these checks per page template, not per page. A template error repeats on every page that uses it.

1.  **Syntax.** One valid JSON object or array per script block. Trailing commas and curly quotes are the most common breakers.

2.  **Required properties.** Product needs a name and an offer with price and currency; Article needs a headline, author and dates. Fix errors first, warnings second.

3.  **Match with visible text.** Every price, rating, author and FAQ answer in the markup must appear on the page. Mismatches are what Google's guidelines warn about.

4.  **Correct dates.** `dateModified` should change only when the content changes. Auto-bumped dates teach crawlers to distrust them.

5.  **One entity, one identity.** Organization markup with a stable `@id`, a logo and `sameAs` profiles should be identical across the site.

6.  **No duplicates.** A theme, a plugin and a manual snippet often each add their own Organization or Product block. Keep one source.

7.  **Markup is in the HTML you serve.** View the raw response, not only the rendered DOM.

## Common errors and what they cost you

-   **Price or availability out of sync with the page.** Typical on webshops where the feed updates faster than the template. An AI assistant that quotes a stale price loses trust in your page.

-   **FAQPage on content that is not a Q&A.** Marking marketing copy as FAQ invites the mismatch problem above.

-   **Review and rating markup without real reviews.** Self-serving ratings on your own organization page are against Google's guidelines.

-   **Missing** `**author**` **or a generic one.** Article markup naming "Admin" gives no entity to attribute the content to.

-   **Multiple conflicting Organization blocks.** The model sees two versions of your brand.

## From valid to proven: measure the effect

Validation is a gate. The real question is whether pages with clean schema get cited more. Trackbase's own case study with webshop Spoelbakhuis is a useful reference: after a structured data (JSON-LD) optimization, the shop moved to #1 in ChatGPT's product list for the Quooker PRO3 Flex, up from an average of #5.2, measured over 20 buyer prompts between 9 February and 26 March 2026 ([full case study](https://trackbase.ai/case-studies/spoelbakhuis)). That is one customer and one change among several, so treat it as a signal, not a guarantee.

A practical measurement loop:

1.  Pick 10 to 20 prompts where your pages should be cited.

2.  Record a baseline: which pages are cited, in which models, at which position.

3.  Fix and validate the schema, then re-run the same prompts for four weeks.

4.  Compare citations and position per page. The Page Tracker shows AI crawler visits and citations per URL, next to [crawler analytics](https://trackbase.ai/features/crawler-analytics).

If you do not have time to build and maintain the markup yourself, Trackbase also offers [structured data automation](https://trackbase.ai/features/structured-data) as an add-on, and [pricing](https://trackbase.ai/pricing) starts at €49 per month with a 14-day free trial. To see which of your pages AI models cite today, run the [free AI visibility checker](https://trackbase.ai/free-ai-visibility-checker).

For the generation side of this work, read [how to automate schema markup so AI assistants cite you](https://trackbase.ai/blog/how-to-automate-schema-markup-for-ai-citations). For what to fix first once your data is in, see [how to prioritize content and technical fixes for AI recommendations](https://trackbase.ai/blog/how-to-prioritize-content-and-technical-fixes-for-ai-recommendations).

## A quarterly routine for teams and agencies

If you manage several sites, make validation a recurring job instead of a one-off audit:

-   Keep a sheet of page templates per client (product, article, category, home, contact) with the schema types each should carry.

-   Test one representative URL per template after every theme, plugin or CMS release.

-   Log errors with the template name, so one fix clears every affected page.

-   Re-check the pages that lost citations, since a broken template is a cheap thing to rule out first.

## FAQ

**Does schema markup increase AI citations?**Independent evidence is thin. Google says no special markup is needed for its AI features, and a matched-control study cited by AI Ranked found no measurable citation lift. Schema still supports [indexing](https://trackbase.ai/glossary/indexing), rich results and entity clarity, and Microsoft says it helps its LLMs understand content.

**Which tool should I use, the Rich Results Test or the Schema Markup Validator?**Use both. The Rich Results Test tells you whether Google can use the markup for rich results. The Schema Markup Validator checks the markup against the full schema.org vocabulary, including types Google does not feature.

**How often should I validate my schema?**After every template, theme or plugin change, and as a quarterly sweep. Schema usually breaks when someone changes the page, not on its own.

---

**About Trackbase.** Trackbase is a Dutch AI visibility platform that measures every day how ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews and other AI models talk about your brand, and turns that into a Visibility Score, Share of Voice and prioritized actions. More at https://trackbase.ai · Glossary: https://trackbase.ai/glossary · This article in Dutch: https://trackbase.ai/nl/blog/schema-markup-validation-checklist-for-ai-search
