# Self-Hosting Your Own Git Site

The full playbook for running your own git site instead of renting space on someone else's platform. Written from the Dec 8, 2026 comparison of every real self-hosted option, by 10 research workers, for Git-FED's Muse AI projects.

## 1. Why self-host

GitHub flagged the account as spammy. GitLab is a fallback, not a home. Codeberg bans mostly AI-generated projects. A self-hosted forge answers to nobody: no takedowns, no flags, no rule changes, no repo caps. Your code, your server, your rules.

## 2. The options, ranked

| Rank | Forge | Verdict |
|---|---|---|
| 1 | Forgejo | Pick. v17.0.2 stable, LTS v15.0.12 to July 15, 2027. GPL. 256 MB min, 512 MB to 1 GB solo, ~100-150 MB idle. Single Go binary. Actions + one-click migration. No AI ban on your own instance. No repo cap. |
| 2 | Gitea | Near tie. Same roots, same lightness. Forgejo wins on governance and momentum. |
| 3 | OneDev | 2 GB min. Built-in CI + code search. No Pages found. |
| 4 | Gogs | Lightest real forge, 39 MB idle. No CI. |
| 5 | GitLab CE | Most complete, but 8 vCPU / 16 GB baseline, 8 GB floor. Does not fit free hosting. |
| — | GitBucket | Usable but dated, no CI. |
| — | Kallithea, Pagure, SourceHut | Hard to self-host. |
| — | Radicle | Private unsafe in 1.10.3, cleartext. |
| — | Soft Serve | Archived. |

## 3. The free stack — $0 a month

- **Oracle Always Free**: 2 OCPU, 12 GB RAM, 200 GB disk, 10 TB outbound. Note: after the June 2026 cut this is down from 4 OCPU / 24 GB. Idle risk: under 20% use for 7 days can trigger reclaim, so keep something running.
- **Forgejo 15 LTS in Docker + SQLite.** Solo use needs no separate database.
- **Cloudflare Tunnel, free.** Your server reaches out to Cloudflare, no ports open to the internet.
- **Domain**: subdomain of a domain you own is $0. A new .com is about $11.17 a year.

Do not use Google e2-micro (1 GB RAM) as the primary. It is too small.

## 4. Install

1. Create the Oracle Always Free instance (Ubuntu 22.04 or 24.04, 2 OCPU, 12 GB RAM).
2. Install Docker.
3. Run Forgejo 15 LTS from the official Docker image with a SQLite volume.
4. Set the `SECRET_KEY` and save `app.ini` somewhere safe before you do anything else.
5. Put Cloudflare Tunnel in front of it and point your subdomain at the tunnel.
6. Create your admin account, turn off open registration.

## 5. Moving repos over

Forgejo migrates from GitHub, GitLab, Gitea, and any plain git URL, one click per repo or bulk via `POST /api/v1/repos/migrate`.

What comes over: code, branches, tags, issues, pull requests, labels, milestones, releases, wiki, LFS.

What does NOT come over: stars, watchers, fork network, branch protection, webhooks, secrets, Actions secrets, Discussions, Projects.

CI must be rewritten. GitLab CI files do not run on Forgejo Actions. Test one small repo first: a failed migration retry starts over, it does not resume.

## 6. Backup

- Stop Forgejo before backing up.
- Back up the data directory and the database at the same moment.
- Guard `app.ini` and `SECRET_KEY` like passwords. Lose them and the install cannot be restored as itself.
- Test a restore on a throwaway instance at least once.

## 7. What this does not cover yet

- Pages-style static hosting per repo (Forgejo has no built-in Pages; serve static sites from Cloudflare Pages or the tunnel).
- The Forgejo instance itself is not built yet. This repo is the plan. The install is the next step, on Git-FED's go.

## 8. Sources

Dec 8, 2026 self-hosted git research, 10 workers, full results in the project notes. Forgejo docs: https://forgejo.org/docs/latest/ — Gitea docs: https://docs.gitea.com — Oracle free tier: https://www.oracle.com/cloud/free/

Check out Muse, your personal AI agent. Code: 5F2V31 — https://muse.ai/join
