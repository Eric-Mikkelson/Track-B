# Milestone 7 — Process Design

**Team:** Universe 7 | **Track:** B — AI & Analytics | **Client:** Wasatch Outfitters Collective (WOC)

## Original process-design work

The individual Milestone 7 financial-services assignment developed three webpage versions: an existing-process description, centralized request submission and tracking, and automated prioritization with management analytics. The same design principles are applied here to WOC. The map below reconstructs the WOC workflow from the team proposal, README and implementation plan; it is not an independently observed process.

## Current-state process map

```mermaid
flowchart TD
 A[Customer inquiry] --> B[Email: 23.6 hrs]
 A --> C[Instagram: 24.6 hrs]
 A --> D[Phone: 2.1 hrs]
 A --> E[Web form: 2.1 hrs]
 B --> F[Separate email records]
 C --> G[Separate DM records]
 D --> H[Separate phone records]
 E --> I[Separate web records]
 F --> J[Manual staff review and resolution]
 G --> J
 H --> J
 I --> J
 J --> K[Limited shared history and reporting]
```

Times represent average ticket resolution by channel, not individual step durations. Source: WOC support dataset, 800 tickets, January–June 2026, as summarized in Milestone 12.

## Bottlenecks and information gaps

| Current weakness | Business impact | Proposed improvement |
|---|---|---|
| Disconnected channels | Limited shared customer history and tracking | Centralized CRM and standardized ticket records |
| Repetitive manual work | 71% of tickets involve routine inquiries | Approved self-service answers and AI-assisted drafts |
| Slow digital resolution | Email and Instagram average approximately 24 hours | Shared queue, routing and staff escalation |
| Limited consolidated reporting | Managers have difficulty monitoring service performance | Tableau reporting on topics, resolution time and CSAT |

## Future-state direction

Centralize intake, route routine questions to approved self-service, escalate complex or sensitive cases to staff, record outcomes in the CRM and report performance to managers. Roll out channels in phases according to Milestone 12. These are proposed improvements, not achieved results.

## Connection to the presentation

Supports slide 5 (Current-State Process Map) and informs slide 6 (Future-State Solution). Sources: individual Milestone 7 process-design assignment, team proposal, team README and Milestone 12 baseline and roadmap. This is a final-presentation supplement to the original coursework.

## Original evidence and presentation artifacts

- [Original comparison, drafts 1–2](evidence/original-draft-comparison-part-1.png) and [draft 3](evidence/original-draft-comparison-part-2.png) — excerpts from Milestone 7, pages 3–4 (financial services exercise).
- [WOC current-state map, slide 5](evidence/woc-current-state-slide-5.png) and [WOC future-state map, slide 6](evidence/woc-future-state-slide-6.png) — final presentation exports, not original lab artifacts.

## AI use

We used AI tools to help analyze data, draft documents, and build prototypes. All work was reviewed and edited by team members.
