# Adding an article

Every article follows the same shape: **one summary file, one visual page, one README row, one entry in `docs/articles.json`.**

## 1. Check it belongs here

- It's written by Anthropic's Claude Code team (for example on [claude.dev/blog](https://claude.dev/blog/)).
- Its URL isn't already in [`docs/articles.json`](docs/articles.json).

## 2. Pick a slug

Use the end of the article's URL, lower case with hyphens. For `https://claude.dev/blog/rethinking-claude-code-best-practices/` the slug is `rethinking-claude-code-best-practices`.

## 3. Write the summary

Copy [`templates/summary.md`](templates/summary.md) to `articles/<slug>.md` and fill in every `{{...}}`.

- Read the whole original first.
- **Our own words only.** No copied paragraphs, no long quotes. Short names of commands, settings and features are fine.
- Write for a regular person: explain any term a non-developer wouldn't know.
- Action items are exact: the command to type or the click to make. Leave out anything the setup prompt already does.
- Check every number, command and date against the original.

## 4. Make the visual page

Copy [`templates/page.html`](templates/page.html) to `docs/articles/<slug>/index.html` and fill in every `{{...}}`. Use [the first article's page](docs/articles/rethinking-claude-code-best-practices/index.html) as the finished example. The setup prompt and action items must match the summary file word for word.

## 5. Add it to the list

In `docs/articles.json`, add an entry at the **top** of `articles`:

```json
{
  "slug": "<slug>",
  "title": "<title as written>",
  "author": "<author>",
  "published": "YYYY-MM-DD",
  "added": "YYYY-MM-DD",
  "url": "<original URL>",
  "one_line": "<the point in one sentence>",
  "summary_file": "articles/<slug>.md",
  "page": "https://alqasim91.github.io/claude-best-practices/articles/<slug>/",
  "status": "published"
}
```

The visual home page reads this file, so the article shows up there on its own once it's `published`.

## 6. Add the README row

Add a row at the top of the table in [README.md](README.md), in the same format as the others, and raise the `articles-N` badge by one.

## 7. Check before you merge

- Every `{{` is gone: `grep -rn '{{' articles docs` prints nothing.
- `docs/articles.json` is valid: `python3 -m json.tool docs/articles.json`.
- The page opens, the Copy button works, and the links go to the original.

## Drafts

A new entry starts as a draft on its own branch, `draft/<slug>`, never on `main`. Its `articles.json` entry has `"status": "draft"` until it's approved. GitHub Pages only builds `main`, so nothing is public until the branch is merged and the status is changed to `published`.
