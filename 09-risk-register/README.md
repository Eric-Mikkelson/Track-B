# Milestone 9 — Cybersecurity, Privacy & AI Risk Register

**Team:** Universe 7 · **Track:** B — AI & Analytics · **Owner:** Samuel True (Risk & Governance)

## Scope

This register covers the risks of the team's recommended solution: a centralized CRM that consolidates WOC's phone, email, web form, and social media channels, plus a customer-facing AI assistant that answers routine questions and escalates complex or sensitive cases to staff.

> **Platform assumption:** HubSpot Service Hub is used as the reference CRM. Replace with the platform selected in Milestone 5 if different; the risks and controls apply to any SaaS CRM with built-in AI.

## Data basis (woc_track_b_support.csv, 800 tickets, Jan–Jun 2026)

| Finding | Value | Risk implication |
|---|---|---|
| Email + Instagram share of volume | 60% (316 + 167 tickets) | The AI and CRM will mostly run on these two channels |
| Avg resolution, Email / Instagram vs Phone / Web Form | 23.6 / 24.6 hrs vs 2.1 / 2.1 hrs | Written channels are ~12× slower, which drives the business case |
| Routine topics (Rental Availability, Class Registration, Repair Status) | 71% of tickets | These are safe for AI; the rest need human judgment |
| Late-fee waiver rate by channel | Phone 76%, Instagram 58%, Email 51%, Web Form 46% | Policy is applied inconsistently, and an AI could make that worse (R10) |
| Avg CSAT; share of ratings at 1–2 | 3.0 / 5; 42% | Customers are already dissatisfied, so a bad AI experience compounds it |
| CSAT missing | 30% of tickets | Limited ability to measure AI impact (R8) |
| Correlation of resolution time with CSAT | −0.01 (none) | Speed alone will not raise CSAT; accuracy and consistency matter (R1, R10) |

## Scoring method

- **Likelihood:** 1 = Low (unlikely in first year), 2 = Medium (plausible), 3 = High (expected without controls)
- **Impact:** 1 = Low (minor inconvenience), 2 = Medium (lost sales, CSAT drop, rework), 3 = High (customer harm, legal exposure, loss of trust)
- **Risk score = Likelihood × Impact** (max 9). Scores of 6–9 are priority risks requiring controls before launch.

## Risk register

| # | Risk (business language) | Category | L | I | Score | Control (sized for WOC) | Owner |
|---|---|---|---|---|---|---|---|
| R1 | **AI gives an inaccurate or unsafe answer** — e.g., wrong rental policy, or gear/terrain advice that leads a customer into danger | AI / Safety | 2 | 3 | **6** | AI answers only from an approved WOC knowledge base; safety-critical topics (avalanche, injury, route conditions, medical) always escalate to a human expert; AI discloses it is an AI; weekly audit of a 25-chat sample | Customer Support Manager |
| R2 | **Customer data exposed after centralization** — one CRM now holds every customer's contact and order history, making it a single, high-value target | Cybersecurity | 2 | 3 | **6** | MFA required for all users; role-based access (support staff see support records only); vendor must hold SOC 2 Type II; quarterly access review; remove ex-employees same day | Operations / IT Lead |
| R3 | **Escalation fails** — an upset customer or complex case gets stuck in an AI loop and leaves | Customer experience | 2 | 3 | **6** | "Talk to a person" option on every AI reply; automatic handoff on keywords (refund, damaged, injured, complaint) or two failed answers; handoff includes conversation summary; 4-business-hour human response target | Customer Support Manager |
| R4 | **Account takeover via the chatbot** — someone impersonates a customer to obtain order details or change an address | Cybersecurity / Privacy | 1 | 3 | 3 | AI cannot access order or account data for unauthenticated users; order lookups require login or email verification code; AI never requests passwords or payment data | Operations / IT Lead |
| R5 | **Vendor uses WOC customer conversations to train its models**, or stores data longer than disclosed | Privacy / Vendor | 2 | 2 | 4 | Business-tier contract with "no training on customer data" clause and signed Data Processing Agreement; 24-month retention policy; privacy notice updated to disclose AI use | Executive Sponsor |
| R6 | **Staff do not adopt the CRM** — employees keep using personal inboxes and phone notes, so data stays scattered and dashboards are wrong | Organizational | 3 | 2 | **6** | Involve support staff in knowledge-base design; position AI as an assistant, not a replacement; CRM becomes the only system for logging contacts after Day 60; adoption tracked weekly | Executive Sponsor |
| R7 | **Knowledge base goes stale** — seasonal prices, rental inventory, or policies change and the AI keeps giving old answers | AI / Data quality | 3 | 2 | **6** | Named knowledge-base owner; review before each season (ski, summer); every policy change requires a same-week KB update; AI answers include "last updated" date | Marketing Director |
| R8 | **Poor data migration** — duplicate or incomplete customer records undermine dashboards and personalization | Data quality | 2 | 2 | 4 | De-duplicate on email/phone during import; required fields (channel, topic, resolution) on every ticket; monthly data-quality check | Operations / IT Lead |
| R9 | **CRM or AI outage** during peak season leaves customers without support | Availability | 1 | 2 | 2 | Vendor SLA ≥ 99.9%; documented fallback to phone and shared email; status banner on website chat | Operations / IT Lead |
| R10 | **Inconsistent fee and policy decisions** — data shows late-fee waivers granted 76% of the time by phone but 46% by web form; an AI trained on past tickets could copy this inconsistency | Governance / Fairness | 3 | 2 | **6** | Written late-fee waiver policy approved by management; AI never decides waivers or exceptions, and all late-fee disputes route to staff; monthly waiver-rate check by channel | Customer Support Manager |

## Priority risks (presentation slide 9)

| Risk | Likelihood | Impact | Key control |
|---|---|---|---|
| R1 — Inaccurate or unsafe AI answer | Medium | High | Approved-knowledge-only answers + mandatory human escalation for safety topics |
| R2 — Customer data exposure | Medium | High | MFA, role-based access, SOC 2 vendor |
| R3 — Escalation failure | Medium | High | Always-available human handoff with conversation summary |
| R10 — Inconsistent fee decisions (76% vs 46% waived) | High | Medium | Written waiver policy; AI never decides waivers |

**Why these:** each one directly threatens leadership's stated priorities: customer privacy, trust, and avoiding inaccurate or unsafe AI responses. Each is also introduced or amplified by the proposed solution. R10 is the strongest finding in the data, because WOC's own tickets show the inconsistency the case describes.

## Residual risk and review

After controls, R1–R3 are expected to fall to Low likelihood (score ≤ 3). Residual risk is accepted by the Executive Sponsor and reviewed quarterly by the AI Governance Committee (see Milestone 12). Any privacy incident or unsafe AI answer triggers an immediate review and, if needed, suspension of the AI assistant until fixed.

## Links to other milestones

- **Milestone 1/2 (data):** figures above come from `woc_track_b_support.csv`. Limitations: six months of data only (no full seasonal cycle), 30% of CSAT missing, and resolution time measures time to close, not first response.
- **Milestone 8 (AI interaction test):** failure cases from testing map to R1, R3, and R4.
- **Milestone 12 (implementation):** every control above has an owner and deadline in the roadmap.
