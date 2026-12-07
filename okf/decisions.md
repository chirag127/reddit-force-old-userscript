---
type: Reference
description: Design decisions evident in the reddit-force-old code.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Run at document-start.** Redirect before new Reddit JS loads; no DOM work.
- **Use location.replace.** The new-Reddit URL is not kept in history, so Back does not bounce.
- **Enabled by default, stored with GM_setValue.** A menu toggle allows temporary visits to new Reddit. State is per browser.
- **Only three hosts.** `np.`, `i.` and `amp.reddit.com` are not matched (README known limitations).
- **No build, no dependencies.** A single plain JS file, served from raw GitHub for updates.
