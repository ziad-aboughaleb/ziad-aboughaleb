---
name: cv-builder
description: Draft, rewrite, and tailor ATS-optimized, recruiter-hooking single-page technical resumes and CVs (LaTeX or Markdown) using Google's XYZ formula and high-impact quantification. Use whenever building, tailoring, or rewriting a resume, CV, or experience/project bullets for a job application.
---

# CV Builder

## Objective

Engineer a single-page, ATS-parseable, high-signal technical resume tailored to the target role that hooks technical recruiters within a 6-second scan while maintaining 100% factual alignment with the candidate's real work.

---

## Non-Negotiable Architecture Rules

1. **Format & ATS Parsability**
   - **Page Budget:** Strictly **1 page** (for <10 years of experience).
   - **Layout:** Single-column only. Never use multi-column tables, sidebars, icons, skill bars, or graphics.
   - **LaTeX Standards (when outputting `.tex`):**
     - Include `\input{glyphtounicode}` and `\pdfgentounicode=1` so ligatures, dashes, and numbers extract cleanly into ATS databases.
     - Use standard margins (`0.5"–0.65"`) and `10–11pt` body font.
     - Never leak raw math delimiters (e.g., `$96/100$`) into plain text.
   - **Section Order:**
     - _Student / Early-Career (<2 yrs):_ `Header` → `Education` → `Experience` → `Projects` → `Technical Skills`
     - _Mid / Senior (2+ yrs):_ `Header` → `Experience` → `Technical Skills` → `Projects` → `Education`

2. **Header & Metadata Hygiene**
   - Include only: **Full Name**, **City, Country**, **Phone**, **Email**, **LinkedIn**, **GitHub** (and **Portfolio** only if explicitly requested).
   - Omit photos, age, nationality, marital status, full street address, and generic summary/objective paragraphs.
   - **Education Dates:** Always include an explicit graduation month/year (e.g., `2023 -- Expected Oct 2028`) so ATS parsers classify academic standing accurately.
   - **Version Numbers:** Omit library/framework version numbers (write `React`, `Next.js`, `Tailwind CSS`—never `React 19`, `Next.js 16`, or `Tailwind CSS v4`) unless a job description explicitly mandates a specific version.

3. **Bullet Engineering (Strict XYZ Formula)**
   - Every single bullet under `Experience` and `Projects` **MUST** follow Google's XYZ structure:
     > **"Accomplished [X] as measured by [Y], by doing [Z]."**
   - **Front-Load the Hook:** Place the most compelling outcome and bolded metric (`\textbf{...}`) in the first 8–12 words so a skimming recruiter sees impact before implementation.
   - **Bold Strategic Anchors:** Bold key metrics and core technologies (max 2–3 bold spans per bullet so bolding guides the eye rather than creating visual noise).
   - **Verb Diversity:** Start every bullet with a sharp, past-tense engineering verb (_Engineered, Architected, Automated, Accelerated, Reduced, Secured, Centralized, Rendered_). Never repeat the same starting verb within a section.
   - **Metric Dominance:** Quantify scale, speed, volume, team size, endpoints, daily throughput, or time saved on every bullet where supported by facts. Never strip valid metrics.

4. **JD Tailoring & Keyword Mirroring**
   - When a job description is provided:
     1. Extract the top 8–12 required technologies, system patterns, and domain keywords.
     2. Mirror the JD's exact phrasing naturally inside bullets and `Technical Skills`.
     3. Reorder bullets and projects so the highest-relevance work sits at the top of each section.

5. **Visual Density & Line Hygiene**
   - Eliminate "widow/orphan" lines (bullets wrapping onto an extra line for just 1–3 words). Tighten phrasing so bullets land cleanly at 1.5 to 2 full lines.
   - Attach clickable, explicitly labeled proof links (`GitHub`, `Live Demo`, `API Docs`) to every project/experience subheading.

---

## Execution Output

1. Output the complete, ready-to-compile/copy CV (`.tex` or Markdown).
2. Follow with a concise **Changelog** highlighting the keywords targeted, XYZ structural upgrades, and line-wrap/ATS fixes applied.
