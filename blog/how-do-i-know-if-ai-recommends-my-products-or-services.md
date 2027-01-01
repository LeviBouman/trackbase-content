---
title: "How Do I Know If AI Tools Are Recommending My Products or Services?"
description: "A single ChatGPT check tells you nothing. Learn how to build a repeatable test to know if AI models actually recommend, cite, or ignore your brand."
canonical: https://trackbase.ai/blog/how-do-i-know-if-ai-recommends-my-products-or-services
markdown: https://content.trackbase.ai/blog/how-do-i-know-if-ai-recommends-my-products-or-services.md
language: en
alternate_language: nl-NL
alternate: https://trackbase.ai/nl/blog/how-do-i-know-if-ai-recommends-my-products-or-services
alternate_markdown: https://content.trackbase.ai/nl/blog/how-do-i-know-if-ai-recommends-my-products-or-services.md
date_published: 2026-09-08
date_modified: 2027-01-01
author: "Levi Bouman"
author_url: https://trackbase.ai/blog/author/levi-bouman
publisher: Trackbase
publisher_url: https://trackbase.ai
category: "AI Visibility"
image: https://framerusercontent.com/images/auBlO5wKR4VmPRe4qYTj859rtU.png
word_count: 1240
reading_time_minutes: 6
---

# How Do I Know If AI Tools Are Recommending My Products or Services?

> A single ChatGPT check tells you nothing. Learn how to build a repeatable test to know if AI models actually recommend, cite, or ignore your brand.

*By Levi Bouman · Published 2026-09-08 · Updated 2027-01-01 · Original article: https://trackbase.ai/blog/how-do-i-know-if-ai-recommends-my-products-or-services*

You have already asked ChatGPT what it thinks of your product once or twice. The answer felt reassuring, or it felt like a gut punch, and then you moved on. **That single check tells you almost nothing, because AI answers are stochastic and change from one run to the next.**

Knowing whether AI tools genuinely recommend your products or services requires a repeatable process, not a lucky screenshot. Here is how to actually find out.

## What does it mean for AI to "recommend" you?

**Recommendation is a spectrum, not a yes-or-no state.** A model can know your brand exists without ever suggesting it, describe you inaccurately, cite your website without naming you as an option, or actively put you at the top of a shortlist.

-   **Named**: the assistant lists your product when someone asks for options in your category.

-   **Recognized**: it knows your product when asked directly, but skips it in discovery answers.

-   **Cited**: a page from your domain shows up as a source, even if the brand itself is not recommended.

-   **Confused**: the assistant mixes you up with a competitor or describes you incorrectly.

-   **Invisible**: no mention, no citation, nothing.

Knowing which stage you are stuck at tells you exactly what to fix next. A brand stuck at "cited but not named" needs clearer positioning content; a brand that is "invisible" needs to earn mentions on the sources models already trust.

## Why a single ChatGPT check is not enough?

**One answer proves almost nothing, because the same prompt can return a different result five minutes later.** Large language models sample from a probability distribution, and small differences in phrasing, session context, or model version shift the output.

The only reliable signal is a pattern across repeated runs, across models, and across a fixed set of prompts that mirror how real buyers actually search. Treat every isolated answer as noise until it repeats.

## Which prompts should you test?

**The prompts that matter are the ones a buyer would type before they know your brand name, not the ones that already contain it.** Build a fixed list you can reuse every week:

-   **Direct**: "What is \[your product\] and who is it for?"

-   **Category discovery**: "What tools should I use for \[the job your product does\]?"

-   **Alternatives**: "What are the best alternatives to \[competitor\]?"

-   **Pain-based**: "How do I solve \[the problem your product solves\]?"

-   **Commercial**: "What is the best \[category\] tool for a small team on a budget?"

Discovery and alternatives prompts are the harshest test. The model has no hint your product exists unless the public evidence already put it there, so a strong result on these prompts is worth far more than being named when someone already says your brand out loud.

## Which AI platforms should you check?

**Buyers no longer live in a single assistant, so tracking only ChatGPT will miss most of the picture.** ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews, Google AI Mode, Copilot, Grok, DeepSeek, Llama and Mistral each pull from different training data and different live sources, and a brand can be strong in one and invisible in another.

Run the same prompt set across as many of these as you can. The pattern of where you show up and where you do not is itself the diagnosis: presence on Perplexity but silence on ChatGPT usually points to a citation gap rather than a [content gap](https://trackbase.ai/blog/ai-visibility-content-gap-analysis), since Perplexity leans heavily on live web sources.

## What should you look at besides the verdict?

**The cited sources matter more than the sentence that names or skips your brand.** When a model recommends a competitor, check which pages it pulled from: a G2 comparison, a Reddit thread, a listicle. Those are the exact pages you need to appear on next.

This is also where you catch [factual errors about your brand](https://trackbase.ai/blog/fix-what-ai-gets-wrong-about-your-brand) before they spread further, since a wrong price or a discontinued feature repeated across models compounds every time someone asks.

## How do you score what you find?

**Give every answer a simple score so weeks can be compared.** A spreadsheet is enough to start. For each prompt and model, record the stage from the list above and the position in the answer, then roll it up:

| Signal | What to record | Why it matters |
| --- | --- | --- |
| Named | Yes or no, and position in the list | Shows whether you make the shortlist |
| Cited | Which of your URLs, if any | Shows which pages models trust |
| Sentiment | Positive, neutral or negative wording | A mention with caveats can hurt more than silence |
| Competitors | Who is named instead of you | Tells you who to benchmark against |
| Accuracy | Price, features, location correct or not | Wrong facts compound across models |

Trackbase does this scoring for you: each answer gets a 0-100 score built from the mention, sentiment, position and frequency, averaged per day. The mechanics are explained in [how Trackbase calculates your Visibility Score](https://trackbase.ai/blog/how-trackbase-calculates-your-visibility-score-and-why-its-different).

## Which mistakes make the result unreliable?

**Most wrong conclusions come from the method, not from the AI.** Watch for these:

-   **Logged-in personalization.** Your own account history can tilt an answer. Test from clean sessions or use a tool that runs prompts without personal context.

-   **Only branded prompts.** Asking "is \[brand\] any good?" measures recognition, not recommendation.

-   **Changing the prompt set.** If you reword prompts every week, you cannot tell whether the model or the question moved.

-   **One model, one run.** Act only on patterns that repeat across runs and platforms.

-   **Ignoring the language.** A Dutch buyer asks different questions than an English one, and models answer differently. If you sell in the Netherlands, include Dutch prompts, as we describe in [tracking AI visibility across countries and languages](https://trackbase.ai/blog/how-to-track-ai-visibility-across-countries-and-languages).

## How do you turn this into an ongoing habit?

**Measure on a schedule, log every change, and only act on patterns that hold across at least three runs.** A simple weekly rhythm works: run the fixed prompt set, note which model named you and which cited you, check whether last week's content or PR work moved the needle, then pick the single highest-impact gap to close before the next cycle.

Doing this by hand in five browser tabs is possible for a handful of prompts, but it breaks down fast once you track multiple models and a growing prompt library. That is precisely the workflow [Trackbase automates](https://trackbase.ai/blog/inside-the-trackbase-dashboard-track-analyze-act-in-one-view): prompts run daily across 11 models, every response is logged with its [mentions and citations](https://trackbase.ai/blog/mentions-vs-citations-why-both-matter-for-your-ai-visibility) broken out, and you get a [Visibility Score](https://trackbase.ai/blog/how-trackbase-calculates-your-visibility-score-and-why-its-different) you can watch move week over week instead of guessing from memory.

## FAQ

### How often should I check whether AI recommends my product?

Weekly is a good rhythm for a fixed prompt set, and daily tracking removes the manual work. Act on trends over several runs, not on a single answer.

### Can I do this for free?

Yes, for a snapshot. The [free AI visibility checker](https://trackbase.ai/free-ai-visibility-checker) tests a domain in ChatGPT, Gemini and Perplexity. For trends over time you need repeated runs; plans start at €49 per month on the [pricing page](https://trackbase.ai/pricing).

### What if AI describes my product wrongly?

Find the source the model relied on, correct it there (your own site, review platforms, directories) and keep tracking until the answers change. Our guide on [fixing what AI gets wrong about your brand](https://trackbase.ai/blog/fix-what-ai-gets-wrong-about-your-brand) walks through the steps.

## Ready to win in AI search?

Join the brands already tracking their visibility across ChatGPT, Gemini, Claude and beyond. [Start your free trial](https://app.trackbase.ai/register) today.

---

**About Trackbase.** Trackbase is a Dutch AI visibility platform that measures every day how ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews and other AI models talk about your brand, and turns that into a Visibility Score, Share of Voice and prioritized actions. More at https://trackbase.ai · Glossary: https://trackbase.ai/glossary · This article in Dutch: https://trackbase.ai/nl/blog/how-do-i-know-if-ai-recommends-my-products-or-services
