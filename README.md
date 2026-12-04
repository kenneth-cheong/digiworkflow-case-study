# DigiWorkflow: replacing monday.com company-wide at a digital agency

> Case study. The code is private (it belongs to my employer); this page describes what I built and how.

**Role:** sole engineer, from design to cut-over · **When:** 2026 · **Stack:** Python (AWS Lambda + SnapStart), MongoDB, S3, EventBridge, vanilla JS front end

## The problem

The agency ran every client campaign, onboarding checklist and team process on monday.com: over a thousand boards and thousands of automations built up over years. Seat costs grew with headcount, the data couldn't be joined with our SEO, ads and reporting data, and every new idea had to fit monday's column types.

The hard part was not building a board app. It was **moving a live company off one without stopping work for a day**.

## What I built

A work-management app with boards, groups, rows, sub-items, updates, files, views, forms and automations, and a migration path that let teams move one board at a time.

| | |
|---|---|
| Boards moved | **1,060** (133,844 rows, 105,191 updates, 1.1M activity records) |
| Files moved | **54,230 files, 114 GB**, copied to S3 |
| Views moved | 1,540 |
| Automations | **7,040** exported; ported rules run in DigiWorkflow's own rule engine |
| Today | **941 live boards, ~144,000 automation runs a month**, used daily by the whole team |

```mermaid
flowchart LR
  subgraph Before
    M[monday.com boards<br/>and automations]
  end
  subgraph Migration
    E[Exporter<br/>boards, rows, updates,<br/>views, automations, files] --> S[(MongoDB store)]
    E --> F[(S3: 114 GB of files)]
    P[Automation porter<br/>shadow-runs monday's rules]
  end
  subgraph After
    S --> API[Lambda API<br/>Python + SnapStart]
    API --> UI[DigiWorkflow web app<br/>+ installable phone app]
    API --> R[Rule engine<br/>fires on every change]
    EB[EventBridge schedules] --> R
    API --> H[Webhook feed in<br/>monday's own shape]
    H --> CP[Client portal and<br/>other consumers]
  end
  M --> E
```

## Decisions worth explaining

- **Board-by-board authority switch.** Each board had one "source of truth" flag. The first board was flipped only after 90 days with no activity on it in monday, so nothing could be stranded. Busy boards moved last, once the rule engine had been proven on quiet ones.
- **Shadow-running automations before arming them.** The porter ran monday's own rules in DigiWorkflow *without writing anything*, logging what it would have done. Rules were armed only once their output matched monday's.
- **Keeping monday's webhook shape.** The webhook feed sends bodies in monday's format with monday's own IDs, so the client portal and other consumers moved over by changing one URL, not by being rewritten.
- **Rules fire on the server the instant a row changes**, not in whichever browser tab happens to be open, so automations run even when nobody has the board open.
- **An AI assistant can propose an automation** from a plain-English request. A person reviews and saves it; it never arms itself.

## Things that went wrong, and what I changed

- **Rules compared snapshots, not changes**, and the store only re-snapshotted a board when its row count changed, so some edits never triggered rules. Fixed by firing rules on each update as it lands.
- **SnapStart bills every published Lambda version**, not just the live one. Over 300 versions built up to about $35 a day before I noticed. The deploy script now prunes old versions automatically.
- **642 of 665 webhook automations turned out to be dead**, and one live one pointed at a developer's ngrok tunnel. Auditing them before cut-over avoided porting broken integrations.

## Result

monday.com sync was switched off in September 2026. The team works in DigiWorkflow every day, and campaign, client and reporting data now live in one place, so a single page can show an account's work, spend, rankings and next steps.
