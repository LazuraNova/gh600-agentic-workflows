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
both `https://github.blog/latest/` and `https://github.blog/changelog/`.

Identify only recent, relevant information that helps developers learn GitHub
faster. Verify each proposed detail against its source, link to the specific
GitHub Blog or Changelog item, and avoid duplicating or replacing existing
content without a clear reason. Keep the update short and practical, consistent
with Mona's notes and the existing page.

If either source cannot be fetched or its relevant details cannot be verified,
do not make a speculative change; call `report_incomplete` with a brief reason.
If there is no useful new information, make no changes and call `noop` with a
brief reason. Otherwise, edit only `site/content/github-info.md` and propose
that change with the configured `create-pull-request` safe output for Mona to
review as a draft pull request.

Never write directly to `main`. Do not push or create a pull request through
Git, shell commands, APIs, or other tools; use only the configured safe output.
