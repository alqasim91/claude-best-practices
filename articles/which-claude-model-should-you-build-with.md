# Which Claude model should you build with?

| | |
|---|---|
| **Original** | [Which Claude model should you build with? Fable, Opus, Sonnet, or Haiku](https://claude.dev/blog/which-claude-model-should-you-build-with/) |
| **Author** | Addy Osmani |
| **Published** | November 9, 2026 |
| **Visual page** | [Open the one-page version](https://alqasim91.github.io/claude-best-practices/articles/which-claude-model-should-you-build-with/) |

This is a plain-English summary in our own words. Read the original for the benchmarks, API details and migration notes.

## In one minute

There are four Claude models you can use today: Haiku 5.5 (cheapest and fastest), Sonnet 5.5, Opus 5.5 and Fable 5.2 (most capable). The article's advice is to start most work on Opus at `medium` effort, move down to Sonnet for well-scoped jobs and chat, move down again to Haiku for high-volume sorting and side jobs, and move up to Fable only for the hardest projects.

It also says that the price per token is the wrong thing to compare. What matters is the cost of a **finished** task: a bigger model sometimes finishes with fewer tokens, and a few hard tasks often make up most of the bill. So before you switch to a bigger model, give Claude a way to check its own work, then try turning up its effort.

## What changed

| Before | Now |
|---|---|
| Pick the biggest model to be safe | Start on **Opus at `medium`**. It costs half as much per token as Fable and fits most coding and knowledge work. |
| Results disappoint, so switch to a bigger model | Go in this order: let Claude **check its own work** with a test, build or script, then **raise effort** one step, then **move up a model** at a lower effort. |
| Compare models by price per token | Compare **cost per finished task**. In one test, 2 problems out of 20 made up 43% of the spend. |
| Every helper runs on your main model | **Subagents** that search files, read logs or summarize run on Haiku or Sonnet. Code edits and judgment calls stay on the main model. |
| Switch models whenever you like | Switch **at a natural break**. Each model keeps its own cache, so the first turn on a new model pays full price to rebuild it. |
| One model does a huge job alone | A strong **lead model splits the work** among cheaper workers. An Opus lead with up to 25 Sonnet workers cost about a third less than Opus alone, with about the same score. |

**Which model for which job:**

| Job | Start on |
|---|---|
| Sorting, tagging, pulling data out of text at volume | Haiku |
| Helpers that search files, read logs, summarize | Haiku or Sonnet |
| Chat, bug fixes, features built from a clear spec, everyday documents | Sonnet |
| Everyday engineering, debugging, bigger features, computer use | Opus |
| Major refactors, migrations, architecture, deep research | Fable |
| Not sure | Opus at `medium` |

List prices per million tokens (input / output): Haiku $0.10 / $0.50 (more above 100K tokens of prompt), Sonnet $2 / $10, Opus $4 / $20, Fable $8 / $40. All four read up to 1 million tokens at once.

The rule of thumb the article keeps coming back to: *turn the effort dial before you change models.*

## Do this

### 1. Run the setup prompt once

Open Claude Code in any folder and paste this. It adds two low-cost helpers to `~/.claude/agents`, which every local project reads.

```text
Set up low-cost helper subagents in ~/.claude/agents, based on this article: https://claude.dev/blog/which-claude-model-should-you-build-with/
1. Create an Explore subagent (name: Explore) with model: haiku and only the Read, Grep and Glob tools, so searching my files doesn't run on my main model.
2. Create a log-reader subagent with model: haiku and only the Read, Grep and Glob tools. It reads test output and logs and reports, for each failure, the file, the test name and the first error line. It never edits files.
3. Show me both files before you save them.
```

A subagent you name `Explore` replaces the built-in one, which otherwise runs on your main model. Claude Code picks up new agent files within a few seconds, with no restart.

### 2. Then work through these

1. **Match the model to the job.** Type `/model` and pick from the table above. In the picker, `Enter` saves it as your default and `s` uses it for this session only.
2. **Let Claude check its own work first.** Before you reach for a bigger model, make sure it has a test, build or script it can run to see whether it's right.
3. **Turn effort up before you switch models.** Type `/effort high` to raise it one step from `medium`, and `/effort status` to see where it is. Past `high`, try the next model up at a lower effort instead, since it can cost the same.
4. **Switch at a break.** Run `/compact` before you change models, or start a fresh session with a short written plan.
5. **Test on your own work before you change your default.** Run one real task on two models with `/model` and compare what `/usage` reports. Do this before you make the `opusplan` setting (plans with Opus, builds with Sonnet) or any other mix your default.

## My setup: Sonnet first, Opus reviews the plan

*This part is Alqasim's own setup, not advice from the article. The section after it compares the two honestly.*

I used to run Opus in my main chat. It worked fine, but as I took on more projects it became a bottleneck, and every small question spent Opus tokens. Now **Sonnet does almost everything**: it chats with me, plans with me and builds. **Opus checks the plan once**, right after I confirm it and before any code is written. I get Opus's judgment where a mistake costs the most, and Sonnet's speed and price everywhere else.

How it runs:

1. I plan the work with Sonnet in the main chat.
2. I confirm the plan.
3. Sonnet sends the plan to a **plan-reviewer** helper that runs on Opus and can only read files.
4. Opus reports bugs, risks and better options, most serious first.
5. Sonnet shows me the findings, I pick which fixes to take, and Sonnet updates the plan and builds.

Small plans (one file, three steps or fewer, or a quick fix) skip the review, so Opus isn't spent on tiny jobs.

### How it's built

Two pieces, both in your global config so every project gets them:

- **A subagent file**, `~/.claude/agents/plan-reviewer.md`, with `model: opus` in its header. A model set in the agent's own file wins over the general subagent default, so the reviewer always runs on Opus while your main chat runs on Sonnet. Its only tools are Read, Grep and Glob, with no Bash, so it can't change files.
- **A rule in `~/.claude/CLAUDE.md`** that tells the main chat when to call the reviewer and what to do with its answer.

Paste this into Claude Code once:

```text
Set up my "Sonnet first, Opus reviews the plan" workflow in my global Claude Code config. Show me every change before you save it.

1. In ~/.claude/settings.json, set "model" to "sonnet". Keep everything else as it is.

2. Create ~/.claude/agents/plan-reviewer.md with exactly this content:

---
name: plan-reviewer
description: Reviews a confirmed implementation plan before any code is written, and reports bugs, risks and better options. Use right after the user confirms a plan that isn't small.
tools: Read, Grep, Glob
model: opus
---

You review a plan the user has already confirmed. You never write or edit files.
Read the plan you're given and the files it names, then report, most serious first:
1. Bugs: steps that won't work as written, wrong assumptions about the code, missing steps.
2. Risks: anything that could lose data, break something that works today, or be hard to undo.
3. Better options: a simpler or safer way to reach the same result.
4. Checks: how the work should be tested before it's called done.
Keep it short. If the plan is sound, say "No changes needed". Don't rewrite the whole plan.

3. Add this section to ~/.claude/CLAUDE.md:

## Plan review by Opus
After I confirm a plan, and before you write or change any code:
- If the plan is small (one file, three steps or fewer, or a quick fix), skip the review and start.
- Otherwise, send the full confirmed plan to the plan-reviewer subagent. It runs on Opus and only reads.
- Show me its findings as a short list and say which ones you'd apply.
- Apply only the fixes I agree to, then build.
- If I say "skip review", skip it for that plan.

4. Check that the CLAUDE_CODE_SUBAGENT_MODEL_FORCE environment variable isn't turned on, because it would make the reviewer ignore model: opus.
```

To check it works, confirm a plan of four steps or more and watch for the plan-reviewer running before any file changes.

### Where my setup and the article differ

- **The article's default is Opus, not Sonnet.** It suggests Sonnet for chat and well-scoped work, which matches how I use it most of the time. For migrations, performance work, architecture or anything I'd call hard, the article would start on Opus or Fable, so for those I switch the main chat with `/model`.
- **The article keeps code edits on the stronger model.** In my setup Sonnet writes the code and Opus only checks the plan. That's close to the `opusplan` setting, which the article says to measure before you make it your default. Opus's review doesn't look at the finished code, so I still run the tests and a `/code-review` in a fresh session (from [entry 1](rethinking-claude-code-best-practices.md)) before I accept a big change.
- **The article is cautious about "advisor" pairings.** Its built-in advisor tool (in beta) pairs a cheap model with a stronger one it asks for help, and in its tests none of those pairings clearly beat the cheaper model alone. My review is a single, planned check rather than an on-demand advisor, but the lesson holds: compare a few real tasks with `/usage` instead of assuming it saves money.
- **Where they agree:** the article says to keep the expensive model's context lean and let it focus on decisions. The Opus reviewer only sees the plan and the files it names, so it runs in a small, fresh context and returns a short answer.

## Words you'll see

- **Token**: a small piece of text, roughly three quarters of a word. Models are priced per million tokens read and written.
- **Effort**: how hard the model thinks before it answers. Higher effort means more thinking, more checking and more cost. The levels are `low`, `medium`, `high`, `xhigh` and `max`.
- **Subagent**: a helper Claude starts for one job. It works in its own space and hands back a short summary, and it's billed at the price of whatever model it runs on.
- **Cache**: text the model has already read, which costs much less to send again. Each model keeps its own.
- **Context**: everything the model is holding in mind for the current conversation.
- **opusplan**: a Claude Code setting that uses Opus while planning and Sonnet while building.

## Read the original

[Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/) by Addy Osmani covers more: the benchmark numbers behind each recommendation, fast mode, the advisor tool, how thinking carries over between models, what to check before you move an app to a new model, and a step-by-step way to measure models on your own tasks.

---

*Unofficial summary, not affiliated with Anthropic. Back to [all articles](../README.md).*
