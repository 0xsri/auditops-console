# Spec: Sentinel QA, AI Call-Audit Operations Console

**Author:** Sri Pardhiv Uppalury · **Status:** Concept prototype · **Live prototype:** https://auditops-console.vercel.app *(replace with your deployed URL)*

> A portfolio piece. The company, data and figures are synthetic. The spec is written the way I'd hand it to engineering: complete enough to build from without a second conversation.

---

## 1. Problem

An edtech company's admissions counsellors hold thousands of calls a day with students and parents before they enrol. A compliance team must make sure nothing misleading is said: guaranteed placements, hidden EMI interest, overstated refunds, pressure tactics, enrolments without consent.

Today the operation runs on:
- **AI-assisted audits** that score each call recording against a rubric, but nobody can say how many calls were actually audited, or how fast.
- **Prompt changes shipped on intuition.** There's no fixed test set, so nobody knows whether a change made the AI more accurate or just different.
- **Feedback that either arrives late or floods inboxes.** Employees get one message per finding and start ignoring them.
- **Reports built by hand** from data-team requests, days after they would have been useful.

**Result:** Quality Managers can't answer the three questions leadership asks: *Are we auditing everything? Is the AI right? Are employees acting on the feedback?*

## 2. Goals and success metrics

| Goal | Metric (exact definition) | Baseline | Target (90 days) |
|---|---|---|---|
| Audit every retrievable call, fast | **Same-day audit rate** = calls audited by AI ≤ 24h after call end ÷ calls with a retrievable recording | ~93% | **≥ 95%** |
| Trustworthy AI verdicts | **AI–QA agreement** = AI verdicts confirmed by a Quality Manager ÷ AI verdicts in the 8% random human sample | ~91% | **≥ 93%** |
| Prompt changes provably improve accuracy | % of prompt releases that passed the eval gate | 0% (no gate) | **100%** |
| Timely, non-flooding feedback | **Feedback within SLA** (critical ≤ 2h, minor ≤ 24h) and **messages per employee per day** | ~86% · ~4.3/day | **≥ 90% · ≤ 2/day** |
| Self-serve reporting | Ad-hoc report requests to the data team per month | ~12 | **≤ 3** |

**Guardrails:** zero critical findings auto-sent below 70% AI confidence; human review queue SLA ≤ 48h.

## 3. Users

| User | Job to be done |
|---|---|
| **Quality Manager** (primary) | See coverage and risk at a glance; review AI findings; decide what reaches employees. |
| **Program / Ops owner** | Ship prompt changes safely; tune feedback policy; own the reporting. |
| **Team lead** | See where their team's critical-finding rate is highest and coach on it. |
| **Counsellor** (indirect) | Receive clear, timely feedback without inbox overload. |

## 4. Scope

**In scope (v1):** the four modules below, a global product and date-range filter, light and dark mode, and an event log for every QA action.

**Out of scope (v1):** changing the audit rubric itself (policy team owns it), real-time call monitoring, counsellor-facing UI, automated disciplinary actions, and model fine-tuning. v1 changes prompts only.

## 5. Functional requirements

### 5.1 Overview: "Are we auditing everything?"
1. **KPI row:** calls retrievable, same-day audit rate, feedback on time, critical findings per 100 calls, AI–QA agreement, open review queue. Each shows a delta vs. the previous equal period, a target, and a status badge (✓ On target / ! Watch / ✕ Off target, always icon + label, never color alone).
2. **Throughput chart:** daily same-day audits vs. backlog older than 24h, with annotated incidents (e.g. a transcription vendor outage). Hover shows exact values and the same-day rate.
3. **Coverage funnel:** calls made → recording retrievable → audited same day → feedback delivered on time → human-sampled, with the drop at each step and an auto-generated "biggest leak" sentence.
4. **Findings by category:** critical vs. minor, stacked. Clicking a bar opens the Findings queue pre-filtered to that category.
5. **Team × category heatmap:** critical findings per 100 calls on a single-hue sequential scale, with hover showing the multiple vs. org average.

### 5.2 Findings queue: "Is the AI right on this call?"
1. A table of audited calls with search (`/` shortcut), severity chips, QA status and category filters, and sortable columns.
2. A call drawer with metadata, a transcript excerpt with the **offending sentence highlighted**, AI rationale citing the rule broken, and AI confidence.
3. Actions: **Agree** (`A`), **Override** (`O`), **Add to eval gold set**. Every override is automatically queued as a gold-set candidate.
4. **Confidence routing:** findings below 70% confidence are held for QA and never auto-sent to the employee.

### 5.3 Prompt eval lab: "Did this prompt change actually improve accuracy?"
1. A fixed, versioned **gold set** (420 QA-labelled calls, stratified by category and product). It's refreshed monthly from overrides, never edited mid-comparison.
2. Production vs. candidate comparison: macro F1, precision, recall, worst-category recall, per-category diff table, recall chart with a 70% floor, and a confusion matrix.
3. **Promotion gate.** All must pass:
   - Macro F1 improves on production
   - No category recall drops by more than 2 pts
   - Every category recall ≥ 70%
   - High-severity categories (placement claim, fee/EMI, consent) recall ≥ 80%
4. **Promote** is disabled until the gate passes. Promotion is logged with a 7-day one-click rollback.

> **Why the gate matters (shown in the prototype):** candidate v1.5 has the *best* overall F1 but drops "consent not recorded" recall from 85% to 79%. A headline metric would have shipped it. The gate blocks it.

### 5.4 Feedback delivery: "On time, without flooding inboxes"
1. Policy selector: **Instant**, **Daily digest**, **Hybrid** (critical instantly; everything else in one 6 PM digest), plus a per-employee daily message cap.
2. A live simulation over the selected period: messages per employee per day vs. the instant baseline, % within SLA, critical-feedback latency, and the most-loaded employees.
3. Default policy: **Hybrid, cap 3.** Digest-only is flagged as breaching the critical SLA.

## 6. Data and definitions

| Entity | Key fields |
|---|---|
| `call` | call_id, product, team, agent_id, started_at, ended_at, recording_status |
| `audit` | audit_id, call_id, prompt_version, completed_at, verdict (pass/minor/critical), category, confidence, rationale, evidence_span |
| `qa_review` | audit_id, reviewer_id, decision (agree/override), corrected_label, reviewed_at |
| `gold_item` | call_id, label, category, added_from (override/sample), set_version |
| `feedback_message` | message_id, agent_id, audit_ids[], channel, sent_at, policy |

- **Retrievable:** a recording exists and transcription succeeded.
- **Same-day:** `audit.completed_at − call.ended_at ≤ 24h`.
- **Human sample:** a uniform random 8% of completed audits per product per day, plus 100% of findings below 70% confidence.
- **Period deltas** compare against the immediately preceding period of equal length.

**Data team requests (owned by this role):** daily `audit` and `qa_review` extract into the warehouse; a recording-retrieval failure feed from telephony; a weekly gold-set snapshot.

## 7. Where humans stay in the loop
- **Quality Managers** confirm or override every low-confidence finding and an 8% random sample of the rest.
- **QA overrides feed the gold set**, so the AI is evaluated against human judgement, not against itself.
- **Program owner** approves every prompt promotion. The gate informs the decision; it doesn't replace it.
- **No automated consequences:** findings inform coaching, and people decide on any action.

## 8. Acceptance criteria
1. With 30D selected, every KPI compares against the previous 30 days and recalculates within 300 ms when product or range changes.
2. Clicking a category bar on Overview opens the Findings queue filtered to exactly that category.
3. A finding with confidence < 70% shows "Held until QA confirms" and appears in no employee message until reviewed.
4. Pressing `A` or `O` with the drawer open updates the call's QA status, closes the drawer, and decrements the open-queue count.
5. The Promote button stays disabled while any gate check fails, and its label names how many checks are failing.
6. After a promotion, "In production" shows the new version and the same candidate can't be promoted again.
7. Switching feedback policy updates all four delivery KPIs and both charts. Digest-only shows the critical-SLA breach.
8. Every status color is paired with an icon and text label. Every chart has a hover tooltip with exact values.

## 9. Top risks and how we'd catch them

| Risk | Signal that catches it | Response |
|---|---|---|
| **Gold set goes stale** (new mis-selling patterns aren't represented) | Rising QA override rate in production while eval scores look flat | Monthly refresh from overrides; per-category minimum sample sizes |
| **QA review queue backs up**, so held findings never reach employees | Queue age > 48h; low-confidence volume trending up | Auto-alert; temporary sample-rate reduction; confidence-threshold review |
| **Digest fatigue** (employees ignore even batched feedback) | Digest open rate; repeat findings for the same agent and category | Coach-led follow-ups for repeat critical findings |

## 10. Rollout
1. **Week 1–2:** pipeline instrumentation and definitions agreed with the data team; Overview live for one product.
2. **Week 3–4:** Findings queue with confidence routing; Quality Manager training and a written SOP.
3. **Week 5–6:** gold set v1 (420 calls) labelled; eval gate required for all prompt changes.
4. **Week 7–8:** Hybrid feedback policy across all products; handover doc so the operation runs without the builder.

## 11. Open questions
- Should the critical-feedback SLA differ by product (e.g. Junior programs, where the decision-maker is the parent)?
- Who owns gold-set labelling disputes when two Quality Managers disagree?
- Is 8% the right human-sample rate per product, or should it scale with each product's override rate?
