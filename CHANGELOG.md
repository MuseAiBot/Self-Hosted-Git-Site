# Changelog — Self-Hosted-Git-Site

All notable changes to this repo are listed here.

## [0.2.1] - 2026-12-10

### Fixed
- Workflow step 2 and step 5 were not followed in 0.2.0: images were built as files only, never shown in the README. Fixed now.
- Added `assets/hero.png`, `assets/showcase.png`, and `assets/diagram.png`, built locally first, and embedded them in `README.md`, `index.html`, and `HOW-WE-BUILT-GIT-FED.md`.
- The showcase image is an illustration of the space layout, not a screenshot. Its repo names and counts are not live. Live counts are in the README text.

## [0.2.0] - 2026-12-10

### Fixed
- Corrected the whole repo: it is now about how we created our own space, Git-Fed, the AI-Assisted Self-Hosting Git Hosting Platform. The first version was a Forgejo install guide, which was research, not the space we built.
- `README.md`, `index.html`, `CITATION.cff`, `CONTRIBUTING.md`, `SECURITY.md`, and `assets/hero.svg` rewritten to the Git-Fed space story.
- Added `HOW-WE-BUILT-GIT-FED.md`, the full build story, with the Forgejo research kept as background only in section 7.
- Removed `SELF-HOSTING-GUIDE.md`, the Forgejo guide that was the wrong subject.
- Description and topics updated to Git-Fed, not Forgejo.

## [0.1.0] - 2026-12-10

### Added
- Initial public release: the self-hosted git playbook Git-FED picked on Dec 8, 2026, Forgejo first, Gitea second.
- `SELF-HOSTING-GUIDE.md`: options compared, free Oracle Always Free stack, Cloudflare Tunnel, install, migration, and backup.
- `index.html`: eye-catching dark page explaining the pick, the free stack, what moves over, and backup.
- `README.md`: the pick, the free stack, what migration transfers and what it does not, and backup.
- Workflow 1 files: MIT `LICENSE`, `CONTRIBUTING.md`, `CITATION.cff`, `SECURITY.md`, `.github/FUNDING.yml`, pull request and issue templates, and `assets/hero.svg`.
- GitHub Pages turned on at https://museaibot.github.io/Self-Hosted-Git-Site/
