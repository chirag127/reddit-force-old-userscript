> Maintained in [chirag127/reddit-force-old-userscript](https://github.com/chirag127/reddit-force-old-userscript). [Install](https://raw.githubusercontent.com/chirag127/reddit-force-old-userscript/main/reddit-force-old.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# reddit-force-old

Userscript that redirects new Reddit (`www.reddit.com`, `sh.reddit.com`, bare `reddit.com`) to `old.reddit.com`. Old UI is faster, no infinite scroll, comment threading is saner.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) (or Violentmonkey / ScriptCat).
2. Click → **[install](https://raw.githubusercontent.com/chirag127/reddit-force-old-userscript/main/reddit-force-old.user.js)**

## How it works

Runs at `document-start`. If the current hostname is one of the three new-Reddit hosts, calls `location.replace()` to the `old.reddit.com` equivalent, preserving path, query, and hash. No DOM parsing, no wait for load — the switch happens before any new-Reddit JS runs.

## Config

Menu command via Tampermonkey icon: **Toggle force-old**. Flips a `GM_setValue` flag and reloads. Use it when you need to visit new Reddit temporarily (e.g. a feature old Reddit doesn't render — chat, some polls).

State persists per-browser via `GM_setValue`.

## Known limitations

- **`old.reddit.com` is Reddit-hosted** and can be sunsetted at any time. This script is a workaround, not a permanent fix.
- **Some subreddits** force the new redesign for logged-in users regardless of `old.` host. Those still redirect back — no client-side workaround.
- **`np.reddit.com`, `i.reddit.com`, `amp.reddit.com`** are not matched. Add manually to `@match` if wanted.

## Run and test

There is no build step and no package manifest. The userscript manager runs the file directly.

Syntax check (offline):

```sh
node --check reddit-force-old.user.js
```

No output and exit code 0 means the file parses. There are no automated tests. Test by hand: open `https://www.reddit.com/r/all` with the script enabled and confirm you land on `old.reddit.com/r/all`.

## Project layout

- `reddit-force-old.user.js` - the whole script (metadata block plus one IIFE).
- `okf/` - durable knowledge notes (architecture, commands, decisions).
- `LICENSE` - MIT license text.

## License

MIT.

[![Install](https://img.shields.io/badge/install-userscript-blue)](https://raw.githubusercontent.com/chirag127/reddit-force-old-userscript/main/reddit-force-old.user.js)
