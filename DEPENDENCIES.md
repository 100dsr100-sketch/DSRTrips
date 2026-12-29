# DSR Trips - everything it needs
Written on 29-12-2026, from the source code and this PC; not tried on another PC. DSR Packager shows this list and checks it on this PC.
Needed is one of: Needed, Optional, Made by the app, Private. A path without a drive starts in the app's own folder.

## To run it on another PC

| What | Where | Needed | What it is for, and how to get it |
|---|---|---|---|
| Its files | `index.html` | Needed | To run it from its folder, copy all of it. Some browsers block parts of a page opened as a file; then use the address or a small web server. |
| The app | `https://dsr-trips.pages.dev` | Needed | This folder only holds the pages that send old links there. See DSR Trips Site. |

## What it keeps on the PC: settings, sign-ins, private things

| What | Where | Needed | What it is for, and how to get it |
|---|---|---|---|
| Cloudflare sign-in | - | Private | Only for putting it online. Kept by wrangler in the Windows user's profile; on a new PC: `npx wrangler login`. |

## Online services

| What | Where | Needed | What it is for, and how to get it |
|---|---|---|---|
| None | - |  | No internet service was found in its source; the page itself comes from its address. |

## To build it

| What | Where | Needed | What it is for, and how to get it |
|---|---|---|---|
| Nothing to compile | - |  | Plain HTML, CSS and JavaScript. |
| Put it online | - | Needed | Cloudflare Pages, project dsr-trips: `npx wrangler pages deploy <folder> --project-name dsr-trips --branch main`. Send a clean copy of the folder (git archive), without `.git` and private files. |
| Node.js | - | Needed | For `npx wrangler`. Free, from nodejs.org. |
| Source on GitHub | `https://github.com/100dsr100-sketch/DSRTrips` | Needed | Private: needs the user's own GitHub sign-in. |

<!-- Below this line DSR Packager writes. Changes made here by hand are lost. -->

## Its own source files

- `index.html`
