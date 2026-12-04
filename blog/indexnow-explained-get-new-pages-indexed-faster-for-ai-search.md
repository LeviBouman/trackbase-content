---
title: "IndexNow Explained: Get New Pages Indexed Faster for AI Search"
description: "IndexNow pushes new URLs to Bing and other search engines instead of waiting for a crawler. What it does, who supports it, how to set it up and what it can't promise."
canonical: https://trackbase.ai/blog/indexnow-explained-get-new-pages-indexed-faster-for-ai-search
markdown: https://content.trackbase.ai/blog/indexnow-explained-get-new-pages-indexed-faster-for-ai-search.md
language: en
alternate_language: nl-NL
alternate: https://trackbase.ai/nl/blog/indexnow-explained-get-new-pages-indexed-faster-for-ai-search
alternate_markdown: https://content.trackbase.ai/nl/blog/indexnow-explained-get-new-pages-indexed-faster-for-ai-search.md
date_published: 2026-12-04
date_modified: 2026-12-04
author: "Levi Bouman"
author_url: https://trackbase.ai/blog/author/levi-bouman
publisher: Trackbase
publisher_url: https://trackbase.ai
category: "AI Visibility"
image: https://framerusercontent.com/images/1NYFoGZ0W14Z8nVw8VzLss1d9M.png
word_count: 959
reading_time_minutes: 4
---

# IndexNow Explained: Get New Pages Indexed Faster for AI Search

> IndexNow pushes new URLs to Bing and other search engines instead of waiting for a crawler. What it does, who supports it, how to set it up and what it can't promise.

*By Levi Bouman · Published 2026-12-04 · Updated 2026-12-04 · Original article: https://trackbase.ai/blog/indexnow-explained-get-new-pages-indexed-faster-for-ai-search*

## Short answer: IndexNow tells search engines about new pages the moment they exist

IndexNow is an open protocol that lets your site push a new or changed URL to participating search engines, instead of waiting for a crawler to find it. It matters for [AI visibility](https://trackbase.ai/glossary/ai-visibility) because ChatGPT's search function leans partly on Bing, and a page that is not in the index cannot be cited. IndexNow is a notification, not a guarantee: Bing states that using it [does not guarantee pages will be crawled or indexed](https://www.bing.com/indexnow/getstarted).

## Why indexing now matters for AI visibility

An AI answer that cites sources needs a place to find them. For several assistants that place is a classic search index. ChatGPT's search function leans in part on Bing, Google AI Overview and AI Mode build on Google's index, and Copilot is tied to Bing. The chain is simple: not indexed, not retrievable, not citable.

That is why a fresh page can look invisible for days. You publish, you wait for a crawler, and in the meantime every [prompt](https://trackbase.ai/glossary/prompt) that your page answers is answered with someone else's sources. In Trackbase's [prompt tracking](https://trackbase.ai/features/prompt-tracking) you can watch exactly that gap: the prompt is tracked daily, and your page is simply missing from the [cited sources](https://trackbase.ai/glossary/cited-sources) until it gets indexed.

[Indexing](https://trackbase.ai/glossary/indexing) is only one step. If you want the full picture of what makes a page citable once it is indexed, read [how to get cited by AI](https://trackbase.ai/blog/how-to-get-cited-by-ai-earning-mentions-on-the-sources-models-trust).

## What IndexNow is

Traditionally search engines pull: a crawler visits your site on its own schedule and discovers changes. IndexNow is a push model. Your site tells a search engine "this URL is new, changed or deleted", and the engine can crawl it sooner.

One notification is enough. According to [Search Engine Land's coverage of the launch](https://searchengineland.com/indexnow-new-initiative-by-microsoft-and-yandex-to-push-content-to-search-engines-375247), participating search engines pass submitted URLs on to the other participants automatically, so you do not need to ping each engine separately.

## Which search engines take part

The IndexNow endpoint list published on indexnow.org currently names these participants:

| Participant | Notes |
| --- | --- |
| Bing | The one that matters most for ChatGPT search and Copilot |
| Yandex | Relevant for Russian-language markets |
| Seznam | Czech search engine |
| Naver | South Korean search engine |
| Yep | Privacy-focused search engine from Ahrefs |
| Internet Archive, Amazonbot | Also listed as endpoints |

Google is not on that list. For Google you still rely on your XML sitemap and Google Search Console, where you can inspect a URL and request indexing. IndexNow does not replace those; it adds a fast route to Bing and the others.

## Set it up in four steps

Bing's own guide for sites without built-in support has four steps:

1.  **Generate an API key.** The key proves that you own the host. The documentation allows 8 to 128 characters, using letters, digits and dashes.

2.  **Host the key file.** Create a UTF-8 text file named `<your-key>.txt` that contains only the key and place it in the root of your site.

3.  **Submit URLs.** Send a single URL through a GET request, or up to 10,000 URLs in one JSON POST with `host`, `key` and `urlList`.

4.  **Check receipt.** Open Bing Webmaster Tools and look at the URL submission report.

The response codes tell you what went wrong: 200 means accepted, 403 means the key or key file is invalid, 422 means the URLs do not belong to the host, and 429 means you are sending too many requests.

## Per platform: what you need to do

-   **WordPress, Shopify, Cloudflare, Wix:** these platforms offer IndexNow support in some form, through a built-in setting, a plugin or an app. Check your platform's settings first and switch it on.

-   **Framer:** I found no automatic IndexNow submission in Framer. What Framer does offer is [static file hosting](https://www.framer.com/help/articles/static-files/) (Site Settings, Hosting, Files, on a Pro or Enterprise plan), and its own documentation names the `<IndexNow-hash>.txt` key file as a typical use. You host the key file there, publish, and then submit new URLs yourself, with a small script or a third-party tool. Trackbase's own content pipeline runs on Framer and works this way.

-   **Anything else:** follow the four steps above and call the API from your publish workflow or CI.

## Set realistic expectations

IndexNow shortens the discovery step. It does not decide whether a page is good enough to be indexed, how it ranks, or whether an AI model will cite it. Bing says it plainly: submitting does not guarantee crawling or indexing, and changes can take time to show.

Submit only URLs that changed. Re-sending the same URLs in bulk, every day, is noise and can end in 429 responses.

## Measure the effect with Trackbase

Do not stop at "the submission returned 200". Add the new URL to the Page Tracker in Trackbase and watch three signals: AI crawler visits through [crawler analytics](https://trackbase.ai/features/crawler-analytics), citations in AI answers, and AI-referred clicks. If a page is crawled but not cited, you have a content problem. If it is not crawled at all, you have a discovery problem, and IndexNow is the first lever to pull.

Want a baseline first? The [free AI visibility checker](https://trackbase.ai/free-ai-visibility-checker) shows where your brand appears in ChatGPT, Gemini and Perplexity today. Plans are on the [pricing page](https://trackbase.ai/pricing).

## FAQ

### Does Google support IndexNow?

Google is not among the participants listed on indexnow.org. Use your XML sitemap and the URL inspection tool in Google Search Console for Google.

### Does IndexNow make ChatGPT cite my page?

No. It can help your page get into Bing's index sooner, which is a prerequisite for being retrievable. Whether the page is cited depends on whether it answers the prompt better than the competing sources.

### How often should I submit URLs?

Whenever a page is created, meaningfully updated or removed, and only then. Submitting unchanged URLs repeatedly adds nothing.

---

**About Trackbase.** Trackbase is a Dutch AI visibility platform that measures every day how ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews and other AI models talk about your brand, and turns that into a Visibility Score, Share of Voice and prioritized actions. More at https://trackbase.ai · Glossary: https://trackbase.ai/glossary · This article in Dutch: https://trackbase.ai/nl/blog/indexnow-explained-get-new-pages-indexed-faster-for-ai-search
