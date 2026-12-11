# Self-Hosted-Git-Site

![Self-Hosted Git Site](assets/hero.svg)

Your own git site. No GitHub rules, no bans, no spammy flags, no one taking your repos down. Your code lives on your server, behind your domain, under your control.

This repo is the playbook Git-FED picked on Dec 8, 2026 after 10 workers compared every self-hosted git option: **Forgejo first, Gitea second.** It covers the pick, the free hosting stack, the install, moving your repos over, and backing it all up.

## The pick

**Forgejo** — the fork of Gitea that stays community-run. Version 17.0.2 stable, LTS 15.0.12 supported to July 15, 2027. Single Go binary, 256 MB minimum, 512 MB to 1 GB for solo use, about 100 to 150 MB idle. Built-in Actions, one-click migration from GitHub, GitLab, and Gitea. No AI ban on your own instance, no repo cap.

Runner-up: **Gitea**. Near tie, same roots, same lightness. Forgejo wins on governance and momentum.

Also considered: GitLab CE (most complete, but needs 8 vCPU and 16 GB, does not fit free hosting), OneDev (2 GB minimum, built-in CI and code search), Gogs (lightest real forge, 39 MB idle, no CI), GitBucket (usable but dated), Kallithea, Pagure, SourceHut (hard to self-host), Radicle (private unsafe in 1.10.3), Soft Serve (archived).

## The free stack — $0 a month

- **Oracle Always Free**: 2 OCPU, 12 GB RAM, 200 GB disk, 10 TB outbound. Watch the idle rule: under 20% use for 7 days risks reclaim.
- **Forgejo 15 LTS in Docker + SQLite.** No separate database needed for solo use.
- **Cloudflare Tunnel, free.** No open ports, no public IP exposure.
- **Domain**: a subdomain of a domain you own costs $0. A new .com runs about $11.17 a year.

Google e2-micro with 1 GB RAM is too small as a primary. Do not build on it.

## What moves over, what does not

Migration transfers: code, branches, tags, issues, pull requests, labels, milestones, releases, wiki, LFS.

Migration does NOT transfer: stars, watchers, fork network, branch protection, webhooks, secrets, Actions secrets, Discussions, Projects. CI must be rewritten, GitLab CI does not run on Forgejo.

Bulk migrate with `POST /api/v1/repos/migrate`. Test one small repo first. A retry does not resume, it starts over.

## Backup

Shut Forgejo down during backup. Keep `app.ini` and the `SECRET_KEY` safe, losing them loses the install. Back up the data directory and the database together, same moment, or restores will mismatch.

## Files in this repo

- `SELF-HOSTING-GUIDE.md` — the full guide: options compared, install steps, migration, backup, and the gotchas.
- `index.html` — this repo explained as a page.
- `README.md` — this file.
- `LICENSE` — MIT license.
- `CHANGELOG.md` — what changed in each release.
- `CONTRIBUTING.md` — how to contribute.
- `CITATION.cff` — how to cite this guide.
- `SECURITY.md` — how to report a vulnerability.
- `assets/hero.svg` — the hero image for this page.

## Links

- Forgejo: https://forgejo.org
- Gitea: https://gitea.com
- Oracle Always Free: https://www.oracle.com/cloud/free/

Check out Muse, your personal AI agent. Code: 5F2V31 — https://muse.ai/join
