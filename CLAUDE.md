# CLAUDE.md

The home of Project Atlas, an open project that helps people plan and build
public-good projects together. It holds governance documents, templates and a
simple landing page. "Project Atlas" is a working name.

## Where to look

- `docs/ai-assistant-policy.md`: the rules for AI help. Read it first.
- `CHARTER.md` and `GOVERNANCE.md`: principles and decision making.
- `docs/proposal-lifecycle.md` and `docs/impact-scoring.md`: how ideas are
  judged.
- `website/index.html`: the landing page. The README calls the root `index.html`
  a copy, but the two files now differ.

## Checks

There is no test suite. CI runs markdownlint on every Markdown file and a link
check that only warns.

## Making a change

- Start the commit message with `docs`, `fix`, `chore` or `refactor`.
- In the pull request, give a summary, the files changed, any risks, and say
  that AI helped.

## Do not

- Merge without explicit human approval. Governance documents need a human
  review.
- Invent dates, budgets, scores or capabilities.
- Read secrets, tokens or `.env` files.
- Force-push, delete a branch or rewrite history unless a person asks for it in
  that task.
- Apply labels or write issue titles for people. You may suggest them.
