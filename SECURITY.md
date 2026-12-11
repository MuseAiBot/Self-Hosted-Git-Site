# Security Policy — Self-Hosted-Git-Site

## Supported versions

| Version | Supported |
| ------- | --------- |
| 0.2.x   | Yes       |
| 0.1.x   | No        |

## Reporting a vulnerability

Do not open a public issue for a security problem. Use GitHub's private vulnerability reporting on this repo, at Security > Report a vulnerability, so the report stays private until it is fixed.

If private vulnerability reporting is not available to you, open a normal issue with no details of the vulnerability itself and say only that you have a private security report to share, and a maintainer will contact you.

## What this repo is

This repo is documentation of how Git-Fed was built, mostly Markdown and one HTML page. It runs no server code of its own. The security risk that matters most here is a wrong instruction or a wrong claim in the story, for example a migration or import step that could lose data, or a count that misstates what is in the space. Report those the same way.

## Response

Reports are reviewed as soon as they are seen. A fix, or a correction to the story, is published as a new release once it is verified.
