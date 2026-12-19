# manavjoshi.com — how to work in this repo

This repo is **manavjoshi.com**: Manav's host/anchor site plus many small Chemistry Labs
and side-project pages. Plain HTML/CSS/JS, no framework, no build step for most pages.

## Going live
- GitHub Pages serves the `master` branch at manavjoshi.com (see `CNAME`). A push or merge
  into `master` is live in about a minute.
- Work on a branch. When a change is ready, push it and ask: **"Shall I merge it into master?"**
  Don't merge until Manav says yes.

## This repo is public: every file is a web page
- Anything committed outside a dot-folder can be opened at manavjoshi.com/<path>.
- Never commit notes, drafts, briefs, backups, keys, Apps Script sources or setup docs with
  endpoints. `.gitignore` already blocks the known ones; keep it that way.
- Notes for Claude go in `.claude/` (not published), like this file.

## Map
| Path | What it is |
|---|---|
| `index.html`, `host.html`, `host/` | The host/anchor site: home, categories, city landing pages |
| `content/` | Text for the host pages (one JS file per category) |
| `assets/`, `Galllery/`, `images/` | Photos, videos, logos, fonts (large files: compress before adding) |
| `_seo/` | `node _seo/build.js` rebuilds `host/<city>/` pages and `sitemap.xml` from `_seo/cities.json` |
| `tools/gen_host_pages.py` | Regenerates the five host category pages; edit `PAGES` in it, then run it |
| `tools/process_videos.py` | Compresses videos from Manav's Mac (`~/Downloads/...`); needs his computer |
| `llms.txt`, `robots.txt`, `sitemap.xml` | Facts and indexing for search engines and AI |
| `smbc/`, `gamenight/`, `mafia/`, `supper/`, `roast/`, `seat/`, `reactions/` | Chemistry Labs event pages and forms |
| `buildandbreak/`, `buildhouse/`, `catalyst/`, `contentlab/`, `chemistrylab/` | Older Chemistry Labs pages |
| `content-machine/`, `creative-studio/`, `backstage/`, `DOC/` | Tools and apps (Content Machine, Creative Studio, Deck of Chemistry) |
| `kaka/` | Landing page only. The Kaka app itself is the `manavjoshii/kaka` repo |
| `*-SETUP.md`, `VIDEOS.md` | How-tos for forms and videos (published, so keep them free of secrets) |

## Related repos
- `manavjoshii/chemistrylabs.in`: the Chemistry Labs site. Its source is on Manav's Mac
  (`~/chemistry-labs-site`), not on GitHub. The SMBC/practicals date tables live there since
  15 Dec 2026, and `js/smbc-cities.js` here only forwards to them. Don't edit date tables here.
- `manavjoshii/kaka`: the Kaka app.
- `aryajoshi001/mummy-automobiles`: the garage app (separate; Arya owns it).

## Preview
`node serve.js`, then open http://localhost:4322.

## How to talk to Manav
- Plain language, short answers, lists or tables over paragraphs.
- Say what changed on the site, not how the code works.
- Do anything that needs a terminal command yourself; never ask Manav to run one.
