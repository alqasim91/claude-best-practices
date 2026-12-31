# How the Claude Code team thinks about verification

| | |
|---|---|
| **Original** | [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) |
| **Author** | Addy Osmani |
| **Published** | November 16, 2026 |
| **Visual page** | [Open the one-page version](https://alqasim91.github.io/claude-best-practices/articles/how-the-claude-code-team-thinks-about-verification/) |

This is a plain-English summary in our own words. Read the original for the full details.

## In one minute

The Claude Code team doesn't take "done" on trust. Claude runs its change and shows the result, and people judge that evidence. About 90% of the team's code is written and reviewed by Claude.

Give Claude a way to check its work and you can hand it more. If you invest in only one kind of test, pick one that uses the whole feature the way a person would.

**How strong is the evidence?** *Our note:* mostly how one team at Anthropic works, with few published numbers. One is from Anthropic's internal testing on creating structured files: a separate grader using a checklist of criteria improved success by up to 10 points. Read it as a signal, not an independent benchmark.

## What changed

| Area | Instead of | Do this |
|---|---|---|
| Who checks | Reading every change yourself | You define "done" and check the evidence. |
| What gets tested | Small code tests alone | The whole feature, used the way a person would. Small tests are faster, but can pass while the feature is broken. |
| What "done" means | Claude says it's finished | Claude has run the change and can show it working. |
| Repeat mistakes | Fixing the same miss again | Turn it into a rule or an automatic check, and prune old ones. |

*Our rule of thumb:* before Claude starts, decide how you'll know it worked.

## Do this

### 1. Run the setup prompt once

Open Claude Code in your project folder and paste this.

```text
Set up a way to check your own work in this project, based on this article: https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/
1. Create a skill called verify in .claude/skills/ that starts this app, tries what changed the way a user would, and shows me proof, such as a screenshot or the output.
2. In the skill, say: if a check still fails after three rounds, stop and tell me. Never skip or weaken a test to make it pass.
3. Run the skill once on a feature that already works, and fix the skill if it gets stuck.
Show me the files before you save them, and ask me if you can't tell how to start the app.
```

Then type `/verify` before you accept a change.

### 2. Then work through these

1. **Let Claude open the app.** For a website, install the Claude in Chrome extension and start with `claude --chrome`. For a phone app, connect an iOS or Android MCP. For a desktop app, turn on computer use.
2. **Ask for proof, not a promise.** Type `Show me it working: a screenshot and the steps you took.`
3. **Make the check automatic.** If the project has tests, type `/goal all tests pass, or stop after 20 turns`. Claude keeps working until one of those is true, or it hits a problem it can't fix.
4. **Turn a repeat mistake into a rule.** Type `Add a rule to CLAUDE.md, or a hook, so this can't happen again.` It will stop most repeats, not all.
5. **Don't let a change grade itself.** The team keeps its review rules where the change being checked can't edit them. The simple version: if Claude edits a test or a rule while making a change, read that edit before you accept it.
6. **Tidy up now and then.** Ask Claude to remove tests, check steps and rules that no longer help.

## My add-on: check the work from the planning stage

*This part is Alqasim's own, not advice from the article.*

Paste this into Claude, or any AI chat, while you plan your app. Then give the build prompt it writes to your coding tool.

```text
We're planning an app, and you'll help me write the build prompt for it. Add a way to check the work:

1. Split the build into phases I can open and try. A small app may need only one.
2. End each phase with "Done when": results I can check by using the app, not by reading code. Include one for wrong or missing input and, from phase 2, one that earlier phases still work.
3. For each phase, write 3 to 5 tests for me: what to do, with example values, and what I should see.
4. Put these rules in the build prompt:
- Before saying a phase is done, run the app and try it like a user would.
- Show me proof for each "Done when" line: a screenshot or the test output. If you couldn't check something, say so.
- Never remove or weaken a check to make it pass.
- If the same check still fails after three tries, stop and tell me what you found.
- Wait for my OK before the next phase.

If you can't tell what "done" means for a feature, ask me before you write the prompt.
```

From the article: run the real thing, show proof, stop after three tries, don't dodge a failing check. From my Better Build: phases you check one at a time, "Done when", wrong input, earlier parts still working, and tests for each phase.

Want it done step by step? [Better Build](https://claude.ai/artifact/5RS9LwHJy6Xhagns2SASLX), my own tool, asks you about your app and writes a phased build prompt, with a "Done when" list and 3 to 5 tests you can try in each phase. It needs a Claude sign-in.

## Watch it

My video on the same lesson: give AI a test it can run, and ask for proof. ["Done!" Is Not Done: Make AI Prove Its Work](https://youtu.be/C5Cf1l1IlwE)

## Words you'll see

- **End-to-end test**: a test that uses the whole app the way a person would, from first click to final result.
- **Skill**: a saved set of instructions Claude follows for one kind of job. You run it by typing / and its name.
- **Hook**: a command that runs by itself at a set moment, such as when Claude finishes.
- **MCP**: a plug that connects Claude to another tool, such as a phone simulator.
- **Computer use**: Claude looking at your screen and using the mouse and keyboard.

## Read the original

[How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) by Addy Osmani covers more: two more kinds of tests for developers, how the team lets its reviewer and checklists learn from past bugs, and the gate that can block unchecked code.

---

*Unofficial summary, not affiliated with Anthropic. Back to [all articles](../README.md).*
