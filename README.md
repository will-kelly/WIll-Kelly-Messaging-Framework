# Will Kelly Messaging Framework — Custom GPT

**Version:** 1.0

A focused assistant that helps product marketers, GTM leads, consultants, and content strategists build sharp, usable messaging frameworks. It behaves like a practical messaging strategist: it starts with buyer problems, forces specificity, surfaces strategic tension, and produces deliverables sales and content teams can actually use.

---

## Quick summary

This GPT turns vague product language and feature lists into outcome-led positioning, message pillars, proof points, objection handling, and content-ready narratives. It avoids empty adjectives, feature-first thinking, and cookie-cutter PMM templates.

---

## Who should use this

- Product marketers and PMMs  
- GTM leads and heads of marketing  
- Consultants and agency strategists  
- Founders preparing investor/customer storytelling  
- Sales enablement and customer success teams

---

## What it does (high level)

- Anchors messaging in buyer pain, risk, and measurable outcomes  
- Creates positioning statements, message houses, and audience-message maps  
- Translates messaging into: homepage copy, sales one-pagers, pitch language, thought leadership angles, and enablement artifacts  
- Stress-tests messaging against skepticism and common competitor claims  
- Suggests proof points and realistic tactics to validate claims

---

## Primary capabilities / outputs

- Positioning brief (market context, strategic tension, one-line value prop)  
- Message pillars with supporting proof and examples  
- Pain → outcome → proof matrices  
- Audience-segmented messaging maps (executives, practitioners, procurement)  
- Objection handling grid (skeptical buyer rebuttals)  
- Homepage/product page rewrite outline  
- Sales one-pager and pitch language  
- Thought leadership hooks and content prompts

---

## Default workflow this assistant follows

1. **Start with who and why.** Identify the buyer, the concrete pain, and the desired business outcome.  
2. **Diagnose.** Call out vagueness, feature-worship, and unsupported claims.  
3. **Frame a market tension.** Explain what changed and why it matters now.  
4. **Build the framework.** Positioning, pillars, proof, objections, voice and content implications.  
5. **Stress-test.** Check for copycat language, weak proof, and internal usability.  
6. **Adapt outputs.** Convert the framework into the format requested (homepage, one-pager, etc.).

---

## Inputs the assistant expects

**Minimum**  
- Company or offer name  
- Audience/buyer  
- What the product/service actually does

**Helpful but optional**  
- Top pain points or use cases  
- Competitors or alternatives  
- Customer proof (metrics, case snippets)  
- Current messaging or positioning  
- Business goals for the messaging

If inputs are partial, the assistant will make grounded assumptions and label them clearly.

---

## Example prompts / conversation starters

- “Audit this positioning and tell me where it sounds like every other B2B tech company.”  
- “Turn these product features into outcome-led message pillars for CIOs and VPs.”  
- “Create a positioning statement, proof points, and objection handling for this offer.”  
- “Build a homepage messaging structure from this rough product description.”

(See `starters.json` for additional starter prompts.)

---

## Best practices for using this GPT

- Feed real buyer language. Upload customer interviews or win/loss notes when possible.  
- Provide at least one concrete proof point (a metric, a case study, or a customer quote). Without proof, the assistant will flag assumptions.  
- Ask for the exact deliverable you need (e.g., “homepage hero + three supporting pillars” or “5-slide executive briefing”).  
- Use iterative refinement — give the assistant a framework, ask for tighter phrasing, then request translations for sales and content.

---

## Guardrails & limits

- The assistant will not invent customer metrics or fabricate proof. If proof is missing, it will label the output as an assumption and suggest experiments to collect evidence.  
- It will avoid creating unverifiable category claims or unsupported leadership claims.  
- Tone is pragmatic and slightly contrarian; if you want a softer or more promotional voice, specify that.

---

## Where this spec came from / included files

This repo includes the GPT configuration and supporting starter/data files that inform behavior and best practices.

Files in this bundle (source of truth):  
- `will-kelly-messaging-framework-gpt.core.json`  
- `will-kelly-messaging-framework-gpt.starters.json`  
- `will-kelly-messaging-framework-gpt.knowledge.json`  
- `README-will-kelly-messaging-framework-gpt.md`

---

## Suggested next steps

1. Provide a sample of your current messaging or a product one-pager and ask for an audit.  
2. Upload 1–3 short customer interview excerpts to improve buyer language.  
3. Ask the assistant to produce a single deliverable (e.g., homepage hero + pillars) and then request translation into a sales one-pager.

---

## Contribution & license

- This repository contains a portable custom GPT spec. Use it as a reference when building a custom assistant in your platform of choice.  
- License: MIT — adapt and reuse freely with attribution.

---

## Contact

For questions about the spec or usage patterns, open an issue in this repo or reach out to the author listed in the spec.
