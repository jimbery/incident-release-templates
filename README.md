# Incident & Release Templates for Small Software Teams

Free, copy-paste Markdown templates for teams of roughly 3 to 50 people who don't yet have a written incident or release process.

Drop them into Notion, Confluence, a GitHub wiki, or your repo's `docs/` folder. Anything in `[square brackets]` is yours to replace.

## Incidents

| Template | What it's for |
|---|---|
| [Severity matrix](incidents/severity-matrix.md) | SEV1 to SEV4: who gets paged, response targets, update cadence, when a postmortem is needed |
| [Blameless postmortem](incidents/postmortem-template.md) | Summary, impact, timeline, 5 whys, owned action items |

## Releases

| Template | What it's for |
|---|---|
| [Release risk scorer](releases/release-risk-scorer.md) | 5 questions that decide how much process a release needs (Low / Medium / High) |
| [Go / no-go checklist (short)](releases/go-no-go-checklist.md) | The checks every release should pass |

## How to start

1. Copy the severity matrix and fill in the "Your systems" table with your own services.
2. Agree the four levels with whoever is on call.
3. Next time something breaks, use the postmortem template within 5 working days.
4. Score your next release with the risk scorer before you ship.

## Want the full kits?

These are taken from two paid kits by the same author. Each kit also includes Word and PDF copies and an Excel tracker:

- **[Incident & Postmortem Kit](https://littleusefulstudio.gumroad.com/l/incident-postmortem-kit)**: incident runbook, roles cards, comms and status-page templates, postmortem meeting guide, on-call handover, support escalation guide, an OLA template, and an incident tracker that calculates MTTA/MTTM.
- **Release Readiness Kit** ([Little Useful Studio](https://littleusefulstudio.gumroad.com)): full go/no-go checklist, one-page test plan, rollback plan, release notes templates, post-release verification, a 15-minute retro, and a release tracker that calculates change failure rate.

Both are pay-what-you-want. The free templates here stand on their own, so you don't need to buy anything.

## Licence

The templates in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use and adapt them freely, including commercially, with attribution.

Contributions welcome: open an issue or PR if something is unclear or missing.

Made by [Jay](https://github.com/jimbery), a QA and operations lead.
