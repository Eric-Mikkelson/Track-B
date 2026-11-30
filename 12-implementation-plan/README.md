# Milestone 12 — Implementation Roadmap & AI Governance Plan

**Team:** Universe 7 · **Track:** B — AI & Analytics · **Owner:** Samuel True (Risk & Governance)

## Objective

Roll out a centralized CRM and an AI-assisted customer support assistant at WOC in three phases, so that response time and consistency improve without exposing customers to inaccurate AI answers or privacy risk. AI assists staff; it does not replace them.

> **Platform assumption:** HubSpot Service Hub (replace with the Milestone 5 selection).

## Baselines (woc_track_b_support.csv, 800 tickets, Jan–Jun 2026)

| Metric | Baseline |
|---|---|
| Avg resolution time, all channels | 15.3 hrs |
| Avg resolution, Email / Instagram DM | 23.6 / 24.6 hrs |
| Avg resolution, Phone / Web Form | 2.1 / 2.1 hrs |
| Routine tickets (Rental Availability, Class Registration, Repair Status) | 71% |
| Largest single topic | Rental Availability, 41% |
| Avg CSAT (1–5) | 3.0; 42% of ratings are 1–2 |
| CSAT response rate | 70% |
| Late-fee waiver rate, Phone vs Web Form | 76% vs 46% |

## Roles

| Role | Responsibility |
|---|---|
| **Executive Sponsor** (GM / COO) | Approves budget, accepts residual risk, chairs governance committee |
| **Customer Support Manager** | Owns AI escalation rules, transcript audits, staff training |
| **Marketing Director** | Owns knowledge base content and customer-trend dashboards |
| **Operations / IT Lead** | Owns CRM configuration, access control, vendor management |
| **Support Champions** (2 staff) | Test features, coach peers, report issues |

## Phased roadmap

### Phase 1 — Foundation (Days 0–30)

| Action | Owner |
|---|---|
| Sign CRM contract with Data Processing Agreement and "no training on customer data" clause | Executive Sponsor |
| Configure CRM: MFA, role-based access, ticket fields (channel, topic, resolution, CSAT) | Operations / IT Lead |
| Connect email and web form channels; import and de-duplicate existing contacts | Operations / IT Lead |
| Build knowledge base starting with Rental Availability (41% of tickets), then Class Registration and Repair Status | Marketing Director + Support Champions |
| Write one late-fee waiver policy so the decision no longer depends on channel | Customer Support Manager |
| Approve AI use policy and escalation rules (below) | Governance Committee |
| Add "first response time" field and automatic CSAT survey on ticket close | Operations / IT Lead |

**Success metrics:** Email and Web Form live in CRM · 100% of users on MFA · knowledge base covers the 3 routine topics · waiver policy published.

### Phase 2 — Pilot (Days 31–90)

| Action | Owner |
|---|---|
| Launch AI assistant on **website chat only** | Operations / IT Lead |
| AI drafts email replies; **staff review and send** (human-in-the-loop) | Customer Support Manager |
| Train all support staff (2 sessions + quick-reference guide) | Customer Support Manager |
| Weekly audit of 25 AI conversations; fix knowledge-base gaps | Customer Support Manager |
| Launch Tableau/CRM dashboard for response time, topics, CSAT by channel | Marketing Director |
| CRM becomes the only approved system for logging customer contacts (Day 60) | Executive Sponsor |

**Success metrics:**
- AI answer accuracy ≥ 95% on audited sample
- Correct escalation on ≥ 95% of safety/complaint cases
- Email average resolution down from 23.6 hrs to under 12 hrs
- Late-fee waiver rate within 10 points across channels
- ≥ 90% of support contacts logged in CRM
- Zero privacy incidents

**Go / no-go gate (Day 90):** the Governance Committee expands the AI only if all pilot metrics are met.

### Phase 3 — Scale (Months 4–12)

| Action | Owner |
|---|---|
| Add Instagram DMs (21% of tickets, 24.6-hr avg) and phone call logging to CRM | Operations / IT Lead |
| Allow AI to auto-send answers for approved low-risk categories (hours, shipping, sizing) | Governance Committee |
| Seasonal knowledge-base reviews before ski and summer seasons | Marketing Director |
| Marketing dashboard on seasonal demand and most-requested products | Marketing Director |
| Quarterly governance review; annual vendor security review (SOC 2 report) | Executive Sponsor |

**Success metrics:**
- 30–40% of routine inquiries resolved by AI without staff time (about 21–28% of all tickets)
- Email and Instagram average resolution under 4 hrs, close to phone levels
- CSAT from 3.0 to 3.5, with share of 1–2 ratings below 25%
- CSAT response rate from 70% to 85%, so impact can be measured
- Consistent answers across all four channels (audited quarterly)
- Support staff time shifted toward complex, expert questions (tracked via ticket mix)

## AI governance

### AI use policy

| AI **may** | AI **may not** |
|---|---|
| Answer routine questions from the approved knowledge base | Give safety-critical advice (avalanche, terrain, injury, medical) |
| Draft replies for staff review | Issue refunds, discounts, or policy exceptions |
| Summarize conversations for handoff | Access account or order data for unverified users |
| Tag and route tickets by topic | Request passwords or payment information |
| | Present itself as a human |

### Escalation rules

The AI hands off to a human, with a conversation summary, when:

1. The customer asks for a person.
2. The topic involves safety, injury, damaged gear, or a complaint.
3. A refund, exception, or **any late-fee dispute** is raised (14% of tickets; waiver decisions stay with staff).
4. The question is not covered by the knowledge base.
5. The AI fails to resolve the question after two attempts.
6. Negative sentiment is detected.

**Target:** a human responds within 4 business hours.

### Human oversight

- Weekly transcript audit (25 chats) by the Customer Support Manager.
- Monthly Governance Committee meeting during the pilot; quarterly after that.
- Any unsafe answer or privacy incident suspends the affected AI feature until the root cause is fixed.
- Controls map to the Milestone 9 risk register (R1–R10).

## Change management

**Primary adoption challenge:** support staff may see the AI as a threat to their jobs, and some will keep using personal inboxes and phone notes. If that happens, data stays scattered and the dashboards become unreliable (Risk R6).

**Response:**
- **Message:** leadership communicates from Day 1 that the AI handles repetitive questions so staff can focus on expert outdoor advice. Headcount is not the goal.
- **Involvement:** staff help write the knowledge base and escalation rules, which gives them ownership.
- **Champions:** two support champions pilot features first and coach their peers.
- **Reinforcement:** an adoption dashboard is reviewed weekly, and teams that improve response time and CSAT are recognized.

**Secondary challenge:** customers may distrust the AI. To address this, the AI discloses that it is an AI, a human option is always available, and an updated privacy notice explains how data is used.
