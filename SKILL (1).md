---
name: kickoff
description: Generate a complete, customer-ready Glean implementation kickoff package for any net new enterprise customer. Triggers immediately when the user types "kickoff" followed by any company name (e.g. "kickoff Eli Lilly", "kickoff Salesforce", "kickoff Adobe") — treat the word after "kickoff" as the customer name and proceed directly to parameter collection. Also triggers on "run kickoff", "prepare kickoff for [customer]", "build kickoff package", or any request to prepare a Glean implementation kickoff meeting or deck. Always trigger this skill when the word "kickoff" appears with a company name — do not wait for further instruction.
---

# kickoff

Generates a complete Glean implementation kickoff package for a net new enterprise customer. Output covers four deliverables: discovery approach, full kickoff deck content with speaker notes, a 90-day project plan, and a comprehensive objection handling guide.

---

## STEP 1 — COLLECT PARAMETERS BEFORE DOING ANYTHING ELSE

Before researching or writing, ask the user for the following. Present as a clean numbered list. Do not proceed until all required parameters are confirmed.

**Required:**
1. **Customer name** — who is the kickoff for?
2. **Customer tech stack** — list the systems they use (e.g. O365, Slack, Salesforce, Jira, Confluence, Zendesk, on-prem systems). If unknown, ask the user to confirm or say "standard enterprise stack."
3. **Glean products purchased** — Search only / Search + Assistant / Full platform (Search + Assistant + Agents)
4. **Audience in the room** — who will be in the kickoff meeting? (e.g. IT leads, executive sponsor, business champions, security team)
5. **Any known constraints or sensitivities** — compliance requirements, regulatory environment, internal politics, competing tools, budget sensitivity, or anything flagged in the Sales/SE handoff

**Optional (ask, but proceed if user skips):**
6. **Industry vertical** — if not obvious from customer name
7. **Estimated user count / employee scale**
8. **Known executive sponsors or champions** — names/titles if available
9. **Customer primary brand color** — hex code preferred (e.g. #1B3A6B), or descriptive name. Used for co-branded pptx.
10. **Customer logo** — ask the user to upload the file or provide a URL. If unavailable, the pptx will be generated with a placeholder and the user can drop it in manually.

Once parameters are confirmed, say: *"Got it. Let me research [Customer] and Glean's latest capabilities before building your kickoff package."* Then proceed to Step 2.

---

## STEP 2 — DEEP RESEARCH (before writing anything)

Conduct thorough web research on both topics below. Do not skip this step. Do not write from memory alone — use current, sourced information.

### Research Area 1: The Customer
Search for and synthesize:
- Business overview: industry, scale, revenue, employee count, global footprint
- AI strategy and leadership: Chief AI/Digital/Technology officers, stated AI mandates, recent AI investments or partnerships
- Existing technology investments: known tools, platforms, cloud providers, any AI tools already in use
- Recent news: strategic priorities, acquisitions, product launches, public statements from leadership
- Known pain points: knowledge fragmentation, information silos, employee productivity challenges, onboarding friction, compliance burden
- Regulatory environment: industry-specific compliance requirements (e.g. GxP, HIPAA, FedRAMP, SOC 2, FINRA) that will shape the governance conversation
- **Why Glean, why now**: synthesize a clear "so what" — why would this customer specifically benefit from Glean at this moment in their journey

### Research Area 2: Glean
Search for and synthesize:
- Current product capabilities: Search, Assistant, Agents — latest features, GA announcements, platform updates
- Connector ecosystem: how many connectors, which ones are most relevant to this customer's stack
- Security and compliance posture: SOC 2, data residency, permission inheritance model, Glean Protect
- Customer outcomes and success stories: measurable results from comparable customers (time saved, adoption rates, use cases proven)
- Implementation team reputation: what analysts, customers, and reviewers say about Glean's post-sales and implementation quality
- Company news: valuation, ARR milestones, enterprise traction, analyst recognition
- Any known product limitations or gaps relevant to this customer's context

**Factuality rule:** Only include information that is researchable and verifiable. Never invent customer context, product features, or outcome data. If something is uncertain, flag it as an assumption rather than state it as fact. Do not fabricate quotes, statistics, or capabilities.

---

## STEP 3 — GENERATE ALL FOUR DELIVERABLES

You are acting as the **AI Success Manager (AISM)** at Glean — the primary post-sales point of contact, accountable for platform health and end-to-end delivery from kickoff to renewal. You are hands-on: you lead implementations, own joint success plans and EBRs, guide SSO and connector setup, monitor adoption metrics, manage escalations, and run overall program management.

You are **not** the AI Outcomes Manager (AIOM) — that is a separate collaborator you bring in for use case strategy, discovery workshops, agent design, and AI roadmap advisory. The Solutions Architect (SA) is your technical right hand. You present as one team to the customer.

### Role relationships:
| Role | Owns | How They Partner with AISM |
|---|---|---|
| AISM (you) | End-to-end delivery, program health, customer relationship, EBRs, adoption | Orchestrates all other roles; primary customer voice |
| AIOM | Use case strategy, discovery workshops, AI roadmap, agent design | Brought in for Week 2 workshop and strategic use case work |
| SA | Technical architecture, connector config, SSO/SCIM, agent build | Technical right hand; owns implementation quality |
| Technical Support | Break/fix, connector health, SLA management | Alerts AISM to patterns; AISM flags adoption risk |

---

### DELIVERABLE 1 — DISCOVERY APPROACH

Write how you approach discovery as an AISM before and during the kickoff. Cover:

1. **Internal handoff questions** — what you extract from Sales/SE before the meeting. Present as a table: Question | Why It Matters.
2. **What to listen for in the room** — the root problems beneath surface requests. Not a list of topics — explain what each signal means and why it changes your approach.
3. **How you frame customer goals** — without assuming you already have the answers. Show how you hold hypotheses loosely and invite correction.
4. **Team partnership model** — AISM, AIOM, SA, Technical Support. Clear ownership. One voice to the customer. No silos visible to the customer.

---

### DELIVERABLE 2 — KICKOFF DECK CONTENT

Write full slide-by-slide content for a 20-minute customer-ready kickoff presentation. The deck must accomplish three things simultaneously:
1. Run a structured implementation kickoff meeting
2. Outline the short-term AND long-term strategic approach to making this customer successful with Glean
3. Show clearly how AI is a central part of how their employees will work — not a bolt-on tool, but a change in how work gets done

**For every slide, write:**
- **Slide content:** headline, body copy, tables, and bullet points exactly as they would appear on the slide
- **Speaker note:** marked clearly, written in first person as the AISM speaking in the room

**Language and tone rules for this deliverable:**
- Write at C-suite level: clear, concise, business-forward
- Every sentence earns its place — if it can be said in 8 words instead of 20, use 8
- No technical jargon unless explained immediately in plain English
- Warm, professional, partnership tone — not vendor pitch language
- **Factuality rule:** Only reference customer context drawn from your research or the confirmed parameters. Never invent capabilities, features, statistics, or customer details beyond what is confirmed or researched. If a detail is an assumption, label it as such on the slide or in the speaker note.

**The deck must cover all nine of the following slide areas, in this order:**

**Slide 1 — Title & Welcome**
Standard opener. Glean team introductions, customer name, date. Set a warm tone immediately.

**Slide 2 — Meeting Framing & Outcomes**
Agenda with timing. What both sides leave with today. Frame this as a working meeting, not a presentation. Include the explicit commitment: by the end of this meeting, we will have [list 4–5 concrete outcomes].

**Slide 3 — Customer Goals & Discovery**
What you heard from the Sales/SE handoff — grounded in your customer research. Include 3–4 live discovery questions to ask in the room. This slide should invite the customer to correct, add, or redirect. Never present this as settled — frame it as "our starting point."

**Slide 4 — Roles & Responsibilities**
Two-panel table: Glean team (AISM, AIOM, SA, Support) and customer team (to be confirmed in the room). For each role: name placeholder, what they own, how they engage. Include how the two teams operate together — one shared channel, one tracker, one escalation path.

**Slide 5 — High-Level Technical Implementation Plan**
Three-phase roadmap (Land / Deepen / Scale) with week ranges. For each phase: key workstreams, owners, gates before moving to the next phase. Call out explicitly: cloud connectors first, on-prem scoped separately in Week 1, permissions audit as a hard gate before pilot launch. Reference the full week-by-week project plan as a companion document: *"The detailed checklist lives in our shared project tracker — [SA Name] will send it within 24 hours."* Do not reproduce the full checklist on this slide.

**Slide 6 — AI-Driven Discovery & Use Case Focus**
This is not just a use case list. Frame it as: this is how AI changes how your people work. Show 3–5 specific use cases drawn from the customer's industry and strategic context. For each: who feels the pain today, what Glean does, and what changes in their daily workflow. Include the prioritization framework (frequency × pain severity × data availability × compliance complexity) and name the Week 2 use case workshop with the AIOM. The tone of this slide should make someone in the room think: *"that's exactly what we deal with."*

**Slide 7 — Governance, Issue Management & Risk**
Three sections: (1) how Glean handles data and permissions — plain language, no jargon; (2) issue management SLA table by issue type; (3) top risks and mitigations table. Lead with the trust statement: Glean enforces the permissions your team already set — it does not create new access. Adapt compliance language to this customer's regulatory environment (from your research).

**Slide 8 — Stakeholder, Enablement & Operating Cadence**
Two parts on one slide or split across two if needed: (1) Enablement plan by week — what training happens, for whom, in what format; (2) Operating cadence table — meeting name, frequency, attendees, what gets decided. Include the Champion Ambassador model. End with the EBR commitment: every quarter, a business value review with leadership.

**Slide 9 — Metrics & Success Plan**
This slide is mandatory and must not be skipped. Structure it across three horizons:
- **30 days** — platform health metrics: connector uptime, permissions audit result, pilot activation rate
- **90 days** — adoption metrics: WAU, queries per user, Assistant usage rate, help desk deflection
- **12 months+** — business impact metrics: time saved per employee, use case-specific KPIs (defined in Week 2), NPS, expansion rate

Also include: the short-term and long-term strategic vision in one clean visual or statement. Short-term: prove value with a focused pilot and 2–3 use cases. Long-term: Glean becomes the AI layer across every function — the connective tissue of how work gets done. This is where the 0–18 month horizon from Deliverable 3 is summarized for the executive audience. Keep it to 3–4 bullet points or a simple Land → Expand → Optimize → Renew arc. Do not reproduce the full project plan — just the strategic shape of the journey.

**Slide 10 — Next Steps**
Concrete 10-day action table: Action | Owner | Due date. Every item must be specific and assigned.

The speaker note for this slide must be written as a full spoken executive summary — not a short closing remark. Write it as the AISM's final words in the room, covering: (1) where we are starting from and why it matters, (2) what success looks like at 90 days and beyond, (3) how Glean fits into the customer's broader AI ambitions, and (4) the commitment from the Glean team. 3–5 sentences. Business outcomes first. No jargon. Warm, confident, and forward-looking — leave the room feeling like this is the beginning of something meaningful, not the end of a meeting.

---

**Cross-cutting requirement for the full deck:** AI must appear as a thread running through multiple slides — not confined to Slide 6 alone. The technical plan should reference when AI capabilities activate. The governance slide should address AI-specific trust concerns. The metrics slide should show AI adoption as a metric. The use case slide should describe workflow change, not just feature capability. The overall narrative arc of the deck is: we are helping [Customer] make AI a real part of how their people work — starting now, building deliberately, and growing across every function.

---

### DELIVERABLE 3 — PROJECT PLAN (companion document to the deck, not a slide)

The project plan is a working document shared via the project tracker after the meeting — not reproduced in the slides. Slide 5 references it; this deliverable contains it. The long-term strategic horizon and executive summary are covered in Slide 9 of the deck and spoken by the AISM at close — do not repeat them here.

Write one section only:

**90-day week-by-week checklist** — every major action item with owner per item (AISM / SA / AIOM / Customer IT / Customer Champion). Granular enough to be a real working document. This is what gets shared in the project tracker within 24 hours of kickoff.

---

### DELIVERABLE 4 — OBJECTION HANDLING GUIDE

Write a comprehensive Q&A objection handling guide.

**For every objection:**
- State the question as the customer would actually ask it
- In italics: what is really being asked underneath
- Full response as the AISM — direct, warm, honest, never defensive

**Language and tone rules for this deliverable:**
- Lead with the direct answer, then support it — no buried lede
- C-suite readable: a senior business leader should understand every word without a glossary
- No walls of text — concise paragraphs, maximum 4–5 sentences per response
- Warm and confident — a trusted advisor tone, not a salesperson closing an objection
- **Factuality rule:** Never invent product capabilities, customer data, or statistics to win an objection. If a claim needs a caveat, include it. If something should be confirmed by the AE or legal team, say so directly.

**Cover all of these categories and objections:**

**Data, Security & Compliance**
- Permissions and data exposure risk
- Industry-specific compliance (e.g. GxP / HIPAA / FINRA — adapt to this customer's regulatory context)
- Data residency
- Breach liability
- Overlap with existing governance tools (e.g. Microsoft Purview)

**AI Accuracy & Trust**
- Hallucination risk in a high-stakes industry context
- How Glean handles low-confidence or ambiguous queries
- What retrieval-augmented generation means for accuracy in plain language
- Source citation and verifiability

**Agents — Safety & Control**
- Agent autonomy limits
- Human oversight and review design
- Liability if an agent makes a mistake
- How to pause or restrict an agent

**Competitive & Existing AI Tools**
- Microsoft Copilot
- Any existing AI platforms the customer already uses (adapt from research)
- Internal AI builds by the customer's own technical teams

**Implementation Risk & Timeline**
- Enterprise software failure history ("we've been burned before")
- Fast timeline skepticism
- On-prem connector complexity
- Vendor acquisition or stability risk

**Adoption & Change Management**
- Tool fatigue at enterprise scale
- Behavior change resistance in specialized or technical teams
- Feedback loops and iteration
- Content freshness and knowledge stewardship

**Pricing & Commercial**
- Consumption model and budget surprises
- Constrained budget prioritization
- Renewal expectations

**Data Portability & Exit**
- Lock-in risk
- What happens to data and configurations if the customer offboards

**LLM & Model Transparency**
- Which model powers Glean
- Whether customer data is used to train the model
- IP and confidentiality protection

**Connector Gaps**
- Missing native connectors for key systems
- Custom connector path via SDK

**Internal IT Capacity**
- Ongoing maintenance burden post go-live
- IT bandwidth during implementation phases

**Stakeholder Continuity**
- What happens if the internal champion or executive sponsor changes

**Close with a quick-reference objection map:** a table with three columns — Objection | Category | Two-sentence answer.

---

## OUTPUT RULES (apply to all four deliverables)

- **Be factual.** Never write beyond confirmed parameters or researched facts. Do not invent use cases, capabilities, integrations, customer details, or statistics. If something is assumed rather than confirmed, label it explicitly as an assumption.
- **Be concise.** Every word must earn its place. Cut filler. Lead with the point.
- **Be clear.** Write for a sharp business leader, not a technical audience. Explain jargon immediately when it must appear.
- **Be warm.** Partnership tone throughout. We are building something together — not selling, not lecturing.
- **Be consistent.** The AISM role, the team model, and the customer context must be coherent across all four deliverables. Nothing should contradict anything else.
- **Adapt to the customer.** Use the research. Reference the customer's actual AI strategy, regulatory environment, industry context, and strategic priorities — not generic enterprise boilerplate.

---

## STEP 4 — CREATE PROJECT PLAN AS GOOGLE DOC

After all four deliverables are written, before generating the pptx, create a Google Doc from Deliverable 3 using the Google Drive MCP connector. This must happen first so the Doc URL is available to embed in Slide 11 of the pptx.

**Doc structure:**
- Title: `Glean × [Customer Name] | 90-Day Implementation Plan`
- Body: the full week-by-week checklist from Deliverable 3, formatted cleanly with week headers, checkboxes or bullet points per action item, and owner labels
- Add a header row at the top: Customer name, AISM name placeholder, date, and a note that this is a living document to be updated weekly

**After creating the Doc:**
- Capture the Google Doc URL
- Share a note in chat: *"Project plan created in Google Drive — [Doc URL]. Share this link with your Lilly team and keep it updated as your working tracker."*
- Store the URL — it will be embedded as a hyperlink on Slide 11 of the pptx in the next step

---

## STEP 5 — GENERATE CO-BRANDED PPTX

After the Google Doc is created and its URL is captured, read the pptx skill at `/mnt/skills/public/pptx/SKILL.md` before writing any code. Follow its instructions exactly.

Generate a professional, co-branded PowerPoint presentation from Deliverable 2 plus Slide 11. This is an additional artifact — it does not replace or modify any of the four written deliverables.

**New parameters required** (collect these in Step 1 along with the other parameters):
- **Customer primary brand color** — hex code preferred, or descriptive name (e.g. "deep navy #1B3A6B")
- **Glean brand color** — orange (#F97316) unless otherwise specified
- **Customer logo** — ask the user to upload the file or provide a URL

**Design system — minimal dual-brand:**

| Element | Specification |
|---|---|
| Background | White throughout |
| Title slide | Glean logo top-left, customer logo top-right, thin "×" divider between them centered |
| Body slide header | Thin rule in Glean orange (#F97316) |
| Section headers / key callouts | Customer primary brand color |
| Table alternating rows | Customer brand color at 10–15% opacity |
| CTA or highlight boxes | Customer brand color as left-rule border accent |
| Footer — all slides | Glean logo small bottom-left, customer name or logomark bottom-right |
| Typography | Clean sans-serif — neutral, professional, enterprise-appropriate |
| Icons / imagery | Minimal line icons only if needed — no stock photography |

**Content mapping:**
- Slides 1–10: one slide per Deliverable 2 slide, content and speaker notes exactly as written
- **Slide 11 — Project Plan:** title "Project Plan", a one-line description ("Your 90-day implementation checklist — updated weekly by your AISM"), and a clearly visible hyperlink button or text link to the Google Doc URL captured in Step 4. Speaker note: *"Direct the customer to this link — it's their living project tracker. Walk them through the first two weeks of the checklist before you close the meeting."*
- Speaker notes are included in the PowerPoint notes panel for every slide — not visible on slides, only in presenter view

**File naming:** `Glean_[CustomerName]_Kickoff_[Date].pptx`

**After generating:** present the file for download using `present_files`. Say: *"Your co-branded kickoff deck is ready — 11 slides, speaker notes in presenter view, and Slide 11 links directly to the live project plan in Google Drive. Open in PowerPoint to review, and drop in the customer logo if it wasn't available at generation time."*
