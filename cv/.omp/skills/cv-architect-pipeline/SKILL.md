---
name: cv-architect-pipeline
description: Orchestrate an automated build-and-audit CV pipeline by delegating drafting/compilation to the cv-writer subagent and rubric auditing to the cv-critic subagent until the CV scores 92+ on 1 page. Use whenever the user wants to tailor, overhaul, or optimize their CV.
---

# CV Architect Pipeline

## Objective

Run a closed-loop adversarial refinement cycle using the `cv-writer` and `cv-critic` subagents until `cv.tex` compiles to **1 page** and scores **>= 92/100**.

## Orchestration Loop (Max 3 Iterations)

1. **Gather Inputs**
   - Identify the target CV path (default: `cv.tex`) and any target Job Description or project references provided by the user.

2. **Draft & Compile Pass (`cv-writer` subagent)**
   - Spawn the **`cv-writer`** subagent via the `task` tool with the target CV path, job description, and (on iterations 2–3) the exact redlines from `cv-critic`.
   - Wait for `cv-writer` to edit `cv.tex`, verify the 1-page `cv.pdf` build, and return its changelog.

3. **Unbiased Audit Pass (`cv-critic` subagent)**
   - Spawn the **`cv-critic`** subagent via the `task` tool in a fresh isolated context to inspect `cv.tex` and `cv.pdf` and return the 100-point rubric scorecard and redline fixes.

4. **Convergence Gate**
   - **Pass (`>= 92/100` and 1 page confirmed):** Exit the loop and proceed to Step 5.
   - **Iterate (`< 92/100` and loop < 3):** Feed `cv-critic`'s Top 3 Fixes and Bullet-by-Bullet Redline Audit back into Step 2 (`cv-writer`).

5. **Final Deliverable**
   - Present the **Score Progression** (Initial vs. Final `/100`), confirm the **1-page `cv.pdf` output**, and summarize the key improvements made across iterations.
