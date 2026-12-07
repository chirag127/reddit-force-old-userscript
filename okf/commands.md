---
type: Reference
description: Offline checks for the userscript and their healthy output.
tags: [commands, check]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

No package.json, build or test suite exists.

## Syntax check

```sh
node --check reddit-force-old.user.js
```

Healthy output: nothing printed, exit code 0. Verified 2026-12-07.

## Manual test

Install in Tampermonkey, open `https://www.reddit.com/`. Healthy result: the tab ends on `https://old.reddit.com/` with the same path, query and hash.
