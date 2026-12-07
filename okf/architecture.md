---
type: Architecture
description: Structure and runtime flow of the reddit-force-old userscript.
tags: [userscript, reddit, redirect]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

The repo is one file: `reddit-force-old.user.js`, version 0.1.0.

- Metadata block matches `https://www.reddit.com/*`, `https://sh.reddit.com/*` and `https://reddit.com/*`.
- It runs at `document-start`.
- Grants: `GM_registerMenuCommand`, `GM_setValue`, `GM_getValue`.

## Flow

1. Read the `enabled` value with `GM_getValue('enabled', true)`. Default is on.
2. If enabled and `location.hostname` is in the host set, call `location.replace` with `https://old.reddit.com` plus path, query and hash. Then return.
3. Otherwise register a menu command `Toggle force-old (currently: ON|OFF)`. It flips `enabled` and reloads the page.

Note: when enabled on a matched host the script returns before registering the menu, so the toggle is visible only when the redirect did not fire (for example while disabled). [GUESS] On old.reddit.com the script does not run at all, since that host is not matched, so the menu is not there either.

Update URLs point to `chirag127/reddit-force-old-userscript` on GitHub.
