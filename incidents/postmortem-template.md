# Postmortem: [Incident title]

| | |
|---|---|
| **Incident ID** | [INC-yyyy-nnn] |
| **Severity** | [SEV1-3] |
| **Date** | [date] |
| **Duration** | [start - end, timezone] ([x] min) |
| **Time to acknowledge** | [x] min |
| **Time to mitigate** | [x] min |
| **Author** | [name] |
| **Status** | Draft / In review / Final |

> This is a blameless postmortem. We assume everyone acted reasonably with the information and tools they had at the time. We're looking for ways the system, process or tooling let this happen, not for someone to blame.

## 1. Summary

[Three to five sentences anyone in the company can understand. What broke, who was affected, for how long, and how it was fixed.]

## 2. Impact

- **Customers affected:** [number or %, which segment]
- **What they experienced:** [errors, slowness, missing data]
- **Business impact:** [failed orders, support tickets, SLA credits, revenue estimate]
- **Data impact:** [none / delayed / lost / exposed]

## 3. Timeline

All times in [timezone].

| Time | Event |
|---|---|
| [hh:mm] | [Triggering change or event] |
| [hh:mm] | [First alert or customer report] |
| [hh:mm] | [Incident declared, IC assigned] |
| [hh:mm] | [Key finding] |
| [hh:mm] | [Mitigation applied] |
| [hh:mm] | [Resolved] |

## 4. Detection

- How did we find out? [Alert / customer / colleague]
- How long between the problem starting and us knowing? [x min]
- Could we have known sooner? How?

## 5. Response

- What went well?
- What slowed us down? (Access, missing dashboards, unclear ownership, waiting on someone)
- Were the runbook and severity matrix useful? What should change?

## 6. Contributing factors

Most incidents have several causes. List them; don't stop at the first.

Use "5 whys" on each main factor:

1. Why did customers see errors? Because [ ].
2. Why did that happen? Because [ ].
3. Why? Because [ ].
4. Why? Because [ ].
5. Why? Because [ ].

Consider: code change, config change, capacity, dependency or vendor, missing test, missing alert, unclear ownership, process gap, documentation gap.

## 7. What went well

- [ ]
- [ ]

## 8. Where we got lucky

- [Things that would have made this much worse if they had gone differently]

## 9. Action items

Each action has one owner and a due date. Prefer a few actions that will actually happen over a long wish list.

| # | Action | Type | Owner | Due | Ticket |
|---|---|---|---|---|---|
| 1 | [ ] | Prevent / Detect / Mitigate / Process | [ ] | [ ] | [ ] |
| 2 | [ ] | | | | |
| 3 | [ ] | | | | |

**Types:** *Prevent* stops it happening again. *Detect* finds it faster. *Mitigate* reduces impact next time. *Process* improves how we respond.

## 10. Supporting material

- [Graphs, logs, PRs, chat export, status page history]
