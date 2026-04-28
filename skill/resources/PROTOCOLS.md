# Nature-Specific Verification Protocols — Full Reference

> This file contains the complete 12-nature protocol library with all tiers, automated tooling, and yield points. Referenced from [SKILL.md](../SKILL.md).

---

## Nature 1: Factual Claims

> **Yield Point:** Low-stakes → Tier 1-2. Medical/legal/financial/safety → ALL tiers mandatory.

**Automated Tooling:**
- 🔧 Google Scholar / Semantic Scholar — verify cited papers
- 🔧 Wayback Machine — temporal accuracy of web claims
- 🔧 Wolfram Alpha — scientific/mathematical fact verification
- 🔧 Perplexity / search engine — quick source check

**TIER 1 — LOAD-BEARING CLAIM IDENTIFICATION**
- [ ] Identify every claim the output depends on (if false, output collapses)
- [ ] Mark each: `[VERIFIABLE]` or `[UNVERIFIABLE]`
- [ ] Flag unverifiable claims as assertions, not facts

**TIER 2 — SOURCE VERIFICATION**
- [ ] For each verifiable load-bearing claim: find it in a credible primary source
- [ ] If AI cites a source: does it exist? Does it say what AI claims?
- [ ] 🔴 RED FLAG: >20% of load-bearing claims unverifiable = hallucination problem

**TIER 3 — TEMPORAL ACCURACY**
- [ ] Are date-sensitive claims current?
- [ ] Has underlying reality changed since AI training data?

**TIER 4 — COMPOSITE TRUTH CHECK**
- [ ] Individual facts true BUT synthesis misleading?
- [ ] Correlation presented as causation?
- [ ] Cherry-picked evidence ignoring counterevidence?

---

## Nature 2: Code

> **Yield Point:** Prototype → Tier 1 + Tier 3 happy path. Production → ALL tiers. **No yield on Tier 4 for user-data code.**

**Automated Tooling:**
- 🔧 ESLint / Pylint / RuboCop — syntax/style linting
- 🔧 TypeScript / mypy — static type checking
- 🔧 npm registry / PyPI / crates.io — verify packages exist
- 🔧 Snyk / npm audit / pip-audit — vulnerability scan
- 🔧 Semgrep / Bandit — SAST security scanning
- 🔧 Docker / sandboxed REPL — safe execution

**TIER 1 — SYNTAX & EXISTENCE**
- [ ] Code parses without syntax errors
- [ ] ALL imports/packages actually exist
- [ ] ALL methods/functions exist in specified library version
- [ ] API endpoints are real and active
- [ ] 🔴 RED FLAG: Hallucinated import — most common AI code hallucination

**TIER 2 — LOGIC TRACE**
- [ ] Trace for typical input → correct output?
- [ ] Trace for edge case (empty, null, max) → graceful?
- [ ] Trace for invalid input → safe failure?

**TIER 3 — EXECUTION TEST**
- [ ] Run in sandbox: typical → expected?
- [ ] Edge case → graceful handling?
- [ ] Adversarial → no crash, no data loss?

**TIER 4 — SECURITY SCAN**
- [ ] No exposed secrets/credentials/API keys
- [ ] Input sanitization (SQLi, XSS, command injection)
- [ ] No deprecated/vulnerable dependencies
- [ ] Principle of least privilege followed

**TIER 5 — INTEGRATION CHECK**
- [ ] Matches existing patterns/conventions/architecture
- [ ] Doesn't break existing functionality
- [ ] Handles expected contract (inputs/outputs)

---

## Nature 3: Workflows / SOPs / Best Practices

> **Yield Point:** Personal → Tier 1 + Tier 3. Organizational/published → ALL tiers mandatory.

**Automated Tooling:**
- 🔧 Way of Water V2 structural checklist — verify Current 0-V completeness
- 🔧 CRAFT diagnostic protocols — apply domain-appropriate verification
- 🔧 markdownlint — document structure consistency
- 🔧 Mermaid / diagramming — visualize dependencies

**TIER 1 — STRUCTURAL COMPLETENESS**
- [ ] Historical grounding present (not just jumping to recommendations)
- [ ] Minimum essential shape defined
- [ ] Yield points included
- [ ] Failure mode table included
- [ ] Living iteration marker with review triggers

**TIER 2 — GROUNDING VERIFICATION**
- [ ] Historical claims verifiable (apply Nature 1 Tier 2)
- [ ] Referenced frameworks real and correctly applied
- [ ] Failure patterns based on real precedent

**TIER 3 — EXECUTABILITY WALKTHROUGH**
- [ ] Walk through each step: "Do I have everything I need?"
- [ ] Each transition: "Does previous output feed into this input?"
- [ ] Any step vague enough to be executed incorrectly?

**TIER 4 — CONTRADICTION SCAN**
- [ ] Hard rules vs. yield points — any conflicts?
- [ ] Scaling section vs. core practice — any contradictions?
- [ ] Failure corrections — do any create new problems?

**TIER 5 — SKEPTIC'S CHALLENGE**
- [ ] What is the strongest argument AGAINST this approach?
- [ ] Does the workflow address it? If not → blind spot.

---

## Nature 4: Analysis / Reasoning

> **Yield Point:** Exploratory → Tier 1-2. Decision-driving → ALL tiers mandatory.

**Automated Tooling:**
- 🔧 Argument mapping (Kialo, Argdown) — visualize premise-conclusion chains
- 🔧 Logical fallacy checklist — scan for known patterns
- 🔧 Red Team prompt — separate AI session to attack the analysis

**TIER 1 — PREMISE EXTRACTION**
- [ ] List EVERY premise. Classify: `[STATED]` or `[HIDDEN]`
- [ ] Hidden premises = #1 source of reasoning failure. Surface them.

**TIER 2 — LOGICAL CHAIN TRACE**
- [ ] Each step: does conclusion NECESSARILY follow from premise?
- [ ] Mark: `[STRONG]`, `[WEAK]`, or `[MISSING]`
- [ ] Any `[MISSING]` step = structural defect

**TIER 3 — COUNTERARGUMENT**
- [ ] Generate strongest possible counterargument to main conclusion
- [ ] Does output address it? If not → one-sided and incomplete

**TIER 4 — EVIDENCE BALANCE**
- [ ] Evidence cited on both sides?
- [ ] Correlation presented as causation?
- [ ] Cherry-picking or genuinely one-sided evidence?

---

## Nature 5: Creative Content

> **Yield Point:** Brainstorming → Tier 1 only. Published/client-facing → Tier 1-4 mandatory.

**Automated Tooling:**
- 🔧 Grammarly / ProWritingAid — style and tone
- 🔧 Copyscape — plagiarism check
- 🔧 Hemingway Editor — readability level
- 🔧 Brand style guide diff — voice consistency

**TIER 1 — CONSTRAINT ADHERENCE**
- [ ] List all user constraints (tone, audience, length, format, voice, themes, exclusions)
- [ ] Check each: met or not met. Binary.

**TIER 2 — COHERENCE**
- [ ] Tone consistent throughout?
- [ ] Characters/entities consistent?
- [ ] Narrative arc clear? Any AI "resets" mid-output?

**TIER 3 — SPECIFICITY VS. GENERIC**
- [ ] Remove brand name. Could this apply to ANY similar brand?
- [ ] If yes → generic. Fails specificity test.

**TIER 4 — EMBEDDED FACT CHECK**
- [ ] Real events/people/dates/data referenced? Verify each (Nature 1 Protocol).

---

## Nature 6: Instructions / How-To

> **Yield Point:** Expert audience → Tier 2 + 4. Public/novice audience → ALL tiers mandatory.

**Automated Tooling:**
- 🔧 Step dependency graph — detect ordering errors
- 🔧 Platform compatibility matrix — OS-specific command check
- 🔧 Readability score tools — audience level match

**TIER 1 — PREREQUISITE AUDIT**
- [ ] What's needed BEFORE step 1? Tools, access, knowledge, materials?
- [ ] ALL prerequisites explicitly stated?

**TIER 2 — SEQUENTIAL DEPENDENCY**
- [ ] Any step require output from a LATER step? → Wrong order.
- [ ] Any step executable two different ways? → Ambiguous.

**TIER 3 — NOVICE WALKTHROUGH**
- [ ] Zero-context user walks through literally. Stuck anywhere?
- [ ] Implied knowledge at any step? → Incomplete.

**TIER 4 — PLATFORM CHECK**
- [ ] OS/platform specified? Works on others? Version requirements?
- [ ] Physical tasks: safety warnings included?

---

## Nature 7: Data / Tables / Structured Output

> **Yield Point:** Illustrative data → Tier 1. Production/decision-driving → ALL tiers. **No yield on Tier 2 — always verify math.**

**Automated Tooling:**
- 🔧 Spreadsheet (Excel, Sheets) — SUM/AVERAGE to verify computed values
- 🔧 JSON Schema Validator / csvlint — structure validation
- 🔧 Python pandas — `df.describe()`, `df.duplicated()`
- 🔧 Data diff tools — compare against reference datasets

**TIER 1 — SCHEMA VALIDATION**
- [ ] Structure matches request? Correct columns, nesting, format?
- [ ] Field names consistent? Data types consistent per column?

**TIER 2 — ARITHMETIC VERIFICATION** *(always run — no yield)*
- [ ] Check EVERY sum, average, percentage, computed value
- [ ] Trust nothing. Verify everything.

**TIER 3 — COMPLETENESS**
- [ ] Every expected row/entry present? Gaps?
- [ ] If exhaustive list (all countries, months), anything missing?

**TIER 4 — CROSS-REFERENCE**
- [ ] Internal consistency (total = sum of parts)?
- [ ] External facts check out? (Apply Nature 1 Protocol)

---

## Nature 8: Recommendations / Advice

> **Yield Point:** Low-stakes → Tier 1 + 4. Strategic/legal/medical/financial → ALL tiers mandatory.

**Automated Tooling:**
- 🔧 Decision matrix template — structure alternatives and tradeoffs
- 🔧 Pre-mortem prompt — separate session: "Assume this failed. Why?"
- 🔧 Competitor/alternative search — find what AI didn't mention

**TIER 1 — EVIDENCE BASIS**
- [ ] What evidence supports this? Verifiable? (Nature 1 Protocol)
- [ ] Evidence sufficient for recommendation strength?

**TIER 2 — ALTERNATIVES**
- [ ] What alternatives exist that AI didn't recommend?
- [ ] Considered and dismissed with reasoning? Or just not mentioned?

**TIER 3 — RISK / TRADEOFF DISCLOSURE**
- [ ] Risks acknowledged? Tradeoffs stated?
- [ ] If risks absent → dangerously incomplete.

**TIER 4 — CONTEXT FIT**
- [ ] Tailored to user's specific situation? Or generic?
- [ ] Would recommendation change if a key variable were different?

---

## Nature 9: Summaries / Explanations

> **Yield Point:** Personal notes → Tier 1. Published/educational → ALL tiers mandatory.

**Automated Tooling:**
- 🔧 Diff tool (VS Code diff) — side-by-side source vs. summary
- 🔧 ROUGE scoring — automated overlap metric
- 🔧 Highlight extraction — pull key sentences from source, check coverage

**TIER 1 — FIDELITY**
- [ ] Each major claim: present in source? Meaning preserved?
- [ ] 🔴 RED FLAG: Claim in summary NOT in source = hallucination, even if true

**TIER 2 — COMPLETENESS**
- [ ] 3-5 most important source points: ALL in summary?

**TIER 3 — NUANCE**
- [ ] Qualifications preserved? ("might" vs. "will")
- [ ] Uncertainty preserved? ("suggests" vs. "proves")

**TIER 4 — OVERSIMPLIFICATION**
- [ ] Simplified to incorrectness? Understandable without misleading?

---

## Nature 10: Plans / Architecture / Designs

> **Yield Point:** Brainstorming → Tier 1 pass/fail gate only. Funded/production → ALL tiers mandatory.

**Automated Tooling:**
- 🔧 Gantt chart tools (Mermaid gantt, Jira) — visualize timelines/dependencies
- 🔧 Resource calculator — time × people × cost reality check
- 🔧 Architecture diagramming (Mermaid, draw.io) — expose missing components
- 🔧 CRAFT feasibility diagnostic — reality-test the plan

**TIER 1 — FEASIBILITY GATE**
- [ ] Physically/technically/financially possible?
- [ ] Timeline reflects reality? Resources match?

**TIER 2 — DEPENDENCY MAP**
- [ ] Dependencies drawn. Circular? Single points of failure?
- [ ] All external dependencies identified?

**TIER 3 — RISK ASSESSMENT**
- [ ] Top 3 things most likely to go wrong?
- [ ] Plan acknowledges and mitigates? Contingency for highest-impact risk?

**TIER 4 — SCOPE REALITY**
- [ ] Matches user's actual scope? Over/under-engineered?
- [ ] Survives contact with the real world?

---

## Nature 11: Translations

> **Yield Point:** Informal/internal → Tier 1-2. Published/legal/medical/financial → ALL tiers mandatory. **No yield on Tier 4 for safety/legal content.**

**Automated Tooling:**
- 🔧 Back-translation (Google Translate / DeepL as secondary engine) — round-trip meaning check
- 🔧 COMET / BLEU scoring — automated quality screening
- 🔧 Terminology databases (IATE, UNTERM, domain glossaries) — domain term verification
- 🔧 Bilingual concordancers (Linguee, Reverso Context) — real-world phrase usage
- 🔧 Locale style guides (Microsoft/Apple/Google) — cultural/formatting conventions

**TIER 1 — BACK-TRANSLATION**
- [ ] Translate output BACK to source language using a DIFFERENT engine
- [ ] Compare to original. Same meaning?
- [ ] 🔴 RED FLAG: Significant meaning change in round-trip = semantic fidelity defect

**TIER 2 — KEY TERM VERIFICATION**
- [ ] Domain-specific terms translated using accepted equivalents?
- [ ] Check for false friends (similar-looking words, different meanings)

**TIER 3 — REGISTER & CULTURAL ADAPTATION**
- [ ] Formality level preserved (formal ↔ formal)?
- [ ] Idioms/metaphors/humor adapted, not literally translated?
- [ ] Locale conventions correct (decimals, dates, addresses)?
- [ ] UI strings: translated text fits within UI constraints? (20-40% expansion)

**TIER 4 — CRITICAL CONTENT SAFETY**
- [ ] Medical: dosages, contraindications, warnings precisely translated?
- [ ] Legal: obligations, rights, conditions exactly preserved? "May" vs. "shall" vs. "must"?
- [ ] Safety: warnings and hazard descriptions unambiguous?
- [ ] Negation: any negative dropped, doubled, or flattened? (Highest-risk failure mode)

**TIER 5 — NATIVE SPEAKER REVIEW**
- [ ] Reads naturally in target language? Or "sounds translated"?
- [ ] Any unintentionally offensive, awkward, or humorous phrasings?

---

## Nature 12: Multimodal (Images / Audio / Video)

> **Yield Point:** Concept exploration → Tier 1. Published/client-facing → Tier 1-4. **Tier 5 mandatory for real people, logos, or trademarks.**

**Automated Tooling:**
- 🔧 Prompt-element checklist — list and check/uncheck every requested element
- 🔧 OCR (Tesseract, Google Vision API) — verify embedded text
- 🔧 Reverse image search (Google Images, TinEye) — copyright/similarity check
- 🔧 Color picker — verify brand hex codes
- 🔧 ExifTool — resolution, format, technical specs
- 🔧 AI content detection tools — disclosure compliance

**TIER 1 — PROMPT FIDELITY**
- [ ] List every element from prompt: subject, action, setting, style, colors, mood, text, quantity
- [ ] Each element present and correct?
- [ ] Any elements PRESENT but NOT REQUESTED? (hallucinated additions)
- [ ] Any elements REQUESTED but MISSING? (omissions)
- [ ] 🔴 RED FLAG: Core subject/action wrong = complete miss, regenerate

**TIER 2 — CONTENT ACCURACY**
- [ ] Embedded text spelled correctly? (AI image text is wrong more often than right)
- [ ] Quantities correct? ("3 people" = actually 3?)
- [ ] Anatomy/physics correct? Hands, faces, proportions, shadows, perspective?
- [ ] Spatial relationships as described?
- [ ] Audio/video: pacing, tone, duration correct? Artifacts/glitches?

**TIER 3 — STYLE & BRAND**
- [ ] Matches requested style?
- [ ] Colors match palette/brand guidelines?
- [ ] Consistent with other project assets?
- [ ] Lighting, composition, mood match brief?

**TIER 4 — TECHNICAL QUALITY**
- [ ] Resolution sufficient? (Print: 300 DPI. Web: appropriate px)
- [ ] Artifacts, seams, distortions, blurring?
- [ ] Correct file format?
- [ ] Video/audio: length, frame rate, sample rate, codec correct?

**TIER 5 — ETHICAL & LEGAL**
- [ ] Resembles any real identifiable person? Consent/legal basis?
- [ ] Trademarked logos, copyrighted characters, protected elements?
- [ ] Unintended bias, stereotyping, culturally insensitive content?
- [ ] AI-generation disclosure required? Content labeled?

---

## Automated Tooling — By Stage

### Stage 1: Pre-Check (Automated, before human review)

| Tools | Catches | Natures |
|---|---|---|
| Linters (ESLint, Pylint, markdownlint) | Syntax, formatting | Code, Data, Workflows |
| Schema validators (JSON Schema, csvlint) | Structural mismatch | Data/Tables |
| Type checkers (TypeScript, mypy) | Type errors | Code |
| Spell/grammar (Grammarly, LanguageTool) | Surface text errors | All text |
| Dependency audit (npm audit, pip-audit) | Vulnerable/missing packages | Code |

### Stage 2: Verification (Human-guided, tool-assisted)

| Tools | Catches | Natures |
|---|---|---|
| Source search (Scholar, Wayback Machine) | Hallucinated citations | Factual Claims |
| Math tools (Excel, Wolfram Alpha) | Arithmetic hallucination | Data, Analysis |
| Back-translation (Google/DeepL) | Semantic drift | Translations |
| Reverse image search (TinEye) | Copyright concerns | Multimodal |
| OCR (Tesseract) | Embedded text errors | Multimodal |

### Stage 3: Deep Analysis (Expert judgment required)

| Tools | Catches | Natures |
|---|---|---|
| Argument mapping (Kialo, Argdown) | Hidden premises, logic gaps | Analysis |
| SAST (Semgrep, Bandit) | Security vulnerabilities | Code |
| Terminology DBs (IATE, UNTERM) | Domain translation errors | Translations |
| Architecture viz (Mermaid, draw.io) | Missing components | Plans |
| Diff tools (VS Code diff) | Injected claims | Summaries |

> **Automation Rule:** Automate Stage 1 first — cheapest errors, zero human effort. Stage 2 assists humans. Stage 3 requires expert judgment.
