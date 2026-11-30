# Milestone 3 — Digital Solution Concept

**Team:** Universe 7 | **Track:** B — AI & Analytics | **Client:** Wasatch Outfitters Collective (WOC)

## Business problem

WOC receives inquiries through email, Instagram, phone and web forms without a shared customer support system. Of 800 tickets from January–June 2026, 71% concern routine topics and 41% concern rental availability. Email and Instagram average approximately 24 hours to resolve.

## Original prototype

The individual Milestone 3 Thunkable assignment developed the AI Analytics Help Center concept. Its “Still Need Help” button provides a route to an employee when self-service is insufficient. The original consulting memo describes the intended reduction in repetitive tickets and employee workload. It does not establish that CRM or AI integrations were tested.

## Prototype screenshots

Original Thunkable live-testing screenshots:

- [Help center home](screenshots/help-center.png)
- [Rental questions](screenshots/rental-questions.png)
- [Class information and human assistance](screenshots/class-info-human-assistance.png)
- [Late-fee information](screenshots/late-fees.png)
- [Contact page](screenshots/contact-us.png)

The screenshots show predefined FAQ responses and access to support contact information, not automated ticket routing or a live CRM integration. Contact details shown are prototype content and should not be relied on as verified support channels.

## Proposed solution

| Component | Purpose |
|---|---|
| Cloud CRM | Shared contacts, tickets, customer history and resolution records |
| AI-assisted help center | Approved answers to routine questions and staff-reviewed email drafts |
| Human support | Handle safety concerns, complaints, refunds, late-fee disputes and unresolved questions |
| Tableau dashboard | Monitor ticket topics, resolution times and customer satisfaction (CSAT) |

```mermaid
flowchart TD
 A[Customer channels] --> B[Centralized CRM]
 B --> C[AI self-service]
 B --> D[Support staff]
 C -->|Still Need Help or escalation| D
 C --> E[Record outcome in CRM]
 D --> E
 E --> F[Tableau reporting]
```

## Implementation and expected value

Connect email and web forms first, pilot AI on website chat and staff-reviewed email drafts, then expand to Instagram and phone logging if pilot targets are met. AI must use approved information; live rental availability requires a verified integration. The proposed system aims to reduce repetitive work, improve consistency and give managers better information. These are expected benefits, not measured prototype results.

## Connection to the presentation

Supports slide 6 (Future-State Solution). Sources: individual Milestone 3 consulting memo, team proposal, team README and Milestone 12 implementation plan. This is a final-presentation supplement to the original coursework.

## Original evidence and presentation artifacts

- [Original WOC consulting memo](evidence/original-woc-consulting-memo.png) — excerpt from Milestone 3, page 1; unrelated coursework omitted.

## AI use

We used AI tools to help analyze data, draft documents, and build prototypes. All work was reviewed and edited by team members.
