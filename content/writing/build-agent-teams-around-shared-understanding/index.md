---
title: "Build agent teams around shared understanding"
description: "Design agent teamwork so people can follow decisions, help with blockers and review the solution while changes remain manageable."
seo_description: "How to organise AI agent teams around clear decisions, useful objections and reliable handoffs, while preserving the human context needed to guide the work."
date: 2026-12-13T09:00:00+01:00
publishDate: 2026-12-13T09:00:00+01:00
draft: false
publication:
  status: "approved"
  reviewed_by: "Marc Gelpí"
  reviewed_at: "2026-12-06"
  privacy_reviewed: true
---

{{< figure src="/writing/build-agent-teams-around-shared-understanding/cover.webp" alt="Three folded-paper forms share a petrol-blue route across an unfolded plan. A hand draws a junction with a pencil." width="1672" height="941" >}}

An AI agent recently refused to help me integrate some assets into a personal experiment because of a copyright concern.

I could see why it raised the issue. I still disliked the refusal.

I want agents that question my judgment. Receiving that challenge can be uncomfortable, especially when I think the agent has missed my context.

**Why it matters:** As we delegate work to several agents, we also design how they cooperate with us and each other. Their ability to challenge a decision, ask for help and preserve context affects whether we can direct the work.

I would build an agent team around shared understanding: enough context for agents to cooperate and for a person to understand and influence the solution.

## Design how the agents work together

Google's [Project Aristotle](https://rework.withgoogle.com/intl/en/guides/understand-team-effectiveness) identified five dynamics associated with effectiveness in its teams: psychological safety, dependability, structure and clarity, meaning, and impact. How people worked together mattered more than assembling outstanding individuals.

Psychological safety includes being able to admit mistakes or disagree without fear of embarrassment or punishment.

That research gives me questions to ask about agents. It does not establish how to build an effective agent system.

I would carry over clear responsibilities and dependable contributions. I would also translate the freedom to question into agents that raise doubts, offer alternatives and challenge a proposal. Personal meaning still matters for the people doing the work. For agents, I would focus on the purpose of their task and the outcome they help achieve.

Design the agents together. Agree what each contributes, which decisions require human involvement and what information another agent needs to continue.

I would also test different language models for their strengths on different tasks. Their different training interests me as a possible source of variety. Whether that improves the team's result is something to check in use.

## Make objections useful enough to consider

The refusal in my experiment showed me how much the response matters. Mine was an internal experiment. I wanted the agent to understand the situation before deciding how its concern applied.

A restriction imposed by a rule needs an explanation of the boundary. A recommendation against an approach needs enough reasoning for me to assess it.

For a security concern, I expect a concrete account of what could happen, the consequences and an alternative. I also need the agent to understand the risk I am already managing. Changing direction has costs too.

That requires a conversation. I can dismiss an objection when I believe I know more than the person raising it. I recognise the same reaction in myself with an agent. Showing that it understands my context gives me a reason to consider its advice.

For a choice I can make, once I understand and accept the risk, I expect help reducing it. The agent can maintain its recommendation while helping me proceed. Repeating an objection we already discussed can block the work.

## Make blocked work possible to continue

A dependable agent should say when it cannot complete its part. I would expect it to explain:

- What it completed and what remains unfinished.
- What it tried and where it became blocked.
- What help it needs so someone else can continue.

The agent must report the task as unfinished while it still needs help. A completion message must reflect the state of the work.

This resembles someone raising a blocker in a daily meeting. A colleague might help them reason through it, or the team might return to a whiteboard and reconsider the approach.

With agents, I would consider help from another model as one option. Some problems also need a person to revisit the assumptions or the direction.

That person needs context. If the agents build more than the person understands, asking for human intervention may leave them trying to reconstruct decisions before they can help.

## Review while decisions can still change

I want agents to share important decisions, their reasons and the alternatives they reject. That lets me follow the solution without inspecting every step.

An [Architecture Decision Record](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions), or ADR, preserves the context and reasoning behind a significant architectural choice. Matt Pocock's [skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md) use ADRs selectively for decisions with meaningful reversal costs, reasoning a future reader would need, and genuine alternatives.

For important choices that are hard to reverse, I want to discuss the proposal before implementation makes changing it expensive. Writing the decision down supports that discussion. The person still needs to understand and decide.

I would organise work into small vertical slices: usable additions to the application that I can run and inspect. Those versions give me points to review the code and understand how the solution is developing.

Use those reviews to examine whether the application helps with the intended problem, alongside quality and the reasoning behind changes. Measure the time to finish the work, including review and corrections.

Before starting the next slice, check that you can explain the important choices and what they let you test.

