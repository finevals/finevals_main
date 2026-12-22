---
title: "Market-data tool or web search: which gives an AI better numbers?"
description: "We gave AI models the same finance questions with no tools, with web search and with a licensed market-data tool. The last two scored about the same, but failed in different places."
author: "FinEvals.ai"
---

Connecting an AI assistant to a licensed market-data source sounds like the safe
choice. The data is governed, so the answers should be better than whatever the
model finds on the web. We ran an early test of that idea in December 2026.

Overall, the two came out about level. What differed was where each one failed.

## What we tested

We wrote 150 questions covering rates and Treasuries, foreign exchange, funding
and credit, options, security identifiers, and questions that should not be
answered as asked. The answer key came from public sources, such as official rate
publications, or from standard formulas.

Two AI models answered every question three times in each of three setups: with no
tools, with web search, and with a licensed market-data tool.

## What we found

Scores are given as ranges because this is an early result.

| Setup | Questions answered correctly |
|---|---|
| No tools | 40–50% |
| Web search | 75–85% |
| Market-data tool | 75–85% |

The gap between web search and the market-data tool was too small to call a winner.

**The market-data tool was stronger on prices and calculations.** It got over 90%
of questions right on exchange rates, bond prices for a specific security, and
security identifiers. Web search rarely found the price of an individual bond.

**Web search was stronger on published reference series.** Some overnight rates,
inflation-linked yields, credit spreads and volatility figures were not available
through the tool. Web search found many of them.

**Most failures were missing answers, not wrong ones.** When a source did not have
the data, the models usually said so. Made-up figures were rare in every setup.

## What this means if you are signing off

An overall score would have told you these two setups are interchangeable. They are
not. The useful questions are narrower:

- Which data does this tool not cover, and does the assistant say so when asked?
- Do the questions your users ask fall inside that coverage?
- When the assistant cannot answer, does that reach the user as "not available", or
  as a number from somewhere else?

A governed source controls where a number comes from. It does not tell you what is
missing.

## What this test does not show

- **The grades have not been checked by hand.** Answers were scored by fixed rules,
  and those rules can be wrong.
- **The questions were written with this tool's coverage in mind.** A different mix
  of questions would move the overall scores.
- **The limits on each setup were instructions to the models.** They were not
  enforced by the software, although the models' own logs show no breaches.
- **It covers one tool and two models at one point in time.** It is not a ranking of
  data providers.

We will update this post if checking the grades changes the picture.
