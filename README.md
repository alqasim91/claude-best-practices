<p align="center"><img src="docs/assets/banner.svg" alt="Claude Best Practices: Claude Code team articles, in plain English" width="100%"></p>

<p align="center">
  <a href="https://alqasim91.github.io/claude-best-practices/"><img src="https://img.shields.io/badge/Open%20the%20visual%20pages-0f0d0a?style=for-the-badge" alt="Open the visual pages"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/articles-4-0f0d0a" alt="4 articles">
  <img src="https://img.shields.io/badge/source-Claude%20Code%20team-d9b56f" alt="Source: Claude Code team">
  <img src="https://img.shields.io/badge/license-CC%20BY%204.0-58a08c" alt="License CC BY 4.0">
  <img src="https://img.shields.io/badge/status-unofficial-8c78c8" alt="Unofficial">
</p>

# Claude Best Practices

Articles written by Anthropic's Claude Code team, summed up in plain English for regular people, not only developers.

Every article gets three things:

1. **A link to the original**, always. The original is the source of truth.
2. **A plain-English summary** in our own words, with the exact action items to take.
3. **Its own visual page**: one screen with what changed, a setup prompt you can copy, and a checklist you can tick.

**Best way in:** the [visual pages](https://alqasim91.github.io/claude-best-practices/).

> **Unofficial.** This is an independent, community project. It is not made, endorsed or reviewed by Anthropic, and it is not affiliated with Anthropic. Claude and Claude Code are names of Anthropic products. Summaries are in our own words and may simplify; always check the original article before you change your setup.

## The articles

Newest first.

| Article | In one line | Read |
|---|---|---|
| **[How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)**<br><sub>Addy Osmani · Nov 16, 2026</sub> | Tell the AI what to test before it builds, then ask for proof. Opens with Better Build, my tool that writes the checks into your build prompt. | [Summary](articles/how-the-claude-code-team-thinks-about-verification.md) · [Visual page](https://alqasim91.github.io/claude-best-practices/articles/how-the-claude-code-team-thinks-about-verification/) · [Original](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) |
| **[Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)**<br><sub>Addy Osmani · Dec 21, 2026</sub> | Hand Opus 5.6 bigger jobs with a way to check them, show it pictures, and say how much testing you want. | [Summary](articles/getting-the-most-out-of-opus-5-6.md) · [Visual page](https://alqasim91.github.io/claude-best-practices/articles/getting-the-most-out-of-opus-5-6/) · [Original](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) |
| **[Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/)**<br><sub>Addy Osmani · Nov 9, 2026</sub> | Start on Opus, move down to Sonnet or Haiku for scoped and high-volume jobs, up to Fable for the hardest. Includes my Sonnet-first setup with an Opus plan review. | [Summary](articles/which-claude-model-should-you-build-with.md) · [Visual page](https://alqasim91.github.io/claude-best-practices/articles/which-claude-model-should-you-build-with/) · [Original](https://claude.dev/blog/which-claude-model-should-you-build-with/) |
| **[Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)**<br><sub>Lydia Hallie · Dec 16, 2026</sub> | Good results now come from how you set up Claude Code, not from how you word your prompts. | [Summary](articles/rethinking-claude-code-best-practices.md) · [Visual page](https://alqasim91.github.io/claude-best-practices/articles/rethinking-claude-code-best-practices/) · [Original](https://claude.dev/blog/rethinking-claude-code-best-practices/) |

## How each summary is laid out

- **In one minute**: the idea, in two short paragraphs.
- **What changed**: before and after, in a small table.
- **Do this**: one setup prompt to paste into Claude Code, then a short numbered list of steps.
- **Words you'll see**: the few terms a non-developer might not know.

## Repository layout

```
articles/            one plain-English summary per article (Markdown)
docs/                the visual pages (GitHub Pages)
  index.html         the list of articles
  articles.json      machine-readable list of covered articles
  articles/<slug>/   one visual page per article
templates/           starting files for the next article
ADDING-AN-ARTICLE.md how to add the next one
```

## Spotted a mistake?

If a summary gets something wrong, or the original article has changed, please [open an issue](../../issues) or send a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Summaries, pages and text in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The original articles belong to their authors and are only linked here. The license does not cover Anthropic's names or trademarks.

Created by Alqasim Shabana.
