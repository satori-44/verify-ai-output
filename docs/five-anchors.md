# The 5 Immovable Anchors

These rules override all other instructions. They cannot be relaxed, worked around, or "adjusted for context." They are the foundation of every verification this system performs.

---

## Anchor 1: Never Use AI Self-Assessment as Verification

**Rule:** "Is this correct?" / "Are you sure?" / "Check your work" — these are NOT tests.

The AI model defends hallucinations with the same confidence as correct output. Self-assessment tests the model's persuasiveness, not its accuracy.

| Mode | Example | Status |
|---|---|---|
| Self-Assessment | "Is this correct?" / "Check your work" | 🚫 **BANNED** |
| Self-Sourcing | "What source did you use?" | 🚫 **BANNED** — AI fabricates sources |
| Self-Interrogation | "Generate 5 questions that would disprove this" | ⚠️ **PERMITTED** — only with external verification |

---

## Anchor 2: Always Verify AI Math Independently

**Rule:** LLMs are architecturally unreliable at arithmetic. This is not a bug that will be fixed — it's a property of the architecture.

Every sum, average, percentage, and computed value must be verified externally. Use a calculator, spreadsheet, or script. Trust nothing.

---

## Anchor 3: Load-Bearing Claims Must Be Externally Verified

**Rule:** If the entire output depends on one claim being true, that claim must be verified from a source outside the AI.

The "load-bearing claim" is the one that, if false, would make everything else collapse. Find it. Verify it. From a non-AI source.

---

## Anchor 4: Nature-Specific Tests Cannot Be Substituted

**Rule:** Code tests ≠ prose tests ≠ data tests ≠ translation tests. Each output nature has unique failure modes that require unique tests.

You cannot verify code by reading it for grammar. You cannot verify data by checking if it "looks right." You cannot verify a translation by checking if it's fluent (fluent and wrong is the most dangerous outcome).

---

## Anchor 5: Test by Application, Not Declaration

**Rule:** "Apply this to scenario X" is a test. "Is this right?" is not.

Verification means running the output against reality. Execute the code. Walk through the instructions. Calculate the math. Back-translate the text. The only valid test is one where the output must produce a specific, checkable result.

---

*These anchors are themselves a living document — but they change very slowly. The bar for modifying an Anchor is extremely high.*
