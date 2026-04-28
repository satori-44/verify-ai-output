# Failure Diagnostics — Quick Reference

> Common AI output failure patterns with their root causes and recovery actions.

---

## The Diagnostic Table

| Signal | Root Cause | Recovery |
|---|---|---|
| Key statistic can't be verified | Hallucinated Fact | Search independently outside the AI. If no source exists, the fact is fabricated. |
| Code imports non-existent library | Hallucinated API | Check package registry (npm/PyPI/crates.io). Replace with real equivalent. |
| Output answers the wrong question | Prompt Drift | Re-prompt with more constraints. Compare original request to output conclusion. |
| Output contradicts itself | Internal Contradiction | Find the correct section. Remove the filler. Rebuild the contradicting section. |
| Sounds authoritative but is vague | Confidence Without Substance | Apply Feynman Test: request concrete mechanism, specific numbers, or worked example. |
| Plan ignores obvious risks | Optimism Bias | Separate prompt: "Top 3 risks?" Forces the model to consider failure scenarios. |
| Summary has claims not in source | Summary Injection | Remove any unsourced claim, even if independently true. Summaries must not add. |
| Math doesn't add up | Arithmetic Hallucination | Verify with calculator. This is a permanent LLM limitation. |
| Works for happy path only | Shallow Verification | Test: empty inputs, extremes, adversarial inputs, boundary conditions. |
| Translation is fluent but wrong meaning | Semantic Distortion | Back-translate with a different engine. Compare to original. |
| Image has wrong text/elements | Multimodal Hallucination | Audit every element against prompt checklist. AI image text is wrong more often than right. |

---

## The Verifier's Compass

When overwhelmed by a large output, use this single question to find the critical test:

> *"What is the single claim in this output that, if false, would make everything else collapse? Have I verified that claim from a source that is not this AI?"*

---

## Tier Depth Selection

| Context | Minimum Verification Depth |
|---|---|
| Internal brainstorming | 3-Question Gate only |
| Team documentation | Nature-specific Tier 1-2 |
| Client-facing deliverables | All tiers |
| Production code or data | All tiers + peer verification |
| Safety / legal / medical / financial | All tiers + expert verification |

---

*Living Reference — Iteration 1.0. Add new patterns as they're discovered.*
