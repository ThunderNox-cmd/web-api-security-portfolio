# Git Commit Conventions and Repository Maintenance Guide

## Commit Message Conventions

Use short, clear prefixes modeled on Conventional Commits:

| Prefix | When to Use | Example |
| :--- | :--- | :--- |
| `docs:` | Methodology, notes, README, glossary, or link fixes | `docs: update OWASP Top 10:2025 mapping links` |
| `report:` | Adding or updating a sanitized lab report | `report: add sanitized WEB-002 Juice Shop assessment` |
| `template:` | Modifying Markdown or HTML/PDF report templates | `template: refine print CSS spacing in pdf-ready-report.html` |
| `checklist:` | Updating or adding assessment checklists | `checklist: add resolver auth check to GraphQL list` |
| `chore:` | `.gitignore`, GitHub templates, or cleanup | `chore: ignore exported .har files in .gitignore` |

Keep subjects under 72 characters, imperative mood, and never put tokens, passwords, or internal target names in commit messages.

## Monthly Maintenance Checklist

- [ ] Review all internal Markdown links for broken paths after renaming or moving files.
- [ ] Run a quick secret check across the repo before pushing (`git diff --cached` review).
- [ ] Verify OWASP, CWE, and FIRST references are still accurate and reachable.
- [ ] Update [lab-tracker/README.md](../lab-tracker/README.md), [remediation-tracker.md](../remediation/remediation-tracker.md), and root [README.md](../README.md) whenever a new lab is genuinely finished.
- [ ] Prune duplicate notes and move real mistakes/troubleshooting lessons into [lessons-learned/README.md](../lessons-learned/README.md).
- [ ] Remove any listed tool in `README.md` that you haven't actively practiced with.
