# Checkbox Interview prep

Interview is with **James Han — Co-founder & Chief Product Officer** (also operates as COO). Expect product craft + commercial thinking + product strategy at scale. He came from consulting and was founding CTO, so he'll bias toward someone who is commercial, first-principles, and can bring product to life across design ↔ dev.

---

## 0. TL;DR — what Checkbox is (so I'm grounded)

- **The "AI Legal Front Door" for in-house legal teams.** A no-code platform that centralises every legal request from across the business (email, Slack, Teams, Salesforce, Jira, intranet, forms) into one place, then uses AI agents to self-serve routine work and route the complex stuff to the right lawyer.
- Owns the **full legal-ops stack**: AI Agent + Intake → Workflow → Matter Management → Reporting. That end-to-end ownership is the strategic point.
- **Founded 2016/17 in Sydney** by Evan Wong (CEO), James Han (CPO, my interviewer), Paul Wenck.
- **$23M Series A (Jan 2026)** at a ~**$100M valuation**, led by Touring Capital. Existing investors Peak XV (ex-Sequoia India), Tidal Ventures, plus Conductive Ventures, Five V Capital. Angel: **Jerry Ting** (ex-Evisort founder/CEO, now Head of Agentic AI at Workday) — a very pointed signal about the agentic-legal thesis.
- **Capital efficient:** only ~$6.3M raised before this round. **Eight figures of ARR** (was ~$5.5M ARR on a 37-person team in 2024 → has scaled materially since).
- **100+ enterprise customers:** SAP, PepsiCo, Telstra, Woolworths, Macquarie Group, Hitachi, Invisalign.
- **Proof points:** Hitachi — 83% of routine legal/compliance requests now partly or fully automated. Telstra — ~4,000 hours of productivity restored. SAP — 30+ min/day saved per person via approvals + integrations.
- **US expansion is the current chapter** (hired a Global Growth Leader to drive it). Aussie-born, going global.

---

## 1. Show I've researched the business — framing + insightful questions

**The frame I'd open with:**
- In-house legal is a **cost centre that operates like an unmeasured help desk.** Requests pour in from every channel, every one is manually triaged, and the GC has almost no visibility into volume, cycle time, or where time goes. Checkbox turns that chaos into a **measurable, automatable front door**.
- It's effectively **"shadow legal" → system of record.** Today the business Slacks a lawyer directly; Checkbox makes the front door the path of least resistance, and in doing so captures the data exhaust nobody else owns.
- The wedge is **deflection**: answer instantly if the AI knows it, escalate to a workflow if it needs structure, send to a human if it needs judgement. 83% automation at Hitachi is the proof the wedge works.
- It's the **opposite end of the market from Harvey.** Harvey = AI for elite law firms doing bespoke high-end work. Checkbox = the operating layer for *corporate* legal teams drowning in routine volume. Different buyer, different job.

**Questions I'd ask (commercial / product signal):**
- What does **NRR / expansion** look like once a team is live? Is the growth engine new logos or land-and-expand across business units and request types?
- Where does **churn** come from today, and what's the leading indicator of a healthy vs at-risk account?
- Who's the real economic buyer — **GC, Head of Legal Ops, or the Legal Ops Manager** — and is that shifting as you move up-market / into the US?
- What's the **adoption bottleneck** — getting the legal team to build workflows, or getting the *whole business* to actually use the front door instead of DMing a lawyer?
- How do you think about **outside-counsel spend** as the budget pool you're really attacking vs internal headcount efficiency?
- With **Workday/Evisort, Harvey, and CLMs (Ironclad)** all expanding outward, where's the defensible centre of gravity — intake, the workflow engine, or the proprietary resolution data?
- What breaks first as you scale into the US enterprise — product surface, governance/security expectations, or implementation/services load?

---

## 2. What is the purpose of the product? What problem, for whom?

- **Problem:** "Legal work hits us from everywhere and we have no idea how much there is, how long it takes, or where the bottleneck is." → visibility + a single front door.
- **Problem:** "My expensive lawyers spend their day on NDAs, low-risk approvals and compliance checks instead of the strategic, risk-sensitive work only they can do." → deflect/automate the routine, free up judgement.
- **Problem:** "The business thinks Legal is slow and a blocker." → self-service + fast triage removes friction and changes legal's reputation from gatekeeper to enabler.
- **Problem:** "Every request is reinvented from scratch; institutional knowledge lives in people's heads." → capture knowledge so answers get consistent and reusable.

The deeper purpose: **move in-house legal from guesswork and manual toil to a measured, automated, self-improving operation** — and own the system of record while doing it.

---

## 3. Who is the product for? (user vs buyer — this matters here)

Three distinct groups, classic enterprise split:
- **Economic buyer:** GC / Head of Legal / Head of Legal Ops. They feel the pain of volume, no visibility, team burnout, and budget pressure (esp. outside-counsel spend). GTM is built around *them*.
- **Power users / admins:** Legal Ops + lawyers who triage, build the no-code workflows, and tune the AI. They live in the matter-management + reporting side. Stickiness comes from here.
- **End requesters = the entire company** (sales, procurement, HR, finance, etc.) submitting requests through the front door. They never "bought" it; they just want a fast answer. Product has to be near-zero-friction for them or they revert to Slacking a lawyer.

The tension to talk about: **the buyer and the daily value-realisers are different people.** You sell to Legal, but value is unlocked org-wide. Build GTM around the buyer, build the product experience around both the lawyer *and* the casual requester.

---

## 4. How are they monetising? Business model & unit economics

- **Enterprise SaaS, platform-led.** Almost certainly platform subscription + modules/usage, scaled to company/legal-team size — **not pure per-seat.** Same logic as a "don't price the thing you want everyone to use": the value is the *whole company* self-serving, so you don't want a seat tax throttling adoption of the front door.
- **Two value tiers (the way I'd model it):**
  - **Baseline / always-on (low–mid $ per period):** admin time saved, faster cycle times, visibility/reporting, reduced "where's my request" chatter. Real but commoditisable.
  - **High-value events (the big money):** deflecting **outside-counsel spend**, avoiding compliance/risk incidents, and **unblocking revenue** (e.g. clearing the sales-contract/NDA queue faster = deals close sooner). These dwarf the baseline.
- **Expected-value framing:** value per account ≈ (volume of requests) × (% automatable) × (loaded cost of the lawyer-time deflected) + (risk/outside-counsel avoidance). Hitachi at 83% automation shows how leveraged the top end gets.
- **Growth model = land & expand → NRR is the cornerstone.** Land in one painful use case (e.g. NDA self-service or intake/triage), expand across request types and business units. The budget pool you're really eating into is outside-counsel + headcount. **Expansion + retention is the engine; new logos are top-of-funnel.**
- **It rhymes with the Timescapes "insurance" model but inverted:** instead of one rare high-value event, it's *high-frequency* deflection that compounds — every automated request is a tiny recurring payoff, and the flywheel is volume.

Unit-economics view I'd bring: per-account expansion potential is large (whole enterprise), CAC is high (enterprise sales + implementation), so **NRR and time-to-value during onboarding are the numbers that make or break the model.**

---

## 5. What a PM at Checkbox would be thinking about

- **Problem space & ICP:** which legal-team profile and company size is the sweet spot; how that shifts moving up-market and into the US.
- **User vs buyer:** GTM around the GC/Legal Ops buyer; product experience around both the lawyer-admin *and* the casual business requester.
- **Adoption / behaviour change:** the hardest problem isn't features, it's getting the business to route through the front door and getting legal to trust automation. Activation + change management is the product surface.
- **Trust & accuracy:** in legal, a confidently-wrong AI answer is existential. How do you bound the AI, show its work, keep a human in the loop, and let attorneys correct it? (Their **AI Corrections** feature is exactly this.)
- **Role of AI + the data moat:** the moment you own intake→resolution, every answer/approval is labelled training data. **AI Corrections = a golden dataset that compounds** — direct analogue to the Timescapes "label the value moments and the model improves over time" flywheel. Institutional-knowledge capture is the durable asset.
- **Defining "good":** what's a correct answer differs per org (each company's policies/risk appetite differ). Do we stay opinionated, or make "good" configurable per client via captured knowledge? Probably both — opinionated defaults + per-client tuning.
- **Growth levers:** land & expand, NRR, activation/onboarding, top-of-funnel volume; ideal account size and expansion path.
- **Differentiation & moat:** owning the full stack (intake→workflow→matter→reporting), the proprietary resolution dataset, and being embedded as the system of record.

---

## 6. How are they scaling? (the inflection point James cares about)

- This is a **scale story, not a 0→1 story** — 8-figure ARR, 100+ enterprise logos, now going global. The interesting questions are about the **startup → scaleup inflection.**
- **Enterprise readiness:** governance, security, SSO, audit, data residency — table stakes that get heavier as you move into US Fortune 500.
- **Product ops at scale:** moving from "ship anything for the next logo" to a platform that scales without bespoke services per customer. Configurability vs forking.
- **From services-heavy to product-led implementation:** fast time-to-value is the retention lever; reducing implementation lift (Hitachi went live in months with minimal IT) is a scaling moat.
- **US GTM:** new market, new competitive set (Harvey-adjacent noise, well-funded CLMs), different buyer expectations.
- **The agentic bet:** moving from automating known workflows to AI *agents that take actions* (their "AI Agent Actions" — a conversation becomes a structured matter). That's the bet that re-rates the company from workflow tool → agentic platform.

---

## 7. Constraints & challenges

- **Trust/accuracy in a zero-tolerance domain.** Legal is risk-averse; one hallucinated answer erodes trust hard. Mitigation: human-in-the-loop, escalation, AI Corrections, showing provenance.
- **Behaviour change / adoption.** The whole company has to actually use the front door instead of pinging a lawyer. Same "physical/process blocker to usage" problem Timescapes has — value only realises if the action happens.
- **"Good" is client-specific.** Policies, risk appetite and templates differ per org → knowledge capture and configuration burden.
- **Competitive encroachment from all sides:**
  - *CLMs* (Ironclad) expanding from contracts outward.
  - *Law-firm AI* (Harvey) and horizontal copilots moving down/into corporate.
  - *Point tools* (Streamline, Xakia) on intake/triage.
  - *Horizontal agent platforms* (Relevance AI) and *Workday/Evisort* (note: their own angel Jerry Ting now runs agentic AI at Workday — friend and potential frenemy).
- **Two+ stakeholder groups with competing priorities** (lawyers want control/accuracy; business wants speed/self-service).
- **Enterprise sales + implementation load** vs the goal of product-led, low-touch scaling.
- **Churn risk = a sponsor leaves / reorg / "did we get value?"** — visibility/ROI reporting is itself a retention feature.

---

## 8. Distribution & delivery mechanisms

- **Meets users where they already are:** email, Slack, MS Teams, Salesforce, Jira, intranet, web forms — the conversational AI front door sits on top.
- **Web app** for the legal team: intake queue, no-code workflow builder, matter management, analytics/cycle-time reporting.
- **Integrations** into the enterprise stack (e.g. SAP using Brightflag/PERSUIT alongside Checkbox).
- Distribution insight: the **channel breadth is the adoption strategy** — you reduce friction to near zero by being in the tool the requester already uses, rather than forcing them to "go to the legal portal."

---

## 9. Extra context on the product (worth internalising)

- It's an **agentic, full-stack legal-ops platform**, not a single-point tool. The strategic narrative is "own the front door + the rails behind it."
- Recent capability releases to know:
  - **AI Agent Actions** — turn a single conversation into a fully structured legal matter.
  - **AI Corrections** — attorneys give real-time feedback that immediately improves future AI responses (the data flywheel).
  - **Intelligent Status Update** — keeps matter data accurate automatically.
  - **Institutional knowledge capture + cycle-time reporting** — visibility as a product.
- **No-code** is a core ethos (legal teams build their own workflows without IT) — lowers implementation cost and speeds time-to-value.
- The win condition mirrors Timescapes: success hinges on **quality of insight/answer wrapped in an unobtrusive experience** — serve the right person the right thing at the right moment, without making them think about "the tool."

---

## 10. About James Han (the interviewer)

- **Co-founder & CPO** (also COO). Was **founding CTO** — built the 9x-award-winning no-code platform. So: technical *and* product *and* commercial.
- **Background:** management consulting — VP at 180 Degrees Consulting, strategy research at L.E.K., service design at Fjord. **Education:** BCom/BEng (UNSW) + Masters in Management, Technology & Economics (ETH Zürich, 2015).
- **What this tells me he'll value** (and how to show up):
  - **Commercial outcomes first** — tie every product decision back to revenue, retention, or cost. His consulting/econ background means he thinks in value and tradeoffs.
  - **First-principles** — "why are we even doing this, and what's the better way?"
  - **Managing tradeoffs & prioritisation** — be explicit about what I'd *not* do and why.
  - **Breadth / adaptability** — like Shahan, he probably values PMs who blur design↔dev, can prototype, build system diagrams, do their own data analysis, and use AI across the whole workflow.
  - **The startup→scaleup transition** — he'll be interested in how product processes change from $5M→$50M, enterprise governance, and the inflection point.
- **Likely question:** *"How do you determine value and tradeoffs?"* → answer with a **product process** (below), not vibes.

---

## 11. My product process — how I determine value & tradeoffs

1. **Identify the real problem.** Who, what, when, where, why, how often, how painful. Get to fundamentals before solutioning. (Use reach/depth or RICE to size.)
2. **Tie it to business value.** Which value centre? Baseline always-on (retention/efficiency play) or a high-value centre (outside-counsel deflection, risk avoidance, revenue unblock)?
3. **Desirability.** Would they actually pay / actually use it, or can they work around it? Test the pull.
4. **Feasibility.** Minimum viable form to address the problem; what's the real scope.
5. **Viability.** Model the upside. If general → retention / usage-volume play. If a specific value centre → estimate the % of that value we can realistically capture → ballpark $ created → impact on NRR. Factor **reach vs depth** (broad-but-shallow vs deep-but-targeted).

**Tradeoffs I'd name out loud:**
- **Time-to-value vs depth** — bets that increase deflection/automation should be targeted and rapidly iterated to drive frequency of the payoff.
- **Time-to-revenue & runway** — what must we land now vs invest in for longer-term value.
- **Trust vs automation** — in legal, more automation only ships with the right guardrails/human-in-loop; accuracy is a feature, not a tax.
- **Configurable vs opinionated** — bespoke per-client "good" vs a scalable opinionated default + tuning.
- **Services vs product** — solve with product, not bespoke implementation, unless the bespoke build is a strategic moat.

---

## 12. Personal prep — strengths + creative-solution story

**Creative/innovative solution story** (e.g. Red Marker Chrome extension): pick a moment where the business was heading one way and I found a leaner/sharper path. Be honest about the bet, and land it on **commercial outcomes** — usage, stickiness, user growth — plus relevance to Checkbox's "low-friction, meet-users-where-they-are" thesis.

**Rank my strengths (be ready to):**
1. UX & product experience
2. Determining value — ahead of build (opportunities) and after build (what are my signals)
3. Delivery
4. Go-to-market

---

## 13. Second round — product thinking

Walk a normal product process end-to-end: what are we thinking about, how do we frame the problem, link it back to business value, assumptions made, edge cases.

**A live problem to be ready to reason through for Checkbox:**
- **Intake & triage** — getting the *whole business* to route through the front door, and accurately classifying/routing requests.
- **Automation vs trust** — deciding which request types are safe to fully automate vs assist vs escalate; designing the guardrails.
- **Knowledge capture** — turning every resolved matter into reusable, improving knowledge (the AI Corrections flywheel).
- **Measuring "good"** — cycle time, % within SLA, deflection rate, NRR/expansion; what's the north-star metric and what are the guardrail metrics.
- **Reducing friction before it compounds** — surface and route issues early; move from reactive workflow tool → predictive/agentic system that takes action.

Its core job, like Timescapes, is to turn a messy, subjective, "he-said/she-said" operation into **objective, measured, automatable evidence and action** — just for corporate legal instead of construction sites.
