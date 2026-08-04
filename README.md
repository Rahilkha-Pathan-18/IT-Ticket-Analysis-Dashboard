# IT Ticket Analysis Dashboard
### 97,498 Tickets · 5 Years · One Investment Decision

Should IT invest in more agents, more training, or better software? The ticket data answers it.

Tools: Excel (Pivot Tables, VLOOKUP, DATEDIF)

---

## Table of Contents
- Snapshot
- Data Quality Check
- Ticket Volume & Categories
- Resolution Time Breakdown
- Agent Performance
- The Big Question: Hire, Train, or Upgrade?
- Formulas Used
- Final Verdict

---

## Snapshot

- Records analyzed: 97,498 tickets (2016–2020)
- Attributes: 16 across 2 sheets (10 in Tickets, 6 in Agents)
- Agents covered: 50
- Missing values found: 0 (verified with `COUNTBLANK` across all columns)

## Data Quality Check

A full `COUNTBLANK(A1:O97499)` sweep across every column confirmed zero missing values — meaning every downstream number in this file is built on a complete dataset, not an estimate.

## Ticket Volume & Categories

| Category | Ticket Count |
|---|---|
| System | 39,002 |
| Login Access | 29,193 |
| Software | 19,570 |
| Hardware | 9,733 |

- ~53 tickets/day on average — a steady, predictable load
- 75.1% of all tickets are IT Requests (service/access) vs 24.9% IT Errors (system faults) — the team is mostly fielding requests, not firefighting

## Resolution Time Breakdown

| Category | Avg. Resolution Time |
|---|---|
| Login Access | < 1 day |
| Software | ~5 days |
| System | ~7 days |
| Hardware | ~8 days |

A 25x gap between the fastest and slowest category — physical/infrastructure issues are the clear bottleneck, not agent skill.

Year-over-year trend: ticket volume climbed steadily from 2016 to 2020, with a sharp spike in November 2020. Best quarterly performance was consistently Q3/Q4 each year — useful for staffing forecasts.

## Agent Performance

| Metric | Value |
|---|---|
| Avg. tickets handled per agent | ~1,950 |
| Agents above the average | 24 of 50 |
| Agents flagged for training | 15 |
| Avg. agent age | 40.5 years |

How agents were flagged for training (not firing): a performance-efficiency score = Satisfaction Score ÷ Resolution Time was calculated per agent. Agents scoring below both the average satisfaction rate and above the average resolution time were flagged — 15 agents met both conditions, isolating a genuine skill gap rather than a team-wide issue.

## The Big Question: Hire, Train, or Upgrade?

Three investment options were tested against the same data:

| Option | What the data showed | Verdict |
|---|---|---|
| Hire more agents | Workload is uneven, but the system itself misroutes priority | Treats a symptom |
| Train agents | Only 15/50 agents underperform — not a team-wide gap | Treats a symptom |
| Upgrade ticket software | "Major" severity tickets are sometimes marked "Low" priority — critical issues get buried | Root cause |

## Formulas Used

```
=COUNTBLANK(A1:O97499)                          -> data quality check
=VLOOKUP($D2,'IT Agents'!$A$1:$J$51,2,0)         -> agent ID to full name
=MID(B4,FIND("@",B4)+1,LEN(B4)-FIND("@",B4)-4)   -> extract email domain
=DATEDIF(birthdate, TODAY(), "Y")                -> agent age
=IF(C4<4.1,"Yes","No")                            -> low satisfaction flag
=IF(D4>4.55,"Yes","No")                           -> high resolution-time flag
```

## Final Verdict

Upgrade the ticket management software first, then train the 15 flagged agents. Hiring is deprioritized — it would only add more people to a system that's already misrouting priority on critical tickets.

Supporting fix: add automatic escalation rules so any ticket marked "Major" or "Urgent" severity can't stay at "Low" or "Unassigned" priority.

---
Project by Rahilkha Rajikkha Pathan · February 2026
