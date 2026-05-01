# CONTRIBUTING TO SIGNAL OVER NOISE
### *A Protocol for Curators, Not Just Contributors*

---

## THE AXIOM OF NECESSITY

Before submitting anything to this repository, apply one test:

> *"Does this addition reduce noise, or does it add to it?"*

If you cannot answer that question in one sentence, the addition is not ready.

This repository is a Living System. Living systems grow by selection, not accumulation. Every Pull Request is an evolutionary pressure. Only adaptations that strengthen the core survive.

---

## WHAT THIS REPOSITORY IS

A structured wisdom repository based on systems thinking principles derived from John Gall's *Systemantics*, reinterpreted for the complexity landscape of 2026. Maintained by human curators. Stress-tested by cognitive simulation. Available in English and Bahasa Indonesia.

**It is NOT:**
- A discussion forum
- A blog
- A place for personal frameworks that have not been tested against the Laws in the Appendix

---

## CURATOR TIERS

### Tier 1 — Translators
Translate existing chapters into other languages while preserving:
- All Law names (do not translate axiom names — transliterate or keep original)
- All analogy structures (the bread maker stays a bread maker)
- The voice: Feynman clarity + Gall precision. No academic inflation.

**Submit to:** `translations/<language-code>/<chapter>.md`

### Tier 2 — Annotators
Add real-world case studies that illustrate an existing Law, in this format:

```
**CASE:** [Title]
**LAW:** [The specific Gall Law being illustrated]
**SYSTEM:** [What the system was supposed to do]
**FAILURE MODE:** [What it actually did]
**SIGNAL:** [The one thing a reader should take from this]
```

**Submit to:** `cases/<law-slug>/<case-slug>.md`
**Maximum:** 400 words per case. No exceptions.

### Tier 3 — Auditors
Run a new MBTI stress-test on a revised chapter or new translation. Follow the format in `audits/AUDIT-LOG-v2.md` exactly. Scores must be justified with specific line references, not impressions.

**Submit to:** `audits/<YYYY-MM>-<your-handle>.md`

---

## WHAT WILL BE REJECTED

Additions that increase word count without increasing insight density.

Rewrites of existing axioms. The axioms are load-bearing — see Chapter 10. They do not change by vote. They change by evidence (see Disagreement Protocol below).

New chapters without a corresponding MBTI audit score of 7.5 or above.

Any content containing these phrases — they are the verbal equivalent of the Administrative Fallacy and will be closed without comment:
- *"In today's rapidly evolving landscape..."*
- *"It is important to note that..."*
- *"As we navigate the complexities of..."*
- *"In conclusion, it is clear that..."*

---

## THE PULL REQUEST PROTOCOL

1. Fork the repository.
2. Create a branch named: `tier-[1/2/3]/[what-you-are-adding]`
   - Example: `tier-2/case-law-of-growth-slack-channels`
3. Submit your PR with a description following this format:
   > *"This adds [X], which reduces noise by [Y]."*
4. A curator will review within 14 days.
5. If a PR sits unreviewed for 30 days, it may be merged by any Tier 3 Auditor who scores it 8.0 or above.

---

## COMMIT MESSAGE CONVENTION

Reference the law or audit finding that motivated the change:

```
feat(ch-02): add complexity-vs-size distinction per INTP audit finding #2
fix(ch-06): tighten Le Chatelier feedback loop section
feat(appendix-b): add symptoms checklist per ESTJ/ISTJ audit request #3
refactor(conclusion): rewrite as rally cry per ESTP/INFJ audit finding #4
docs(translations): add German translation of Chapter 1
```

---

## THE DISAGREEMENT PROTOCOL

If you believe an existing axiom is wrong, do not open a PR. Open an Issue titled:

**`AXIOM CHALLENGE: [Law Name]`**

Provide:
1. The specific logical failure you have identified
2. A real-world counterexample
3. Your proposed revision

If three independent curators agree the challenge is valid, a revision process begins. Axioms do not change by opinion. They change by evidence — exactly as Gall's Law requires.

---

## ON TONE

The manuscript speaks to a reader who is intelligent, non-technical about management theory, and tired of being talked at. Every addition must maintain this standard.

Before submitting, read your contribution aloud. If it sounds like a consultant wrote it, rewrite it until it sounds like a friend who has seen this pattern before and wants to warn you.

---

## ON INSTITUTIONAL RISK

Some SJ readers may work in environments where unsanctioned solutions carry career risk. The manuscript acknowledges this in Chapter 10. Contributions that address power-neutral strategies for operating within constraining institutional environments are especially welcome — file them as Tier 2 case studies under `cases/loose-coupling/`.

---

## THE GOVERNANCE PRINCIPLE

*This repository is governed by its own Principle of Minimum Complexity.*

*If the governance is getting complicated, something has already gone wrong.*

---

*Last updated: May 2026*
*Maintained by: signal-over-noise curators*
