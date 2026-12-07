---
name: update-github-info
description: Keep Mona's GitHub Info page current with practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info page useful and accurate for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
  copilot-requests: write
strict: true
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    max: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`.
Use `web_fetch` to read both https://github.blog/latest/ and
https://github.blog/changelog/. Find recent, verifiable updates that are useful
to developers and fit the site's existing editorial focus. Keep summaries short
and practical, cite the GitHub Blog or Changelog source for each update, and
avoid duplicating existing content or adding unsupported claims.

Edit only `site/content/github-info.md`. If the content needs a meaningful
update, use the `create-pull-request` safe output to open one pull request for
Mona to review. Include a concise explanation and the source links in the pull
request description. Never write directly to `main`. If there is no relevant,
verifiable update or no change is needed, use `noop` with a brief reason.
