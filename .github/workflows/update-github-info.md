---
name: update-github-info
description: Refresh the GitHub Info page with practical, sourced updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page concise, practical, and grounded in current official GitHub sources.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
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
    base-branch: main
    draft: false
    reviewers:
      - mona
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use the
web-fetch tool to read both https://github.blog/latest/ and
https://github.blog/changelog/, plus https://awesome-copilot.github.com/workflows/.

Select only recent, useful updates that help developers learn GitHub faster.
Keep the page short and practical, preserve its existing editorial direction,
Use the GitHub Blog, GitHub Changelog, and Awesome Copilot workflows as sources,
and cite each new fact with a direct link to its source.
Do not add unsupported claims, speculative items, or unrelated content. Edit
only `site/content/github-info.md`.

If the page needs a meaningful update, propose the change with one pull request
targeting `main` and request Mona's review. Do not write directly to `main`,
merge the pull request, or make any other repository changes. If there is no
useful update or the page would remain unchanged, use `noop` with a brief
reason. If either required source cannot be accessed or there is not enough
evidence to make a reliable update, report the work as incomplete and do not
open a pull request.
