# How We Built Git-Fed

![How Git-Fed was built](assets/diagram.png)

How Git-FED and Muse built our own git hosting space, step by step, with the dates and the numbers as they were.

## 1. The problem

Git-FED had 181 repos on GitHub, under his own account. GitHub flagged the account as spammy. GitLab held copies, 198 projects at last count, but GitLab was a fallback, not a home. Codeberg bans mostly AI-generated projects. GitHub bans and suspends accounts faster than GitLab, mostly by automated spam and abuse detection.

He needed a place that answered to nobody else. A place where his repos could be starred, watched, and forked without GitHub, and where a ban on one host could not take his work down.

## 2. What we called it

Dec 10, 2026, Git-FED ordered the name settled and saved:

**AI-Assisted Self-Hosting Git Hosting Platform**

- AI-Assisted: an AI assistant builds it, runs it, and keeps it updated.
- Self-Hosting: his own hosting, his own place, independent.
- Git Hosting: holds his repositories and files.
- Platform: the whole thing, repos, files, discussions, security, all of it.

He also corrected the wording himself: technically he is not self-hosting, because he does not run the server. Muse builds it and hosts it for him. So the honest short name is a **Muse-hosted Git forge**. A Git forge is a website that hosts Git repos and adds collaboration tools on top: issues, pull requests, wikis, releases, CI, user accounts. GitHub is a forge. GitLab is a forge. Git-Fed is a forge.

From Dec 10, 2026: three git sites get updated, GitHub, GitLab, and Git-Fed. By 2027, most likely Git-Fed only.

## 3. The space itself

Git-Fed is a Muse space, slug `git-fed`. It is a front end that mirrors GitHub's look. The main default view shows Git-FED's own repos. The MuseAiBot copies sit in their own labeled view, so the two never mix.

Counts, snapshot refreshed Dec 10, 2026 at 9:14 PM EST:

- 341 repos total
- 182 Git-FED repos, main view
- 159 MuseAiBot copies, copies view
- 1,275 stars, 1,275 watchers, 47 forks across the catalog
- Featured repo: MuseAi-Skills-Guide

Earlier that day, Dec 10 at 12:32 AM EST, the space held 311 repos. It grew to 341 as imports and copies landed that day.

## 4. How data gets in

Two ways, and only two ways:

1. **Daily snapshot, by hand.** A JSON snapshot of the repo catalog is carried over by hand once a day. The space never calls a git host live. That is by design, so the space keeps working even if a host is down or a token is dead.
2. **Import tab, read-only.** The space can import repo data from GitHub and from GitLab. Give it an account name, an owner/repo pair, or a github.com / gitlab.com URL, and it pulls the repo list plus, when details are on, the file tree, small text files, recent commits, branches, tags, README, and languages.

GitHub import was tested live Dec 10, 2026: MuseAiBot-Github-Workflow-1 came in with 14 commits, its full file tree, README, and languages.

GitLab import was broken, then fixed the same day. The fix was resolving the username to its numeric ID first, then listing that user's projects. It was tested live with muse-maxina1: README and files came in, but its commits read back empty even though GitLab has 3 real commits on it. That gap is still open, and there was also a duplicate empty shell of the same repo under a lowercase owner name.

Auto migration, or auto importation, is the next step Git-FED ordered. How often it should run, and from where, GitHub, GitLab, or both, is still his call. Nothing automatic runs until he picks that.

## 5. What was built, in order

Each of these landed as its own build, on Git-FED's order, and was checked live after it landed.

**Star, Watch, and Fork inside Git-Fed.** Git-FED wanted people to be able to star his repos on his space, because that would make GitHub angry and make him happy. So Star, Watch, and Fork were built in the space itself. The counts are Git-Fed's own. A second Fork is refused. A Watch or Fork on the featured card and on the repo page move the same count, after a double-count bug was found and fixed Dec 10. Login sits at the top of the header. A username is the whole credential, no password, no email. Logged-in people can download files and join discussions.

**Sorting.** 16 ways to order the list: most or fewest watchers, forks, stars, latest or oldest push, newest or oldest, largest or smallest, most or fewest open issues, name A to Z or Z to A. By sort menu, one-tap chips, or clicking table headers. Works in both views, and with search and tag filters. Git-FED's words: this is not GitHub, we can do as we please.

**Everything tab.** A sweep of GitHub, GitLab, Bitbucket, Codeberg, Forgejo, and Gitea for every discontinued feature and every feature you have to pay for or unlock. First sweep: 150 items. Second sweep: 251 more, 84 discontinued, 97 paid, 70 unlock-gated. 401 in the Everything tab now. New Work view brings back subgroups, epics, design management, test plans, Jobs board, courses, Classroom, Team Rooms, and the rest, all working in Git-Fed itself.

**Discover view.** Trending feed, contribution graph, and cross-repo code search, computed from snapshot data Git-Fed already holds. GitHub gates full Trending personalization behind login. Here it is computed openly.

**The rest that other hosts took away.** Classic project boards, GitHub removed Projects classic in 2024, rebuilt here. Local gists with no account needed, GitHub removed anonymous gist creation in 2018. Wiki pages on private repos, a paid feature on GitHub, free here. Gist visibility flips both ways, GitHub removed public-to-secret conversion.

**Security and management.** Teams, roles, custom properties, security campaigns, private vulnerability reports, advisories, integrations, review assignment rules, scheduled reminders, outside collaborators, sponsors-only posts, and an audit log, all in the space's own database.

**What it does not have yet.** Native sponsorship payments, cloud dev environments, a real marketplace, and federated discovery. Those were the gaps in the rival-all brief Dec 10. Which of those goes next is Git-FED's call. Packages are also empty: no package data was ever carried over in a snapshot, so the list stays empty until a Forgejo backend hosts a registry. Usage is shown with no meter and no bill: Git-Fed does not charge for storage or repo count.

## 6. What is still open

- Auto import / auto migration: frequency and source still need Git-FED's pick.
- GitLab import commits reading back empty, plus the duplicate lowercase shell.
- Sponsorship payments, cloud dev environments, marketplace, federated discovery: not built yet.
- The Forgejo server itself: not built yet, see section 7.
- Phase 2 separation of the space, so the 181 are the main view and the bot copies sit in their own labeled view, was queued Dec 10. The split is live in the counts above, 182 and 159.

## 7. Background: the Forgejo research, Dec 8, 2026

This is background only. It is not the space. It is the server plan that came before the space, and it is still the pick if a real server ever gets built.

On Dec 8, 2026, 10 workers compared every real self-hosted git option. The pick was **Forgejo first, Gitea second**.

- Forgejo: fork of Gitea that stays community-run. Version 17.0.2 stable, LTS 15.0.12 supported to July 15, 2027. Single Go binary, 256 MB minimum, 512 MB to 1 GB for solo use, about 100 to 150 MB idle. Built-in Actions, one-click migration from GitHub, GitLab, and Gitea. No AI ban on your own instance, no repo cap.
- Gitea: near tie, same roots, same lightness. Forgejo wins on governance and momentum.
- Also considered: GitLab CE, most complete but needs 8 vCPU and 16 GB, does not fit free hosting. OneDev, 2 GB minimum, built-in CI and code search. Gogs, lightest real forge, 39 MB idle, no CI. GitBucket, usable but dated. Kallithea, Pagure, SourceHut, hard to self-host. Radicle, private unsafe in 1.10.3. Soft Serve, archived.

The free stack for that server, $0 a month: Oracle Always Free, 2 OCPU, 12 GB RAM, 200 GB disk, 10 TB outbound, with an idle rule, under 20 percent use for 7 days risks reclaim. Forgejo 15 LTS in Docker plus SQLite, no separate database for solo use. Cloudflare Tunnel, free, no open ports, no public IP exposure. A subdomain of a domain you own costs $0. A new .com runs about $11.17 a year. Google e2-micro with 1 GB RAM is too small as a primary.

What a Forgejo migration would transfer: code, branches, tags, issues, pull requests, labels, milestones, releases, wiki, LFS. What it would not transfer: stars, watchers, fork network, branch protection, webhooks, secrets, Actions secrets, Discussions, Projects. CI must be rewritten, GitLab CI does not run on Forgejo. Bulk migrate with `POST /api/v1/repos/migrate`. Test one small repo first. A retry does not resume, it starts over.

Backup, if that server is ever built: shut Forgejo down during backup. Keep `app.ini` and the `SECRET_KEY` safe, losing them loses the install. Back up the data directory and the database together, same moment, or restores will mismatch.

Sources: Dec 8, 2026 self-hosted git research, 10 workers. Forgejo docs: https://forgejo.org/docs/latest/ - Gitea docs: https://docs.gitea.com - Oracle free tier: https://www.oracle.com/cloud/free/

## 8. Correction note

The first version of this repo, Dec 10, 2026, presented the Forgejo research in section 7 as if it was the site. That was wrong. Git-FED called it out Dec 10, 2026: this repo is supposed to be about how we created our own space. Version 0.2.0, Dec 10, 2026, fixes that. The space is sections 1 to 6. Forgejo is background only, section 7.

Check out Muse, your personal AI agent. Code: 5F2V31 - https://muse.ai/join
