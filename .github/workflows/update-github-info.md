---
name: update-github-info
description: Refresh the GitHub information page from the official GitHub Blog and Changelog.
intent: Keep site/content/github-info.md accurate and useful, proposing one reviewed pull request for Mona.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
model: claude-haiku-4.5
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    if-no-changes: "warn"
    allowed-files:
      - "site/content/github-info.md"
  noop:
---

# Update GitHub Info

Refresh the GitHub information page with a concise, practical summary of recent official GitHub news.

## Required inputs

1. Read `notes/mona-notes.md` and follow Mona's editorial guidance.
2. Fetch `https://github.blog/latest/` with the web-fetch tool.
3. Fetch `https://github.blog/changelog/` with the web-fetch tool.
4. Fetch `https://awesome-copilot.github.com/workflows/` with the web-fetch tool.
5. Read `site/content/github-info.md` before editing it.

## Update rules

- Keep summaries short and practical.
- Prefer updates that help developers learn GitHub faster.
- Mention the GitHub Blog or GitHub Changelog whenever a change comes from those sources.
- Preserve Mona's editorial angle and useful existing themes.
- Add only well-supported updates from the fetched pages.
- Change only `site/content/github-info.md`.
- Do not write directly to `main` or push commits outside the configured pull-request safe output.

## Required outcome

- If there is a meaningful, accurate update, create one pull request using `create-pull-request`.
- The pull request title and body must describe the new GitHub information and request Mona's review.
- If no meaningful update is supported by the fetched sources, call `noop` with a brief reason.
