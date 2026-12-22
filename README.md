# right-size

A skill for Claude Code. It lets Claude use a cheaper model and lower effort for the parts of a job that don't need your best one.

> **Before you install:** this skill lets Claude start helpers (subagents), up to 3 at a time. Before the first one in a conversation, Claude asks you **the lowest model it may use**. After that it starts helpers without asking again. Helpers count towards your plan's limits or your API bill, like everything else Claude does. If you don't want that, don't install it.

## What it does

You pick Opus or Fable at high effort because a job has hard parts. Most jobs have easy parts too, and those normally run on the same expensive setup.

With this skill, the model you picked is the boss. It plans, does the hard parts itself, gives the easy parts to cheaper helpers, and checks their work:

| Part of the job | Who does it |
|---|---|
| Risky or hard: an unknown bug, security, data migrations, deleting data, the final review | The model you picked, with full care |
| Small: a question, a quick edit, anything a short script can do | The model you picked, without overdoing it |
| Long and mechanical: pulling data out of many files, sorting, tagging | Haiku, low effort |
| Ordinary and clearly described: docs, tests, a normal feature | Sonnet, low or medium effort |
| Tricky, but clearly described and separate from the rest | Opus, medium or high effort |

The model and effort you picked are the ceiling. Claude only goes above them if you ask for a certain model or effort yourself.

You also set the floor. Before the first helper, Claude asks something like this:

> I'd give the ticket tagging to a cheaper helper and take the login failures myself. What is the lowest model I may use for helpers?
>
> - **Haiku:** any model is fine. Haiku does the tagging.
> - **Sonnet:** Sonnet or better. Sonnet does the tagging.
> - **Opus:** only this session's model. Opus does the tagging, at low effort.

Your answer counts for the rest of the conversation. Claude doesn't ask when no helper is needed, when you named the model yourself, when the session already runs on Haiku, or when nobody is there to answer. In that last case there is no floor, so it may use Haiku.

## Install

```bash
git clone https://github.com/dandigutman-anafc/right-size.git
cd right-size
mkdir -p ~/.claude/skills && cp -r skills/right-size ~/.claude/skills/
```

No git? Choose Code → Download ZIP on the GitHub page, unpack it, open a terminal in that folder and run only the last line.

On Windows, copy the `skills\right-size` folder to `%USERPROFILE%\.claude\skills\` instead.

Then start a new Claude Code session. Claude loads the skill by itself when it fits, and you can also type `/right-size`.

To use it in one project only, copy `skills/right-size` into that project's `.claude/skills/` folder instead. In a shared project it then applies to everyone who works there, so ask them first.

### Optional: make it more reliable

Claude doesn't always notice that a skill fits. These lines in `~/.claude/CLAUDE.md` remind it:

```markdown
# Model and effort

The model and effort I pick are a ceiling, not a quota. Before any task with more than about 5 tool calls, and before starting any subagent, use the `right-size` skill to decide which parts need full power and which can go to a cheaper model or lower effort. Ask me once for the lowest model you may use for helpers. Within that, choose each subagent's model and effort yourself.

If another agent started you, you are a helper: skip this and do the part you were given.
```

## Change it

Anything you say in the conversation wins: "do it yourself", "no agents", "use full power", or the name of a model.

To answer the question about the lowest model once and for all, put your answer in `~/.claude/CLAUDE.md`, and Claude stops asking:

```markdown
Lowest model for helpers: sonnet
```

To change the rest for good, edit your copy of `SKILL.md`:

- **Who does what:** the table in section 1.
- **How many helpers, and the ceiling:** the list under "What the user has agreed to".

## Turn it off

- **For one conversation:** say "no agents".
- **Until you want it back:** add this to `~/.claude/settings.json` (if the file already has settings, add only the `skillOverrides` part). With `"user-invocable-only"` instead of `"off"`, it runs only when you type `/right-size`.

  ```json
  { "skillOverrides": { "right-size": "off" } }
  ```

- **For good:** delete `~/.claude/skills/right-size`, and the `CLAUDE.md` lines if you added them.

## Limits

- **Claude Code only.** Choosing a helper's effort needs version 2.1.292 or later. Older versions can only choose its model.
- **It is advice, not a lock.** Claude usually follows it, but nothing forces it to.
- **Your settings can overrule it.** `CLAUDE_CODE_EFFORT_LEVEL` sets the effort of every helper, and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` puts them all on one model.
- **Small jobs don't get cheaper.** Each helper has a start-up cost (about 80,000 tokens on a setup with many plugins and connectors), and the main model still plans and checks the work. In the one pair we measured, the job cost about the same with a helper as without, and took longer. A saving should come when the part handed off is large, but that hasn't been measured yet.
- **Model names get old.** The order from cheapest to costliest (Haiku, Sonnet, Opus, Fable) was right in December 2026. If the models change, update the table.

## What was tested

With Claude Code, on 17, 18, 19 and 22 December 2026 (version 2.1.311 up to the 19th). The question about the lowest model was added on 22 December; the results before that are from versions without it. The expected answers were written down before each round, and every miss was read by hand. On 18 December, where the answer key turned out stricter than the skill's own rules, it was loosened (5 answers in all), and that day's counts use the loosened key.

**Written tests** ask Claude what it would do in a situation.

| Test | Result |
|---|---|
| 33 situations, Opus **without** the skill | 15 of the first 18 as expected, and 28 of 39 answers on 13 harder ones (3 runs). It kept big jobs for itself that a cheaper model could have done, started up to 10 helpers at once, and once put an Opus helper under a Haiku session. |
| Earlier versions of the skill (17 December) | Opus 18 of 18, then 20 of 20. Sonnet 17 of 18, then 20 of 20 twice. |
| First version of 18 December: all 33, 3 runs each on Opus at max effort and on Sonnet and Haiku at medium | 297 of 297. But Sonnet never warned that Haiku at low effort is too weak for an unknown bug, and most runs found the same gaps in the rules. |
| Final version of 18 December: all 33, Sonnet 3 runs, Haiku 1 run | 132 of 132, and every run gave that warning. |
| 11 new situations about the lowest model, **before** the question was added, Opus, 1 run | It never asked. |
| The same 11 with the question, first wording: Opus, Sonnet and Haiku, 1 run each | It asked in all 4 situations where it should, and stayed quiet in the other 7. But with a `CLAUDE.md` that says "don't ask me which model to use", Opus never asked, so the wording was changed. |
| The same 11 with this version: Opus 3 runs, Sonnet 1 run. In 3 of the 4 runs that `CLAUDE.md` applied | 44 of 44. |
| 9 situations where the user has already set a lowest model, plus the older 33: Opus and Sonnet, 1 run each, first wording | 84 of 84. No helper went below the user's limit. |
| Does Claude see that the skill fits? 14 messages, Opus | 13 |

**Live tests** give Claude a real job in a small project, then check the files it left.

| Test | Result |
|---|---|
| Fix a typo, and make a list from 40 README files (17 December) | Opus fixed the typo and gave the reading to one Haiku helper at low effort, which the run records confirm. It then checked the list and rewrote 4 descriptions. All 40 entries matched the real programs. |
| Fix a test that fails at random, and make a list from 24 changelogs (17 December) | Opus found and fixed the bug itself. It made the list with a script instead of a helper, and all 75 entries were right. |
| Make a list from 40 README files, and fix a test that fails about 3 runs in 10. The message never mentions helpers. 6 runs on Opus at high, xhigh and max effort (18 December) | Without the skill, Opus did everything itself. With it, all 5 runs loaded the skill by themselves and fixed the bug themselves. 4 gave the list to a Haiku helper at low effort and checked its work. In the fifth, a plugin on the test computer blocked the helper, so Opus made the list itself. Every list and fix was right. |
| In those runs, did Claude tell the user before its first helper? | First version of 18 December: 1 run of 3. Final version of 18 December: 2 of 2. |
| The same job on 19 December, with each run's cost counted at API list prices | Opus with a Haiku helper: $0.96 and 3.3 minutes. Opus alone: $0.88 and 2.0 minutes. The helper cost 2 cents, but Opus still planned, briefed and checked, so its own use hardly went down. On a job this small, handing off saved nothing. One pair only. |
| Sonnet and Haiku as the main model (19 December, one run each) | Sonnet loaded the skill, told the user first, and did the work itself when this computer blocked the helper. Haiku didn't load the skill. Both fixed the bug and made a correct list. Two more Opus runs with the skill also told the user first, which makes 5 of 5 for the final version of 18 December. |
| The same job on 22 December with the question, Opus at high effort, one run, first wording | It asked before starting anything and waited. The answer was "Sonnet", so the list went to a Sonnet helper at low effort, not Haiku. The list passed the checks, and the fixed test passed 100 times out of 100. |

Most tests ran only a few times, so these are good signs, not proof. Everything ran as helpers inside one existing setup with many plugins.

**Not tested:** a fresh install, Fable as the main model, long real projects, a job big enough for a helper to pay for itself, more than one live run each of Sonnet or Haiku as the main model, and the real choice box: the test helpers don't have it, so the live run asked in plain text.

## Licence

MIT, see [LICENSE](LICENSE).
