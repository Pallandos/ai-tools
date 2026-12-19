---
name: project-docs
description: "Write or review project-level documentation in docs/. Review reads the code, then checks every doc in docs/ for completeness, clarity, concision and markdown form; write drafts an outline, then writes or updates the docs. Use when the user asks to review, audit or write project docs, or invokes 'doc review' / 'doc write'."
---

# Project Docs

Two modes, picked from the user's request:

- **doc review**: audit `docs/` against the code and report findings. Change nothing.
- **doc write**: outline first, then write or update `docs/`.

If the mode is unclear, ask.

## Read the project first (both modes)

1. Map the code: top-level tree, entry points, public API, config, tests.
2. Read `README.md` and every file in `docs/` (its index first).
3. Note the docs layout already in use.

The code is the source of truth: a doc claim is true only if the code shows it.

## doc review

If `docs/` doesn't exist, say so, list what this project should document, and offer doc write. Otherwise check each markdown file on five axes:

- **Complete**: its subject fully covered, no missing sections, no major module left undocumented.
- **Clear**: sensible heading structure, unambiguous wording, examples where the reader needs them.
- **Concise**: no filler, no duplicated content, no stale text left behind.
- **Markdown**: valid heading hierarchy, language-tagged code fences, working relative links.
- **Accurate**: every path, symbol, flag and command matches the code.

Then look at the project level: is there an architecture, setup or API page at all? Is anything documented that no longer exists?

Report only, never edit in this mode:

1. One-line summary of the docs' health.
2. Per file, a findings table: severity (high/medium/low), line, issue, suggested fix.
3. Missing docs worth writing.

## doc write

1. Read the code and inventory `docs/` as above.
2. Propose an outline: which files, which sections, new or updated. Wait for the user to confirm or adjust.
3. Write concise markdown into `docs/`, one page per topic, following the existing structure and tone. Keep `docs/README.md` as the index and link every page from it.
4. Re-read what you wrote against the code before finishing.

## Guardrails

- Never invent APIs, flags or paths: verify every one against the code.
- Markdown only. Prefer plain text over tables or diagrams that say less.
- If docs and code disagree, fix the doc or flag the code. Don't paper over it.
