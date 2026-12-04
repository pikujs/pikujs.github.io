# TODOs

Working notes for pikujs.com and the repos the site points at. **Not published** —
unlinked from every page and disallowed in `robots.txt`. Nothing here belongs in a
case study; it's the maintenance list.

## Docs that describe a previous version of themselves

Kept off the site on purpose. They're accurate findings, they're just not
something a visitor should read.

- **`nixos-server-config/README.md`** still credits **Authelia** with providing
  centralized authentication. The tree says otherwise: there are Authentik
  skills (`authentik-blueprints`, `authentik-operations`), an Authentik secrets
  directory, and Authentik blueprints. Either update the README or delete the
  SSO paragraph.
- **`Algo-Trading/README.md`** describes a file structure that doesn't exist:
  `algos/`, `utils/`, `preprocessing.py`. The repo actually contains
  `DLPriceModel.py`, `indicators.py`, `gui_backtest.py`, `q-trader.py`,
  `charts.py`, `main.py`, `db/{aws_mysql,dbscrape,questdb_import,timscale_setup}.py`.
  The README was written before the project and never revisited.
- **`doom.d/README.md`** is still the default GitLab project template
  ("# doom.d · Getting started · To make it easy for you to get started…").
  Forty lines of GitLab boilerplate for a literate Emacs config.
- **`pikujs/dotemacs`** on GitHub is an empty repository — one commit, one
  54-byte README, no configuration. The real config is `pikujs/doom.d` on
  GitLab. Archive or delete the GitHub one; right now it's a public invitation
  to disbelieve the site.

## Site

- `img/resume.pdf` is the October 2019 student CV. Nothing links to it any
  more — `/resume/` replaced it. Delete the file.
- **Homelab deep dives** are a plain list on `work/homelab.html`, not links.
  One article each: reverse proxy and TLS · authentication · secrets · storage ·
  backups · monitoring · agents and skills. Then convert the list to links.
- **AI experiments page** — `audio-generation-workflows`,
  `text-embedding-routines`, `web-ai-crawler`, `3dlab`.
- **Agents and skills page** — how skills drive work across agents; the
  `dotagents` / `pi-dynatools` / `forager` tooling and the skills directory.
- **Patches index** — one entry per patched fork (`mcp-debugger`, `pi-web`,
  `pi-packages`, `pi-agent-dashboard`, `computer-use-linux`, `mem0`): why it was
  patched and how the fork is used.
- **Museit case study** — written (`work/museit.html`). Still needs: when/where
the founding conversation happened, a proposed launch date, what the AI layer
does concretely, and users / monthly cost / concurrency behaviour.
- **Film corner** — Masquerade (2017), Quantum Suicide (2018). Deliberately
  low-discoverability: an unlinked page, not a nav entry.

## Facts still missing

Find these in `grep -rn 'TODO(piku)' work/ resume/`.

| Page | Holes |
|---|---|
| `work/algo-trading.html` | return / capital / drawdown; how the engagement ended; whether ML beat the codified strategies; hindsight |
| `work/crop-disease-uav.html` | accuracy and dataset; hardware; real field or test plot; the publication citation |
| `work/telegram-acp-client.html` | what replaced it; the 2am failure mode; whether anyone else ran it |
| `work/herdr-agent-gateway.html` | relief or disappointment when the platform shipped it |
| `work/herimp-500map.html` | what the alternate EQ layout changes; sets worth pointing at |
| `work/emacs.html` | how long the tree has lived; what you'd tell a beginner; the one binding you'd refuse to give up |
| `work/homelab.html` | your own words for the requirements; what the agent-skill approach actually changed; the five machines' hardware |
| `work/museit.html` | the founding conversation; proposed launch date; what the AI layer does concretely; users, cost, concurrency |
| `resume/index.html` | what may be said publicly about the HSBC platform |
