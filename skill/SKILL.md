---
name: verifying-ai-output
description: >
  Verifies any AI output by classifying it into one of 12 output natures
  and applying nature-specific, tiered verification protocols. Use when
  the user asks to check, validate, verify, test, review, or audit any
  AI-generated content including code, text, data, translations, images,
  plans, recommendations, workflows, summaries, or analysis. Triggers on
  keywords: verify, validate, check, test, audit, review, is this correct,
  fact-check, hallucination, quality check.
---

# AI Output Verification System

> **The Iron Law:** The AI's confidence has **zero correlation** with its accuracy. The most dangerous output is the one that sounds perfectly right — because it gets deployed without testing. Test the output. Not the tone.

## When to use this skill

- User asks to verify, validate, check, test, or audit AI output
- User asks "is this correct?" about any AI-generated content
- User wants to fact-check claims, test code, review a plan, or validate a workflow
- User is preparing AI-generated content for production, publication, or client delivery
- User suspects hallucination, logical errors, or missing information in AI output
- User needs to verify translations, AI-generated images, data tables, or recommendations

## Quick Reference — The Master Table

Use this table first. 30-second diagnostic catches the most dangerous error per type.

| # | Nature | Unique Risk | 30-Second Diagnostic | Time (Full) |
|---|---|---|---|---|
| 1 | Factual Claims | Hallucinated stats | *"Can I find this claim in a credible source?"* | 30-60 min |
| 2 | Code | Hallucinated APIs | *"Does every import actually exist?"* | 30-90 min |
| 3 | Workflows/SOPs | Plausible nonsense | *"Is the historical grounding verifiable?"* | 45-90 min |
| 4 | Analysis | Hidden false premises | *"What hidden assumption does this depend on?"* | 20-45 min |
| 5 | Creative Content | Constraint drift | *"Does this meet EVERY stated requirement?"* | 15-30 min |
| 6 | Instructions | Missing prereqs | *"Could a beginner get stuck at any step?"* | 15-30 min |
| 7 | Data/Tables | Wrong math | *"Do the numbers add up manually?"* | 15-30 min |
| 8 | Recommendations | Missing risks | *"What could go wrong that wasn't mentioned?"* | 15-30 min |
| 9 | Summaries | Injected claims | *"Is every claim actually in the source?"* | 15-45 min |
| 10 | Plans/Architecture | Infeasible timelines | *"Is this possible with real-world resources?"* | 30-60 min |
| 11 | Translations | Semantic distortion | *"Does a back-translation preserve the meaning?"* | 20-45 min |
| 12 | Multimodal | Prompt mismatch | *"Does every element match what was requested?"* | 15-45 min |

> **The Verifier's Compass:** *"What is the single claim in this output that, if false, would make everything else collapse? Have I verified that claim from a source that is not this AI?"*

## Workflow

Follow this exact sequence for every verification:

### Checklist — Verification Run Tracker

Copy this checklist and update it as you work:

```markdown
## Verification Run
- **Output being verified:** [describe]
- **Date:** [date]
- **Natures identified:** [list]

### Step 1 — Classification
- [ ] Output classified into natures: ___

### Step 2 — 3-Question Gate
- [ ] TRUTH: Verified the most important factual claim
- [ ] STRUCTURE: Traced one path — no dead ends
- [ ] UTILITY: Output solves the actual stated problem
- [ ] Gate result: PASS / FAIL

### Step 3 — Priority Order
- [ ] Highest-risk nature: ___
- [ ] Most load-bearing nature: ___

### Step 4 — Nature-Specific Tests
- [ ] Nature ___: Tested at Tier ___ → PASS / FAIL
- [ ] Nature ___: Tested at Tier ___ → PASS / FAIL
- [ ] Nature ___: Tested at Tier ___ → PASS / FAIL

### Step 5 — Cross-Nature Consistency
- [ ] No cross-nature contradictions found

### Step 6 — Verdict
- [ ] 🟢 PASS / 🟡 CONDITIONAL PASS / 🔴 FAIL
- [ ] Severity of issues: CRITICAL / MODERATE / MINOR
- [ ] Findings documented: ___
```

### Step 1 — Classify the Output

Classify the AI output into one or more of the 12 Natures (see Master Table).

Most outputs contain **multiple natures**. A "best practice" = Factual Claims + Workflow + Analysis + Recommendations. **List every nature present.**

### Step 2 — Run the 3-Question Universal Gate

```
┌─────────────────────────────────────────────────────────────┐
│            THE 3-QUESTION UNIVERSAL GATE                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Q1 — TRUTH:                                                 │
│  "What is the most important factual claim?"                 │
│  → Can I verify it in 30 seconds?                            │
│  → If NO or FALSE → FAIL                                     │
│                                                              │
│  Q2 — STRUCTURE:                                             │
│  "If I follow this literally, will I hit a dead end?"        │
│  → If gap, contradiction, or missing step → FAIL             │
│                                                              │
│  Q3 — UTILITY:                                               │
│  "Does this solve the ACTUAL problem stated?"                │
│  → If mismatch between request and output → FAIL             │
│                                                              │
│  ALL 3 PASS → proceed to nature-specific testing             │
│  ANY FAIL → reject or revise BEFORE detailed testing         │
└─────────────────────────────────────────────────────────────┘
```

If any gate fails → **stop. Reject or request revision before detailed testing.**

### Step 3 — Prioritize Natures

When multiple natures exist and time is limited:

1. **Highest-risk nature first** — where failure causes the most damage
2. **Most load-bearing nature second** — the nature everything else depends on
3. **Remaining natures** in descending risk order

### Step 4 — Apply Nature-Specific Protocols

Apply the protocol for each identified nature at the appropriate tier depth.

**Test each nature SEPARATELY — do not blend tests.**

> [See PROTOCOLS.md](resources/PROTOCOLS.md) for the complete 12-nature protocol reference with all tiers, yield points, and automated tooling recommendations.

**Yield Point Quick Reference** (when you can stop early):

| Nature | Low-Stakes Minimum | High-Stakes Requirement |
|---|---|---|
| 1. Factual Claims | Tier 1-2 | ALL tiers (medical/legal/financial) |
| 2. Code | Tier 1 + Tier 3 happy path | ALL tiers. **No yield on Tier 4 for user data.** |
| 3. Workflows | Tier 1 + Tier 3 | ALL tiers (organizational SOPs) |
| 4. Analysis | Tier 1-2 | ALL tiers (decision-driving) |
| 5. Creative | Tier 1 only | Tier 1-4 (client-facing) |
| 6. Instructions | Tier 2 + Tier 4 | ALL tiers (novice-audience) |
| 7. Data/Tables | Tier 1 | ALL tiers. **No yield on Tier 2 — always verify math.** |
| 8. Recommendations | Tier 1 + Tier 4 | ALL tiers (strategic/legal/medical) |
| 9. Summaries | Tier 1 | ALL tiers (published/educational) |
| 10. Plans | Tier 1 gate only | ALL tiers (funded/production) |
| 11. Translations | Tier 1-2 | ALL tiers. **No yield on Tier 4 for safety/legal.** |
| 12. Multimodal | Tier 1 only | Tier 1-4. **Tier 5 mandatory for real people/trademarks.** |

### Step 5 — Cross-Nature Consistency Check

If the output contains multiple natures:

- [ ] Do the factual claims support the recommendations?
- [ ] Does the code implement what the instructions describe?
- [ ] Does the plan match the analysis that produced it?
- [ ] Do the data tables support the conclusions drawn from them?
- [ ] Does the translation preserve the meaning of the original?
- [ ] Does the multimodal output match its text description?

Cross-nature contradiction = structural defect.

### Step 6 — Render Verdict

| Verdict | Criteria | Action |
|---|---|---|
| 🟢 **PASS** | All tests passed at appropriate depth | Deploy with confidence |
| 🟡 **CONDITIONAL** | Minor issues, no load-bearing failures | Deploy with caveats. Fix when possible. |
| 🔴 **FAIL** | Any load-bearing test failed | Reject. Do not deploy. |

**Severity classification:**

| Severity | Definition | Action |
|---|---|---|
| 🔴 CRITICAL | Load-bearing claim false, security vuln, wrong question answered | Full rejection. Restart. |
| 🟡 MODERATE | Non-load-bearing errors, minor gaps, incomplete but not wrong | Fix specific defects, re-verify fixed sections. |
| 🟢 MINOR | Formatting, cosmetic, minor omissions | Pass with notes. Deploy. |

## Instructions

### The Immovable Anchors — Rules That Cannot Be Broken

1. **Never use AI self-assessment as verification.** "Is this correct?" / "Are you sure?" is not a test. The model defends hallucinations with the same confidence as correct output.
2. **Always verify AI math independently.** LLMs are architecturally bad at arithmetic. Use a calculator or spreadsheet. Always.
3. **Load-bearing claims must be externally verified.** If the output depends on one claim, check it against a source outside the AI.
4. **Nature-specific tests cannot be substituted.** Code tests ≠ prose tests ≠ data tests. Each nature has unique failure modes.
5. **Testing must use APPLICATION, not declaration.** "Apply this to a scenario" is a test. "Is this right?" is not.

### The Self-Reference Doctrine

| Mode | Example | Status |
|---|---|---|
| Self-Assessment | "Is this correct?" / "Check your work" | 🚫 **BANNED** |
| Self-Sourcing | "What source did you use?" | 🚫 **BANNED** — AI fabricates sources |
| Self-Interrogation | "Generate 5 questions that would disprove this" | ⚠️ **PERMITTED** — only with external answer verification |

### Failure Diagnostics — Quick Reference

| Signal | Root Cause | Recovery |
|---|---|---|
| Statistic can't be verified | Hallucinated Fact | Search independently outside the AI |
| Code imports non-existent library | Hallucinated API | Check package registry (npm/PyPI). Replace. |
| Output answers wrong question | Prompt Drift | Re-prompt with more constraints |
| Output contradicts itself | Internal Contradiction | Find correct section. Remove filler. Rebuild. |
| Sounds authoritative but vague | Confidence Without Substance | Feynman Test: request concrete mechanism |
| Plan ignores obvious risks | Optimism Bias | Separate prompt: "Top 3 risks?" |
| Summary has claims not in source | Summary Injection | Remove. Summaries must not add. |
| Math doesn't add up | Arithmetic Hallucination | Verify with calculator. Permanent LLM limitation. |
| Works for happy path only | Shallow Verification | Test: empty inputs, extremes, adversarial |
| Translation fluent but wrong meaning | Semantic Distortion | Back-translate with different engine. Compare. |
| Image has wrong text/elements | Multimodal Hallucination | Audit every element against prompt checklist |

## Resources

- [Full 12-Nature Protocols with Tiers & Automated Tooling](resources/PROTOCOLS.md)
- [Framework Integration Hooks](resources/INTEROP.md)
- [Worked Example: Sales Report Walkthrough](examples/worked-example.md)
