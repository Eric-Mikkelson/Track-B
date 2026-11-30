# Prompt Log: WOC Support Assistant Prototype (Slide 10, B6)

**Tool used:** Claude (AI-assisted coding)
**Output:** `woc-customer-service-prototype.html` (single HTML file, no backend)
**Inputs supplied:** Milestone 10 rubric, `woc_track_b_support.csv` (800 tickets), saved WOC Support Assistant brief, team deck (for style)

## 1. Scoping
**Prompt:** "what am i making man" (after sharing the Slide 10 rubric)
**Result:** Deliverable defined as a small customer service web page, a screen recording, and a prompt log, all committed to GitHub.

## 2. Build plan
**Prompt:** "give me all the prompts that i would need to do for this to get started on this and get it done in the next thirty minutes"
**Result:** Three build prompts: (1) single-file HTML chat page for WOC with a built-in FAQ and no backend; (2) escalation logic with an "Escalated to staff" tag and a Staff Queue panel; (3) sample question buttons, typing animation, bug fixes. Plus a prompt for this log.

## 3. Build
**Prompt:** "alright do this now"
**Result:** First version of the page and the prompt log.

## 4. Rebuild from the real project materials
**Prompt:** "i need this webpage" (with the ticket CSV and saved WOC assistant brief uploaded)
**Result:** Page rebuilt around the real brief: answers only from approved info, "I don't know" otherwise; safety always escalates and the stop-use warning repeats on pushback; never decides fees or refunds; every reply offers "Talk to a person"; handoffs include a summary and a 4 business hour target; business questions answered from the ticket data. No hours, prices, or inventory invented.

## 5. Slide 10
**Prompt:** "create the slide for me"
**Result:** One-slide Slide 10 covering what it does, which part of the solution it supports, and how it was built.

## 6. Separate files and link
**Prompt:** "give me separate files for the prompts and the webpage etc and the url the public one"
**Result:** Webpage, prompt log, and slide delivered separately; webpage published to a shareable link.

## 7. Match team deck style
**Prompt:** "use this style for the slide and the layout for the webpage" (with team deck PDF)
**Result:** Slide and webpage restyled to the deck: white background, navy and light-blue cards, Arial, navy banner.

## How this supports the WOC solution
The prototype demonstrates the AI self-service part of the recommendation: approved answers to routine questions on website chat, with complex cases, safety issues, complaints, and fees routed to staff. It targets the gap between email (23.6 hrs average) and phone or web form (2.1 hrs).

## Limits
Proof of concept: no live inventory, no real customer data, simulated staff handoff. The 4 business hour response and under-12-hour email goal are targets, not measured results. The page uses keyword matching, not a trained model.
