---
name: update-github-info
description: Propose concise, source-backed updates to GitHub Info for Mona's review.
intent: Help developers learn GitHub faster through accurate, practical, current information.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    draft: true
    fallback-as-issue: false
    base-branch: main
    branch-prefix: "update-github-info/"
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch
all three sources:

- `https://github.blog/latest/`
- `https://github.blog/changelog/`
- `https://awesome-copilot.github.com/workflows/`

Evaluate all three sources and identify only recent, relevant information that
helps developers learn GitHub faster. Verify each proposed detail against its
source, link to the specific article, changelog entry, or Awesome Copilot
workflow, and avoid duplicating or replacing existing content without a clear
reason. Keep the update short and practical, consistent with Mona's notes and
the existing page.

If any source cannot be fetched or its relevant details cannot be verified,
do not make a speculative change; call `report_incomplete` with a brief reason.
If there is no useful new information, make no changes and call `noop` with a
brief reason. Otherwise, edit only `site/content/github-info.md`.
Open a draft pull request for Mona to review using the configured
`create-pull-request` safe output.

Never write directly to `main`. Do not push or create a pull request through
Git, shell commands, APIs, or other tools; use only the configured safe output.
