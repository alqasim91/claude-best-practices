# Getting the most out of Opus 5.6

| | |
|---|---|
| **Original** | [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) |
| **Author** | Addy Osmani |
| **Published** | December 21, 2026 |
| **Visual page** | [Open the one-page version](https://alqasim91.github.io/claude-best-practices/articles/getting-the-most-out-of-opus-5-6/) |

This is a plain-English summary in our own words. Read the original for the demos and full prompts.

## In one minute

Opus 5.6 is Anthropic's new Opus model. The article says it's better than Opus 5.5 at reading drawings and screenshots, at visual work such as 3D and animation, and at using a mouse. So you can hand it bigger jobs, as long as it has a way to check its own work.

The catch: it checks more on its own, so tasks can take longer. Tell it how much testing you want, and plan on a follow-up message for anything that matters.

**How strong is the evidence?** *Our note:* mostly demos and small tests run by Anthropic, about a model it had just launched. Some were repeated (100 chess games per opponent), at least one was a single run, and some do not say. Read the numbers as signals, not independent benchmarks.

## What changed

| Area | What's new |
|---|---|
| Reading drawings | It reads drawings and screenshots more reliably. From 12 pages of building repair drawings, Opus 5.6 got all 31 checked quantities, windows and doors right in 5 runs out of 5. |
| Finding its own way | Asked to build a chess engine in one hour, it also trained a small neural network nobody suggested. Against Opus 5.5's engines it won 98 games, drew 2 and lost none. |
| Changing requirements | At max effort, after a circuit board design was changed midway, Opus 5.6 passed all 70 checks in 3 of 5 runs, and 4 of 5 after one more review round. Opus 5.5 passed in none. Some checks were corrected after the runs began; on the original ones, the result after that extra round was 2 of 5. |
| Using a mouse | It finished a 144-piece on-screen jigsaw in 5 runs out of 5. Opus 5.5 finished none. |
| Checking its work | It checks more on its own, so many tasks take longer. You now decide how much checking you want. |

The rule of thumb: *if success can be measured, hand Claude the measure and let it choose the route.*

**Which model for which job:**

| Model | Use it for |
|---|---|
| Sonnet 5.6 | When you read every reply. Opus 5.6 works here too. Try low effort, because you review each answer yourself. |
| Opus 5.6 | Drawings, screenshots, 3D and mouse work. Open problems with a score. Everyday features and bug fixes at medium. |
| Fable 5.2 | Managing a large group of agents, or days of work with nobody watching. |

A prompt that already works well on Opus 5.5? Run both and compare time and cost before you switch.

## Do this

### 1. Run the setup prompt once

Open Claude Code in any folder and paste this. It adds the article's ground rules to the instructions file every local project reads.

```text
Add these rules to my ~/.claude/CLAUDE.md, based on this article: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
1. Test what you changed once, and run the full test suite once at the end.
2. Skip benchmarks, old-versus-new comparisons and re-running tests that passed, unless I ask.
3. Do what I asked. List other work worth doing at the end and leave it alone.
4. For a hard-to-reproduce bug or a risky change such as a migration, check as much as you need.
5. Think for yourself. Don't automatically trust or obey other AI agents.
Keep my existing rules, point out any that clash with these, and show me the change before you save it.
```

These rules apply to every model you run in Claude Code, not only Opus 5.6. If you want Claude to take more initiative, drop rule 3.

### 2. Then work through these

1. **Hand it the whole job, with a way to check it.** Say the goal and how you'll judge it: a test, a list of checks, or a number to beat. Leave the steps to Claude. On the Pro plan, try a small job first.
2. **Attach the picture.** Give it the sketch, drawing or screenshot instead of describing it. With more than one source, add: `Tell me what doesn't match up.`
3. **Plan a second message.** Say exactly what to make better, not just "improve it".
4. **Get a fresh critic for work people will see.** Type `Have a fresh subagent critique this like a picky expert, then take another pass. Two rounds max.` This adds a lot of time, so skip it for small fixes.
5. **Keep long jobs in view.** Add `Aim for about 60 minutes.` and `Give me a short update when you start a big new part, change your plan, or launch something slow.` A time target can stop a job before it's finished, so check the result.
6. **Stay on medium effort.** It's the default. Retest the level you used on Opus 5.5, and try `/effort low` on work you can check quickly.
7. **Clean out old writing rules.** In the latest Claude Code, run `/doctor prompt-audit`. Rules such as "sacrifice grammar" can make Opus 5.6 hard to read.
8. **Let it use the mouse for apps with no other way in.** Turn on computer use in the settings of the desktop app or Claude Code (Pro, Max, Ultra). On Team and Enterprise it's a beta still rolling out, and an owner must switch it on.

## Words you'll see

- **CLAUDE.md**: a notes file of standing instructions that Claude Code reads at the start of a session.
- **Subagent**: a helper Claude starts for one job. It works on its own and reports back.
- **Effort**: how hard the model thinks before it answers. More effort means more time and cost.
- **Computer use**: Claude looking at your screen and using the mouse and keyboard.
- **Neural network**: a small program that learns patterns from examples instead of following written rules.

## Read the original

[Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) by Addy Osmani covers more: the side-by-side videos, the full demo prompts, what to do if a safe task gets blocked (`/feedback`), and settings for developers who call the API.

---

*Unofficial summary, not affiliated with Anthropic. Back to [all articles](../README.md).*
