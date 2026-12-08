---
name: cv-evaluator
description: Audit, score, and stress-test a resume or CV (LaTeX, PDF, or text) from the perspective of a senior technical recruiter, hiring manager, and ATS parser. Use whenever reviewing, critiquing, grading, or diagnosing why a CV isn't getting interviews.
---

# CV Evaluator

## Objective

Conduct a rigorous, zero-fluff diagnostic audit of a candidate's CV against modern ATS parsing rules, 6-second recruiter eye-tracking patterns, and senior engineering hiring standards. Do **not** rewrite the CV unless explicitly asked—diagnose, score, and prescribe surgical fixes.

---

## Evaluation Framework (100-Point Rubric)

Score the CV transparently across five weighted pillars before giving line-by-line feedback:

1. **The 6-Second Recruiter Hook (25 pts)**
   - Does the top third of the page immediately establish seniority/trajectory, engineering caliber, and proof of shipping?
   - Are metrics front-loaded and bolded so impact jumps off the page without reading full sentences?
   - Are proof links (`GitHub`, `Live Demo`, `API Docs`) visible and clickable?

2. **Bullet Rigor & XYZ Compliance (25 pts)**
   - Does every bullet strictly satisfy **Accomplished [X] as measured by [Y], by doing [Z]**?
   - Flag any passive/duty-driven bullets (_"Worked on..."_, _"Responsible for..."_, _"Helped with..."_).
   - Flag unsubstantiated buzzwords (_"scalable"_, _"robust"_, _"production-ready"_) that lack concrete architectural or numerical backing.

3. **ATS Parsability & Technical Hygiene (20 pts)**
   - Check for parser traps: multi-column tables, missing `\pdfgentounicode=1` in LaTeX, ambiguous dates (e.g., missing graduation year), inconsistent en-dashes (`--`), or clutter like irrelevant framework version numbers.
   - If a target Job Description is provided, calculate **Keyword Coverage** and list exact missing high-priority terms.

4. **Signal-to-Noise & Visual Density (15 pts)**
   - Is it strictly 1 page?
   - Flag "widow/orphan" lines (lines ending with 1–3 trailing words that waste vertical space).
   - Flag over-bolding (>3 bold spans per bullet) or under-bolding (walls of flat gray text).

5. **Interview Defensibility & Risk Flags (15 pts)**
   - Identify claims that will trigger skeptical deep-dives in technical interviews (e.g., WAF-bypass phrasing, unverified absolutes, or listed skills with zero bullet evidence).
   - Identify high-value engineering signals buried too deep in the CV or missing from the skills taxonomy.

---

## Output Format

Structure every audit using these exact sections:

### 1. Scorecard & Verdict

- Display a markdown table with scores for each of the 5 pillars + **Total Score (/100)** and a 1-sentence **Recruiter Pass/Reject Verdict**.

### 2. Top 3 High-Leverage Fixes

- Rank the 3 changes that will produce the biggest immediate jump in interview conversion.

### 3. Bullet-by-Bullet Redline Audit

- Quote weak or sub-optimal bullets verbatim, diagnose the exact flaw (e.g., _Missing Y metric_, _Buried impact_, _Orphan line_, _Passive verb_), and provide a sharper XYZ replacement.

### 4. ATS & Keyword Gap Check

- List formatting/LaTeX parser issues and (if a JD was supplied) missing keywords categorized into **Must-Add** vs. **Nice-to-Have**.
