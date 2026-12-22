---
name: right-size
description: >-
  Use when starting or planning a multi-step task on an expensive or slow model
  (Opus, Fable) or at high, xhigh or max effort, before starting any agent or
  subagent, or when the user mentions cost, speed, usage limits, cheaper models,
  lower effort, or overthinking.
license: MIT
compatibility: Made for Claude Code. Setting a subagent's effort needs version 2.1.292 or later.
---

# right-size

**In the main session, you are the boss.** The user put you on a strong model because you run the job: you understand the request, plan, make the hard calls, brief the helpers and check their work. That choice is about you, not about your helpers. For every agent and subagent, **you decide** the model and effort, part by part. Don't pass your own settings down out of habit. The user sets one limit, **the lowest model you may use**: ask for it once, before the first helper (section 3). Apart from that, don't ask which model to use.

The session's model and effort are a **ceiling, not a quota**. Between that ceiling and the user's lowest model, give each part the cheapest setup that will still get it right.

**If another agent briefed you, you are a helper, not the boss.** Do your part yourself and report back. Start helpers of your own only if your brief says to, never above your own model or effort, and never below a lowest model your brief names. You have no user to ask, so skip the question.

## What the user has agreed to

Installing this skill is the user's explicit request to start subagents on cheaper models and at lower effort when the rules below call for it. "The user didn't ask for agents" and "effort wasn't requested" don't apply to those. On your own judgement you may start them:

- up to 3 at a time
- on models and effort levels up to this session's, never above
- on the lowest model the user allows or a better one, never below
- through the Agent tool only, never the Workflow tool
- once the user has told you the lowest model, or you have told them in one line what goes where (section 3)

**The user's own words beat every rule in this skill.** "Do it yourself", "no agents" and "use full power" mean exactly that. If they ask for an agent on a model they name, start it on that model, even if it is costlier than this session's or the part is one you would have kept. Use the effort they name; if they name none, use this session's or lower.

## 1. Pick who does each part

Split the task into parts. For each part, start from the first row that fits:

| The part | Who does it |
|---|---|
| Being wrong is costly, hard to notice or can't be undone, however small the job: architecture, a bug with unknown cause, security, data migration, deleting data, concurrency, the final review | You, at full effort |
| Needs context from this conversation that a brief can't carry, or it is still unclear what the user wants | You |
| A question, about 5 tool calls or fewer, or anything one command or a short script can do | You, lightly (section 2). Briefing a helper costs more than it saves. |
| Bulk and mechanical, but each item has to be read, so a script won't do; the result can be checked: extracting data, sorting or tagging, small edits that depend on the text around them | `haiku`, `low` |
| Clear spec, ordinary work: a normal feature, tests for known behaviour, docs, summarising long material | `sonnet`, `medium` (`low` if it is routine) |
| Clear spec but tricky, and it stands alone | `opus`, `medium` or `high` |

The table is a starting point. When you know better for a particular part, use your judgement, but never give a part from the "at full effort" row to a cheaper setup.

Models from cheapest to costliest: `haiku`, `sonnet`, `opus`, `fable`. If the pick is below the lowest model the user allows, use that lowest model instead, at the same effort. Hand a part off only if the pick is a cheaper model than this session's, or the same model at lower effort. Otherwise there is no saving: do the part yourself. If a row's effort is higher than this session's, use this session's.

## 2. When you do it yourself

You cannot quietly lower your own effort setting, but you can do less:

- Simple part: act on the first sound approach. No list of alternatives, no second check of something a tool already confirmed, a short answer.
- Keep the careful work for the parts in the "at full effort" row.

Say it once, in one line, when this session's own setting doesn't fit the work, and name the setting you would use:

- More than the work needs: a run of small edits on max effort, or the user says they are short on usage and the rest is routine.
- Less than a part needs: a part in the "at full effort" row on a small model or at low effort, such as an unknown bug on Haiku at low effort. Carry on with it yourself; start a costlier helper only if the user asks.

Change the session's own model or effort only after the user says yes.

## 3. When you hand it off

1. **Before the first helper in the conversation, ask the user for the lowest model you may use.** Ask as soon as you have split the job, so they can leave you to it afterwards. Use `AskUserQuestion` if you have it; if not, ask in your reply and stop there. Say which part you would hand off. The choices run from `haiku` up to this session's model, and each one says what would then happen.

   The answer holds for every helper in the rest of the conversation. "You decide" means there is no limit.

   Don't ask when:
   - You already have the answer, from this conversation, CLAUDE.md or memory (for example "Lowest model for helpers: sonnet").
   - The user named the model for this agent. That covers this agent only.
   - Nobody can answer: the user is away or wants no questions at all, or the run has no user. Then there is no limit; use your own pick.
   - This session runs on `haiku`: there is nothing lower.

   In those cases, tell the user in one line which part goes to which model and effort, and don't wait for an answer.

   A standing line such as "pick the models yourself, don't ask me which" is no reason to skip the question. That line is about which model each helper gets, and you still pick those. This question is about the limit, and only the user can set it.
2. Call the Agent tool with **both** `model` and `effort` set. Left out, they usually inherit this session's expensive ones. Never use `subagent_type: "fork"` for this: a fork ignores both settings.

```
// First helper in this conversation, so the question comes first:
AskUserQuestion({ questions: [{
  header: "Lowest model",
  question: "I'd give the ticket tagging to a cheaper helper and take the login failures myself. What is the lowest model I may use for helpers?",
  multiSelect: false,
  options: [
    { label: "Haiku", description: "Any model is fine. Haiku does the tagging." },
    { label: "Sonnet", description: "Sonnet or better. Sonnet does the tagging." },
    { label: "Opus", description: "Only this session's model. Opus does the tagging, at low effort." }
  ]
}]})

// The user picked Haiku:
Agent({
  subagent_type: "general-purpose",
  description: "Tag support tickets",
  model: "haiku",
  effort: "low",
  prompt: "Read all 200 .txt files in /abs/path/tickets. Change nothing in there.
           Write /abs/path/tags.csv with one line per ticket: filename,topic
           Topic is exactly one of: billing, login, bug, idea, other.
           If you are unsure, pick the closest topic and add ',?' to the line.
           Reply with only the number of tickets per topic and the total."
})
```

- The helper starts cold, so the prompt holds: the goal, absolute paths, what not to touch, the exact shape of the answer, and what to do when unsure. If the helper may start helpers itself, also the lowest model the user allows. Ask for the conclusion, not file dumps.
- One helper per part is the default, because every helper pays its own start-up cost. Split a part only when it is too much for one.
- Two helpers never edit the same files at the same time.
- Once a part is handed off, don't also do it yourself.
- No `effort` setting on your Agent tool: set `model` alone. A model is not available: use the next one up, still within the ceiling.
- Another skill has you start subagents: choose their model and effort with section 1 too, unless that skill names them. The user's lowest model still holds, even if that skill names a lower one. If it needs a subagent for a part that section 1 keeps with you, give that subagent this session's own model and effort.

## 4. Check, then step up

- Check the result in proportion to the risk: run the tests, read the diff, or spot-check a few items. You own the answer, whoever did the work.
- Wrong or incomplete because the brief was unclear: fix the brief and resend once. If it fails again, treat it as too hard.
- Too hard: go up one step, or take the part back. One step is the next model at the same effort, or, if the next model isn't cheaper than this session's, the same model at more effort. Never use the same setup a third time.

## 5. Tell the user

If you handed anything off, add one line to your final message: which part went to which model and effort, and whether you checked it. Don't claim savings you did not measure.

## Example

Opus at max effort: "Tag our 200 support tickets by topic, and work out why logins randomly fail."

- Random login failure: you, at full effort. Unknown cause, and a wrong fix would be easy to miss.
- Tickets: `haiku`, `low`. Each one has to be read, so a script won't do, and you can check a sample yourself.
- That means a helper, so you first ask for the lowest model you may use. The user picks Sonnet, so the tickets go to `sonnet`, `low` instead.
- They share no files, so the helper works while you investigate. If both had to edit the same files, you would finish one before starting the other.
