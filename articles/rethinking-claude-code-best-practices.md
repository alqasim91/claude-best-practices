# Rethinking Claude Code best practices

| | |
|---|---|
| **Original** | [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) |
| **Author** | Lydia Hallie |
| **Published** | December 16, 2026 |
| **Visual page** | [Open the one-page version](https://alqasim91.github.io/claude-best-practices/articles/rethinking-claude-code-best-practices/) |

This is a plain-English summary in our own words. The original is long and detailed; read it for the full settings and examples.

## In one minute

Claude Code used to need you watching: you nudged it to keep going, approved each command, and wrote your rules in capital letters so it would listen. Newer models can work alone for hours, often several at once and in the cloud, so you're no longer there for each step.

The article's point is that the job you used to do by hand now belongs to your **setup**. Safety checks decide which commands are fine, block rules stop what can't be undone, tests decide when the work is finished, and a fresh Claude session reviews the result. How you word a prompt matters much less than it did.

## What changed

| Before | Now |
|---|---|
| Long instruction files full of IMPORTANT and NEVER | Short files that keep only what Claude can't see in the code, with a reason for each rule. Loud rules can now backfire, because Claude applies them in places you didn't mean. |
| You approve every command | **Auto mode**: a separate AI model checks risky commands. In the article's test it caught 89% of planted dangerous commands, while only 14% of people approving by hand caught one. It lowers risk; it doesn't remove it. |
| Asking nicely not to break things | **Deny rules** for anything you can't take back, like erasing uncommitted work or reading a password file. They're checked before anything else. |
| Trusting Claude when it says it's done | **Tests written first**, checked automatically before Claude can stop, and again on every pull request. |
| Reviewing your own work in the same chat | A **fresh session** reviews the change, the original one fixes what it finds, and branch rules decide what gets merged. |
| Opening many sessions yourself | One **coordinator** session splits the work and hands parts to cloud threads (Claude Code Projects, in beta). |

The question the article keeps coming back to: *if Claude gets this wrong once, can you undo it?* If yes, let the model handle it. If no, put a hard rule in place.

## Do this

### 1. Run the setup prompt once

Open Claude Code in any folder and paste this. It sets up your global config in `~/.claude`, which every local project reads.

```text
Set up my global Claude Code config in ~/.claude, based on this article: https://claude.dev/blog/rethinking-claude-code-best-practices/
1. In ~/.claude/settings.json: make auto mode my default, add deny rules for .env files, SSH keys and git commands that erase work, and turn on the sandbox. Use patterns that work from a global settings file, and keep "$defaults" in any auto mode lists.
2. Ask me where my projects live, read the CLAUDE.md in each project, move lines that all of them share into ~/.claude/CLAUDE.md, and show me the changes before you save anything.
```

The sandbox works on Mac and on Linux or WSL2 (which need `bubblewrap` and `socat`). Native Windows has no sandbox.

### 2. Then work through these

1. **Trim your CLAUDE.md files.** Type `/doctor prompt-audit` in Claude Code and remove what it flags. It changes nothing until you approve. Run it again when you switch models.
2. **Clear old approvals.** Type `/permissions` and delete old "don't ask again" rules. Specific ones, like allowing every `git push`, skip auto mode's check completely.
3. **Define done first.** For each feature, ask Claude to write the tests before it builds anything, and read those tests yourself.
4. **Get a second opinion.** Run `/code-review` in a fresh session before you accept a big change.
5. **Run long jobs in the cloud.** A cloud session (`claude --cloud "your task"`) runs on its own machine, keeps going when your laptop is closed, and never sees your passwords, keys or `.env` files. It needs a Pro plan or higher.

## Words you'll see

- **CLAUDE.md**: a file of standing instructions Claude Code reads at the start of every session.
- **Auto mode**: Claude Code's default since August. A second model judges each risky command so you don't approve them one by one.
- **Deny rule**: a setting that blocks a command or file outright, before any AI judgment.
- **Sandbox**: limits, enforced by your operating system, on which files and websites a command can reach.
- **Hook**: a small script Claude Code runs at set moments, for example checking the tests before Claude may say it's finished.
- **CI**: checks that run automatically on every pull request.

## Read the original

[Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) by Lydia Hallie covers far more: example settings, a complete stop-hook script, branch protection, a review guide file and a full setup prompt for a team repository.

---

*Unofficial summary, not affiliated with Anthropic. Back to [all articles](../README.md).*
