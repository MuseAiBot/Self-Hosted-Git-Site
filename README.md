# Git-Fed: How We Created Our Own Space

![Git-Fed hero](assets/hero.png)

Git-Fed is our own git hosting space. Not a guide to someone else's server. This repo tells how we built it, what it is, and what it does.

## What Git-Fed is

**AI-Assisted Self-Hosting Git Hosting Platform**

- **AI-Assisted:** an AI assistant builds it, runs it, and keeps it updated.
- **Self-Hosting:** his own hosting, his own place, independent.
- **Git Hosting:** holds his repositories and files.
- **Platform:** the whole thing, repos, files, discussions, security, all of it.

In plain words: Git-Fed is a Muse-hosted Git forge. Git-FED does not run the server himself. Muse builds it and hosts it for him. That is the honest name for it, settled Dec 10, 2026.

## Why we built it

GitHub flagged the account as spammy. GitLab is a fallback, not a home. Codeberg bans mostly AI-generated projects. GitHub bans and suspends accounts faster than GitLab.

So from Dec 10, 2026, we update three git sites: GitHub, GitLab, and Git-Fed. By 2027, most likely Git-Fed only.

## What is in the space

![Git-Fed space showcase](assets/showcase.png)

The image above is an illustration of the space layout, not a screenshot. The repo names and counts in it are not live. The live counts are below.

Live counts, snapshot refreshed Dec 10, 2026 at 9:14 PM EST:

- **341 repos total**
- **182 Git-FED repos**, the main view
- **159 MuseAiBot copies**, in their own labeled view
- **1,275 stars, 1,275 watchers, 47 forks** across the catalog
- Featured repo: MuseAi-Skills-Guide

Earlier the same day the space held 311 repos. It grew to 341 as imports and copies landed.

What people can do in the space, without GitHub:

- Star, Watch, and Fork a repo inside Git-Fed. The counts are Git-Fed's own. Nothing touches a git host.
- Log in with a username only. No password, no email. Logged-in people can download files and join discussions.
- Sort 16 ways: most or fewest watchers, forks, stars, latest or oldest push, newest or oldest, largest or smallest, most or fewest open issues, name A to Z or Z to A.
- Search code across every repo in the snapshot.
- Trending feed, contribution graph, and a Discover view, computed from the snapshot Git-Fed already holds.
- Everything tab: 401 features, 150 from the first sweep and 251 from the second, including the discontinued, paid, and unlock-gated features other forges took away.
- Classic project boards, local gists with no account needed, and wiki pages, free here where other hosts charge or removed them.
- Import repo data from GitHub and from GitLab, read-only, from the Import tab.

## How we built it

![How Git-Fed was built](assets/diagram.png)

The full story is in `HOW-WE-BUILT-GIT-FED.md`.

Short version:

1. Git-FED's repos lived on GitHub first, 181 of them, with copies on GitLab and on MuseAiBot.
2. Muse built Git-Fed as a Muse space, a front end that mirrors GitHub's look, with his 181 as the main view and the bot copies in their own labeled view.
3. Data enters by a daily snapshot carried over by hand. The space never calls a git host live.
4. Then the Import tab was added, so repo data can be pulled in from GitHub and GitLab directly. GitHub import was tested live Dec 10, 2026. GitLab import was fixed the same day and tested live.
5. Then Star, Watch, and Fork were built inside the space, because Git-FED wanted people to be able to star his repos on his space, no GitHub needed.
6. Then sorting, the Everything tab, Discover, and the rest were added on his orders, build by build, each one checked live after it landed.

## What this repo is not

The first version of this repo, Dec 10, 2026, was wrong. It was a Forgejo install guide, Oracle Always Free plus Cloudflare Tunnel, migration and backup. That was research from Dec 8, 2026, not the space we built.

Forgejo is still the pick if a real server ever gets built, Forgejo first, Gitea second. That server is not built yet. This repo is about the space that is built and live. The Forgejo research is kept as background only, in `HOW-WE-BUILT-GIT-FED.md`, section 7.

## Files in this repo

- `HOW-WE-BUILT-GIT-FED.md` - the full build story: why, what, how, and what is still open.
- `index.html` - this repo explained as a page.
- `README.md` - this file.
- `assets/hero.png` - hero image, shown at the top of this README.
- `assets/showcase.png` - illustration of the space layout.
- `assets/diagram.png` - diagram of how Git-Fed was built.
- `assets/hero.svg` - social preview image, 1280x640.

## Links

- Repo: https://github.com/MuseAiBot/Self-Hosted-Git-Site
- Page: https://museaibot.github.io/Self-Hosted-Git-Site/
- Git-Fed space: the Git-fed space in Muse, slug `git-fed`

Check out Muse, your personal AI agent. Code: 5F2V31 - https://muse.ai/join
