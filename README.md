# Sentinel QA: AI Call-Audit Operations Console

An interactive prototype and product spec for running **AI-assisted compliance audits** of pre-enrolment sales calls at scale. It covers coverage, accuracy, review and feedback delivery.

**▶ Live demo:** https://auditops-console.vercel.app *(replace with your Vercel URL)*
**📄 Spec:** [SPEC.md](./SPEC.md): problem, metrics with exact definitions, requirements, data model, acceptance criteria, risks, rollout

> Concept prototype by **Sri Pardhiv Uppalury**. The company, data and figures are synthetic.

## What it does

| Module | Question it answers | Try this |
|---|---|---|
| **Overview** | Are we auditing every retrievable call, the same day? | Hover the throughput chart; spot the vendor-outage dip; click a findings bar |
| **Findings queue** | Is the AI right on this call? | Press `/` to search, open a call, press `A` to agree or `O` to override |
| **Prompt eval lab** | Did this prompt change actually improve accuracy? | Pick candidate **v1.5**: best F1, but the gate blocks it for a consent-recall drop. Then promote **v1.4** |
| **Feedback delivery** | Are employees getting feedback on time without inbox floods? | Switch Instant → Digest → Hybrid and move the daily cap |

Also try the product and date-range filters (every number recalculates) and the ◐ dark-mode toggle.

## Design decisions
- **Hold, don't guess:** findings below 70% AI confidence are never auto-sent; a Quality Manager confirms first.
- **Human overrides become the test set:** every QA override can be added to the gold set, so prompts are measured against human judgement.
- **A gate, not a headline number:** a prompt can't ship if any high-severity category gets worse, even when overall F1 improves.
- **Accessible by default:** status is always icon plus label, never color alone; colorblind-safe palette; hover tooltips with exact values; light and dark themes.

## Tech
A single self-contained `index.html` (HTML, CSS, vanilla JavaScript) with hand-built SVG charts. No dependencies, no build step, no backend. Synthetic data is generated deterministically in the browser.

```bash
# run locally
open index.html        # or: npx serve .
```

## Author
**Sri Pardhiv Uppalury** · Product Manager · [LinkedIn](https://www.linkedin.com/in/u-sri-pardhiv) · [GitHub](https://github.com/0xsri)
