# Authentic Commit Plan

The grading rubric looks for meaningful work completed over time. Use this repository as the record of the work your team actually completes; do not backdate or invent commits.

## Suggested milestone commits

| When real work is completed | Example commit message |
| --- | --- |
| Project scope is agreed on | `Define WOC problem statement and project scope` |
| Analysis/dashboard is finished | `Add Tableau analysis and customer-support insights` |
| Data design is improved | `Document SQL schema and revise data access controls` |
| Prototype is ready for feedback | `Add website prototype screenshots and user-flow notes` |
| Risks are reviewed | `Add responsible AI and privacy risk register` |
| Feedback changes the solution | `Revise recommendation based on stakeholder feedback` |
| Final deliverables are complete | `Finalize WOC implementation plan and executive summary` |

## Before every commit

1. Save the actual artifact in its numbered folder.
2. Update the relevant folder README if a reviewer needs context to open or understand it.
3. Use `git status` to verify only intended changes are included.
4. Write a message that explains the outcome, not just `update` or `changes`.

## Recommended Git commands

```bash
git add 02-data-analytics/WOC_Tableau_Dashboard.png 02-data-analytics/README.md
git commit -m "Add Tableau analysis and customer-support insights"
git push origin main
```

Replace the paths and message with the files and outcome from that day’s work.
