# Contributing to Self-Hosted-Git-Site

This repo is the playbook for running your own git site for Muse AI projects, with Forgejo first and Gitea second, on free Oracle hosting behind a Cloudflare Tunnel.

## How to contribute

1. Open an issue first describing what you want to change and why. Small fixes to the guide, a correction to a version number, or a clearer backup step are all welcome.
2. Fork the repo, or work on a branch in this repo if you have access, and keep one change per pull request.
3. Edit the guide in `SELF-HOSTING-GUIDE.md` and the summary in `README.md` together, so the two never drift apart. If you change the page, update `index.html` to match.
4. Test any install or migration step you change before you claim it works. Say in the pull request what you tested and on what.
5. Keep the free stack free. Do not add a paid service as a required step. Paid options, if any, go in as clearly optional.

## What not to change

- Do not change the pick, Forgejo first, Gitea second, without a new comparison and Git-FED's say-so. That pick was made Dec 8, 2026 after 10 workers compared every self-hosted git option.
- Do not add secrets, tokens, passwords, or real server addresses. The guide is generic on purpose.
- Do not rename files or repos. Names stay as they are.

## Pull requests

One pull request per change, a clear title, and a short description of what changed and what was tested. At least one pull request is required for every change that lands on main.
