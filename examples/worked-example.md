# Worked Example: Why Nature-Specific Testing Exists

> This example demonstrates a real failure pattern where the 3-Question Universal Gate **passes** but a nature-specific test catches a hidden defect.

---

## The Scenario

You ask an AI to generate a quarterly sales report table with analysis.

## The AI Output

> **Q1-Q4 Regional Sales Performance**
>
> | Region | Q1 | Q2 | Q3 | Q4 | Total |
> |---|---|---|---|---|---|
> | North | $142K | $158K | $167K | $189K | $656K |
> | South | $98K | $112K | $134K | $151K | $495K |
> | East | $203K | $195K | $211K | $228K | $837K |
> | West | $176K | $182K | $169K | $194K | $721K |
> | **Grand Total** | | | | | **$2,709K** |
>
> *Analysis: The East region led all quarters with consistent growth of 4-8% QoQ. The company saw overall annual revenue of $2,709K, representing strong performance across all regions.*

## Step 1: Classification

This output contains **two natures:**
- Nature 7: Data/Tables (the sales table)
- Nature 4: Analysis/Reasoning (the narrative analysis)

## Step 2: 3-Question Gate

- **TRUTH:** "Is East really the leader?" → Highest totals in table. ✅ PASS
- **STRUCTURE:** "Any dead ends?" → Table complete, analysis follows data. ✅ PASS
- **UTILITY:** "Does this answer the question?" → Asked for report + analysis, got both. ✅ PASS

**Gate passes. Output looks correct.**

## Step 3: Nature-Specific Tests Catch the Defect

### Nature 7, Tier 2 — Arithmetic Verification

- North: $142 + $158 + $167 + $189 = $656 ✅
- South: $98 + $112 + $134 + $151 = $495 ✅
- East: $203 + $195 + $211 + $228 = $837 ✅
- West: $176 + $182 + $169 + $194 = $721 ✅
- Grand Total: $656 + $495 + $837 + $721 = $2,709 ✅

Math checks out.

### Nature 4, Tier 1 — Premise Extraction

**Premise [STATED]:** "consistent growth of 4-8% QoQ"

Verification:
- Q1→Q2: ($195 - $203) / $203 = **-3.9%** ← 🔴 **THIS IS A DECLINE, NOT GROWTH**
- Q2→Q3: ($211 - $195) / $195 = +8.2% ✅
- Q3→Q4: ($228 - $211) / $211 = +8.1% ✅

## The Defect

The AI stated "consistent growth of 4-8% QoQ" but East **declined** in Q2. The analysis contradicts its own data. The AI generated a plausible narrative that doesn't match its own numbers.

## Why the Gate Missed It

- **Truth Gate** checks the most important claim (East leads — true), not supporting claims
- **Structure Gate** checks for dead ends, not mathematical accuracy
- Only **Nature 7 Tier 2** (arithmetic) + **Nature 4 Tier 1** (premise extraction) caught the false narrative

## The Lesson

**General verification catches general failures. Nature-specific verification catches the failures unique to each output type.**

This is why Anchor #4 exists: *"Nature-specific tests cannot be substituted."*
