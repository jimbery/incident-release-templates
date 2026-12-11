# Release Risk Scorer

Answer five questions. Add up the points. The total sets the release level.

| # | Question | 0 points | 1 point | 2 points |
|---|---|---|---|---|
| 1 | **Blast radius**: who could be affected if it breaks? | Internal users only | Some customers / one feature | All customers or a core flow (login, payments, data) |
| 2 | **Reversibility**: how fast can we undo it? | Feature flag off in seconds | Redeploy previous version in minutes | Needs a data fix, migration rollback or manual work |
| 3 | **Change size**: how much is changing? | Small, isolated change | Several files or one service | Many services, a dependency upgrade, or infrastructure |
| 4 | **Test coverage**: how well is it tested? | Automated tests cover the change and pass | Partly automated, rest manually tested | Mostly untested or hard to test before production |
| 5 | **Novelty**: have we done this kind of change before? | Routine | New to this area | First time / new third party / new infrastructure |

## Release level

| Total | Level | What's required |
|---|---|---|
| 0-3 | **Low** | Short Go / No-Go checklist (section A). Automated tests green. Ship any time in working hours. |
| 4-6 | **Medium** | Full Go / No-Go checklist. One-page Test Plan. Named person runs Post-Release Verification. Avoid the last 2 hours before a weekend or holiday. |
| 7-10 | **High** | Everything in Medium, plus a written Rollback Plan, a rollback rehearsal in staging, a 10-minute go/no-go call, and a release window with the right people online. Support team warned in advance. |

## Rules of thumb

- Any change to **authentication, payments, permissions or personal data** is at least Medium, whatever the score.
- Any **irreversible data migration** is High.
- If two people disagree on the score, use the higher one.
- After a release causes an incident, ask: "Did the scorer get this right?" If not, change the weights.
