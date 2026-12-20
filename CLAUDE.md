# downsmullen.com — Claude instructions

Tim's public consulting site. Static HTML/CSS, no framework, no build step. Repo: downsmullen/downsmullen.github.io.

## Three rules to know first

- **Pushing to `main` puts the change on the live site** (GitHub Pages, custom domain via CNAME). Merging to `main` is publishing.
- **Copy, content and visual changes are Tim's call.** Get his approval before merging them. Changes to docs only or internal files (CLAUDE.md, README, .gitignore) may be merged without asking; say so when you do.
- **Anything judged by ear goes to a hearing tester, not to Tim.** He can't make that call, so don't route it back to him; ask who to send it to. Audio output needs a design that works by sight first.

Never put secrets in any file; this is a static public repo.

## How work runs here

- Session state lives in the TDM vault, not in this repo. The portfolio card `/Users/tim/TDM_Vault/portfolio/downsmullen-site.md` and the vault memory are the durable trail, and the vault's handoff and pickup skills read and write them.
- Work on a branch (`pub/<topic>` for site content, `chore/<topic>` for internal changes), then merge to `main`.
- To preview, run `open index.html` or `python3 -m http.server 8000`. There is no automated check, so look at the page before merging.
