---
title: "When better coding models pay\u00a0off"
description: "How much review time would a better coding model have to save to earn its price?"
seo_description: "Compare coding models by the cost of a fix your team can maintain, including review time, discarded suggestions and the tools around the model."
date: 2026-12-06T18:05:00+01:00
draft: false
publication:
  status: "approved"
  reviewed_by: "Marc Gelpí"
  reviewed_at: "2026-12-06"
  privacy_reviewed: true
---

{{< figure src="/writing/when-better-coding-models-pay-off/cover.webp" alt="A petrol-blue clock weighs down one end of a scale. The opposite pan holds crumpled drafts." width="1672" height="941" >}}

A developer I worked with kept throwing away code from a cheaper AI model. Each time, he had to read enough of the suggestion to work out why he couldn’t use it. The company paid for those minutes too.

He’d had better results with more capable models on a few tasks. I asked for a Pro account so he could compare them in his daily work. He hasn’t had a chance to do that yet. [Staying Involved When AI Writes Code](https://marcgelpi.com/writing/staying-involved-when-ai-writes-code/).

With other developers using newer models, I’ve seen what a clearer first attempt can buy. They can follow the proposed change well enough to say which part needs work. I’ve seen fewer rounds of back and forth and fewer changes discarded altogether.

Satya Nadella asks how much intelligence a task is worth. His answer also depends on the context and tools available to the model. **For a coding model, I’d compare what it costs to deliver a change the team understands and can maintain.** [The Two Frontiers of Intelligence](https://x.com/satyanadella/status/2129601701812592963).

## Count the discarded attempts in the cost of a fix

I’d start with a type of bug the team fixes regularly. Agree up front on what a good fix looks like. The user can finish what they were trying to do. A test catches the bug if it returns, and a colleague can explain why the fix works.

The *harness* is the software around the model. It supplies context from the project, runs tools the model asks to use and passes the results back. Suppose the model can run the failing test this way. By the time a developer sees the first suggestion, the model may already have revised it after reading the error. In another setup, the developer has to run the test and paste the error back in. [How the Codex harness works](https://openai.com/index/unrolling-the-codex-agent-loop/).

If we switch models, write a clearer bug report and enable tests all at once, which change spared us a round of review? To judge the model itself, I’d switch models in the same harness and give each the same starting information. If the upgrade changes the whole setup, I’d compare the options the team can actually buy.

Across several comparable fixes, record what each setup costs and how much time people spend reading, testing and revising its suggestions. If someone abandons a suggestion and finishes the fix by hand, count that work too.

Suppose the upgrade costs the team an extra €30 a month, and you value an hour of developer time at €60. If the team delivers the same fixes to the same standard, **half an hour saved each month covers the upgrade**.

I’d gladly keep the review where a colleague works out whether a fix is sound. I’d like to spare them the third read of a suggestion that still misses the same requirement.

## Keep the cheaper model for work that’s easy to check

I’d start with the cheaper model for a small formatting function where the team can specify the exact output for each input. I’d try the more capable model where a mistake is harder to spot. A one-line change to a checkout rule can look right and still charge the wrong customers.

You can make that choice within a single job. Robert Matsuoka describes using Fable 5.2 to plan and coordinate complex work while Opus 5.5 handles much of the day-to-day coding. I expect teams can sustain that mix as usage grows, provided the handoffs save more work than they create. [Five Days With Fable 5.2 and Opus 5.5](https://hyperdev.matsuoka.com/p/five-days-with-fable-52-and-opus).

Before renewing, I’d sit down with the people who reviewed the changes. Which task would they give the cheaper model again tomorrow? Where would they pay extra to get a first attempt they could work with?
