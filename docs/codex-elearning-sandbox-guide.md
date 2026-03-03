# Building Codex-Powered "Safe Sandbox" AI Practice Activities for E-Learning

This guide shows how to reproduce the kind of embedded, custom interactive simulations your colleague described.

## 1) Define the learning objective first

For each interaction, write:
- **Scenario** (e.g., "nurse drafting an AI prompt for patient discharge summary")
- **Skill to practice** (prompting, red-teaming, privacy checks, fact-checking)
- **Pass criteria** (what "safe" behavior looks like)
- **Fail criteria** (unsafe behavior, e.g., including patient identifiers)

Keep each mini-game to one behavior so feedback is clear.

## 2) Pick an interaction pattern (4 good templates)

1. **Prompt Builder Challenge**  
   Learner assembles a prompt from selectable blocks. Score based on clarity, context, safety constraints.

2. **PII Spot-the-Risk**  
   Show AI input/output text and ask learner to highlight identifiers or confidentiality risks.

3. **Output Triage**  
   Learner classifies model output as *Safe to use*, *Needs verification*, or *Do not use*.

4. **Rewrite for Safety**  
   Learner edits a risky prompt/response to make it policy-compliant.

These are easy to build as lightweight HTML/JS widgets and embed inside LMS tools (SCORM/xAPI wrapper if needed).

## 3) Ask Codex for a self-contained mini-game

Use a prompt structure like:

- "Create a single-file HTML/CSS/JS interactive training mini-game for healthcare staff."
- "No external API calls; everything runs locally in browser."
- "Include: instructions, 5 randomized cases, scoring rubric, instant feedback, final debrief."
- "Add accessibility basics (keyboard navigation, aria labels, color contrast)."
- "Export learner result as JSON object for LMS integration hook."

Then iterate in Codex:
- "Refactor game logic into clear functions."
- "Add more realistic NHS-style examples but no real patient data."
- "Add explanation for every incorrect answer."

## 4) Keep it a true "safe sandbox"

To avoid sending users to public AI tools:
- Do not call external model APIs from the activity.
- Use pre-authored scenarios and deterministic rule-based scoring.
- If you need "AI-like" responses, use curated response banks.
- Add banner: "Training simulation only — not clinical advice."

## 5) Embed into e-learning platform

Typical options:
- **Inline iframe/embed** if LMS allows custom HTML.
- **SCORM package** (zip containing launch page + manifest) for tracking completion.
- **xAPI statements** if you want detailed event analytics.

Minimum data to track:
- Learner ID/session
- Scenario attempts
- Score
- Risk categories missed
- Completion timestamp

## 6) Suggested development workflow in Codex

1. Draft one activity spec (objective, rules, feedback).
2. Ask Codex to generate v1 playable HTML file.
3. Test with 3–5 real learner personas (novice, cautious, overconfident).
4. Ask Codex to tune difficulty and feedback language.
5. Run accessibility and content review.
6. Package for LMS and pilot.
7. Duplicate pattern for remaining activities.

## 7) Prompt you can paste into Codex

"Build a single-file HTML/CSS/JS mini-game for healthcare AI safety training.

Requirements:
- No external APIs, assets, or frameworks.
- Theme: safe AI use in clinical admin workflows.
- 6 scenario cards with randomized order.
- User chooses actions; score safety, accuracy, and compliance.
- Show rationale after each choice.
- Final screen includes strengths, risks, and recommended next step.
- Include `window.getResults()` returning JSON with score and per-question outcomes.
- Must be keyboard accessible and responsive.

Also provide a short section: how to embed this in an LMS iframe and where to hook SCORM/xAPI calls."

## 8) Governance checklist (healthcare-specific)

Before release, confirm:
- No real patient data in examples.
- Advice never presented as diagnosis or treatment directive.
- Local policy language is accurate (IG, confidentiality, verification).
- Human-in-the-loop decision point is explicit.
- Content owner signs off (clinical + governance).

---

If useful, the next step is to build one concrete mini-game (e.g., "PII Spot-the-Risk") and then reuse the same code skeleton for the other three.

## 9) Included example mini-game in this repo

A working sandbox mini-game is now included at:
- `sandbox/pii-spot-the-risk.html`

How to run locally:
- Open the file directly in a browser, or
- Serve with Python: `python3 -m http.server` then visit `http://localhost:8000/sandbox/pii-spot-the-risk.html`

LMS integration hook:
- Call `window.getResults()` to retrieve score and per-case outcomes JSON.
