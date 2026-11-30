---
title: "How to Monitor Where AI Models Mention or Cite Your Company"
description: "A six-step workflow to track where ChatGPT, Gemini, Perplexity and Claude mention or cite your company: prompt library, answer log, source analysis and cadence."
canonical: https://trackbase.ai/blog/how-to-monitor-where-ai-models-mention-or-cite-your-company
markdown: https://content.trackbase.ai/blog/how-to-monitor-where-ai-models-mention-or-cite-your-company.md
language: en
alternate_language: nl-NL
alternate: https://trackbase.ai/nl/blog/how-to-monitor-where-ai-models-mention-or-cite-your-company
alternate_markdown: https://content.trackbase.ai/nl/blog/how-to-monitor-where-ai-models-mention-or-cite-your-company.md
date_published: 2026-11-30
date_modified: 2026-11-30
author: "Bodrik Bakker"
author_url: https://trackbase.ai/blog/author/bodrik-bakker
publisher: Trackbase
publisher_url: https://trackbase.ai
category: "AI Visibility"
image: https://framerusercontent.com/images/7Ge5S9uM1HlaMgHFuHVJ2ZZ7DA.png
word_count: 1098
reading_time_minutes: 5
---

# How to Monitor Where AI Models Mention or Cite Your Company

> A six-step workflow to track where ChatGPT, Gemini, Perplexity and Claude mention or cite your company: prompt library, answer log, source analysis and cadence.

*By Bodrik Bakker · Published 2026-11-30 · Updated 2026-11-30 · Original article: https://trackbase.ai/blog/how-to-monitor-where-ai-models-mention-or-cite-your-company*

To monitor where AI chat models mention or cite your company, run a fixed library of prompts across every model your buyers use, log each answer on a schedule, and record two things separately: whether your brand is named (a mention) and whether your domain is used as a source (a citation). You can do this by hand with a spreadsheet for a first baseline, but it stops scaling after a few dozen prompts, so most teams move to automated daily tracking within weeks.

This guide walks through the workflow step by step, shows what to log, and explains how to find the third-party pages that models actually rely on when they talk about you.

## Why one search in ChatGPT is not monitoring

AI answers are generated fresh each time. The same [prompt](https://trackbase.ai/glossary/prompt) can name you today, skip you tomorrow and name a competitor on the next run. A single check is an anecdote; monitoring is a repeated, logged measurement that lets you see a trend.

Platforms also behave differently. ChatGPT, Gemini, Perplexity, Claude and Google's AI Overview and AI Mode each pull from different sources and format citations in their own way. Monitoring only one of them leaves most of your exposure unmeasured. Our guide to the [11 AI platforms every brand should track](https://trackbase.ai/blog/the-11-ai-platforms-every-brand-should-be-tracking-in-2026) explains why coverage matters.

## Step 1: Build a fixed prompt library

Start with 25 prompts. TheRankMasters recommends exactly this size for a trial run of about 30 minutes, and it is enough to see patterns without drowning in data. Group them by intent, in line with the five categories the agency 97th Floor describes:

| Prompt type | Example |
| --- | --- |
| Branded | "What is \[your company\] and is it any good?" |
| Non-branded discovery | "How can I monitor where AI models cite my company?" |
| Competitor comparison | "\[Your company\] vs \[competitor\]: which is better?" |
| Buying intent | "Best \[category\] tool for a team of 10 under €300 a month" |
| Follow-up | "Which of those is cheapest, and why?" |

Keep the wording identical from run to run. If you change the prompt, you change the experiment. Use prompts that real buyers type, not keywords. Trackbase's own data shows why: for the prompt "How can I monitor where AI chat models mention or cite my company across platforms?", models cited 573 different source pages across 1,599 citations in the last 30 days, and the sub-searches ChatGPT ran in the background were full sentences with tool names and years, not short keywords.

## Step 2: Log every answer in the same format

For each prompt and model, record the fields 97th Floor lists for a citation log: platform, exact prompt, date, whether the brand was mentioned, whether your site was cited, the cited URLs, and the competitors shown alongside you. Add three more that make the log actionable:

-   **Position:** where in the answer you appear (first recommendation or last of ten).

-   **Sentiment:** whether the wording is positive, neutral or negative.

-   **Accuracy:** whether the facts about you are correct.

Neutralize personalization where you can, for example by testing in a fresh session without memory. Otherwise your own chat history will flatter you.

## Step 3: Separate mentions from citations

A mention is your name inside the answer text. A citation is a page the model points to as a source. They move independently: you can be cited without being named, and named without a source. Tracking both tells you whether the problem is awareness (not named) or authority (named, but models prefer another site's page as the source). See [mentions vs citations](https://trackbase.ai/blog/mentions-vs-citations-why-both-matter-for-your-ai-visibility) for how to read the combination.

## Step 4: Find the pages that decide your visibility

Most of the sources models use to describe your company are not your own. In Trackbase's data for this prompt, the most-cited pages were vendor homepages, "best tools" roundups from publishers such as HubSpot and TheRankMasters, and Reddit threads: two threads about tracking AI citations were each cited 21 times in 30 days. Open the cited-sources list for each prompt and sort it into three groups:

1.  **Your own pages** that get cited (keep them fresh).

2.  **Third-party lists and reviews** that name competitors but not you (pitch, contribute or earn a place there).

3.  **Communities** such as Reddit, where the conversation shapes the answer.

This is where monitoring turns into action. Our playbook on [earning mentions on the sources models trust](https://trackbase.ai/blog/how-to-get-cited-by-ai-earning-mentions-on-the-sources-models-trust) covers the next step.

## Step 5: Add the signals outside the answers

Answers are only half the picture. Two other sources confirm what you see:

-   **Crawler logs:** check whether GPTBot, ClaudeBot and PerplexityBot actually fetch your pages. If they cannot reach a page, it cannot be cited.

-   **Referral traffic:** visits from AI assistants are often lumped into "direct" in analytics. Our post on [why Google Analytics misses AI search](https://trackbase.ai/blog/why-you-cant-measure-ai-search-in-google-analytics-and-what-to-track-instead) shows how to separate them.

## Step 6: Choose a cadence

HubSpot suggests checking AI-generated answers weekly to biweekly. That is a reasonable floor for a manual spreadsheet. For a changing market, daily runs are better: a daily series lets you connect a dip to a specific event such as a competitor's launch or a model update, which a weekly snapshot cannot. Trackbase re-runs prompts every 24 hours across up to 11 models.

## Manual vs automated monitoring

|  | Spreadsheet | Dedicated tool |
| --- | --- | --- |
| Setup | Minutes | An hour |
| Prompts | 10 to 30 realistically | Dozens, running daily |
| History | Whatever you saved | Automatic, per model |
| Competitors | Manual notes | Compared in the same answer |
| [Cited sources](https://trackbase.ai/glossary/cited-sources) | Copy and paste | Aggregated by prompt |

If you want a free baseline first, the [free AI visibility checker](https://trackbase.ai/free-ai-visibility-checker) tests your domain on ChatGPT, Gemini and Perplexity without an account. For continuous tracking, see [Trackbase pricing](https://trackbase.ai/pricing): Essential covers three models, Professional covers all 11 and adds cited-source analysis. If you want to compare tools first, read [what tools can monitor brand mentions in AI answers](https://trackbase.ai/blog/what-tools-can-monitor-mentions-of-my-brand-in-ai-generated-answers).

## FAQ

### How often should I check where AI models mention my company?

Weekly is the minimum for a manual process, and HubSpot suggests weekly to biweekly for AI answers. Daily is better if you want to link changes to causes, because answers vary between runs.

### Can I monitor this for free?

Yes, for a baseline. Keep a spreadsheet with a fixed prompt library and the log fields above, and run the free [AI visibility](https://trackbase.ai/glossary/ai-visibility) checker for an independent snapshot. Free methods do not scale past a few dozen prompts or give you reliable history.

### What is the difference between a mention and a citation?

A mention is your brand name appearing in the answer text. A citation is a source URL the model links to or draws from. You can have either without the other, so track both.

---

**About Trackbase.** Trackbase is a Dutch AI visibility platform that measures every day how ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews and other AI models talk about your brand, and turns that into a Visibility Score, Share of Voice and prioritized actions. More at https://trackbase.ai · Glossary: https://trackbase.ai/glossary · This article in Dutch: https://trackbase.ai/nl/blog/how-to-monitor-where-ai-models-mention-or-cite-your-company
