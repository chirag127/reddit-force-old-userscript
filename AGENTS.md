# reddit-force-old

A userscript that sends new Reddit (`www.reddit.com`, `sh.reddit.com`, bare `reddit.com`)
to `old.reddit.com`. It keeps the path, query and hash.

This repo is a child of the userscripts collection (`chirag127/userscripts`). It is
registered there as the submodule `scripts/reddit-force-old`.

## Layout

- `reddit-force-old.user.js` - the whole script: a metadata block plus one IIFE.
- `okf/` - durable knowledge notes. Start at `okf/index.md`.
- `README.md` - install steps, config and known limits.
- `LICENSE` - MIT.

## Commands

There is no build step, no package manifest, no CI and no automated test suite.
The userscript manager runs the file directly.

Syntax check (offline):

```sh
node --check reddit-force-old.user.js
```

Healthy output: nothing printed, exit code 0.

Manual test: install the script in Tampermonkey, Violentmonkey or ScriptCat. Open
`https://www.reddit.com/r/all`. Healthy result: the tab ends on
`https://old.reddit.com/r/all`.

## Constraints

- Keep it one plain JavaScript file with no dependencies and no build.
- Keep `@run-at document-start` and `location.replace`, so the redirect fires before
  new Reddit loads and Back does not bounce.
- The only UI is the userscript manager menu command (Toggle force-old). Do not add
  on-page buttons or panels.
- Bump `@version` for every behavior change. `@updateURL` and `@downloadURL` point at
  raw GitHub on `main`, so a push to `main` is a release.
- Commit and push here first. Then update the gitlink in the parent collection repo.
- Public repo: never commit secrets, personal paths or work details.

## Knowledge

Read `okf/index.md` for architecture, commands and decisions.
