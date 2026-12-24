<p align="center">
  <img src="https://raw.githubusercontent.com/satori-44/verify-ai-output/master/.github/banner.jpg" alt="verify-ai-output banner" width="100%" />
</p>

<div align="center">

# 🔍 Verify AI Output

### AI Output Verification System

**Stop trusting AI confidence. Start testing AI correctness.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![12 Natures](https://img.shields.io/badge/Output_Natures-12-teal.svg)](#the-12-output-natures)
[![IDE Skill](https://img.shields.io/badge/IDE_Skill-Compatible-green.svg)](#ide-integration)

</div>

---

## The Problem

AI outputs sound confident whether they're right or wrong. The most dangerous output is the one that sounds perfectly correct — because it gets deployed without testing.

**This system fixes that.**

## What Is This?

A structured verification framework that classifies any AI output into one of **12 natures** (code, factual claims, plans, translations, etc.) and applies **nature-specific testing protocols** — because code tests ≠ prose tests ≠ data tests.

> **The Iron Law:** The AI's confidence has **zero correlation** with its accuracy. Test the output. Not the tone.

## The 3-Question Universal Gate

Before any detailed testing, every AI output passes through this fast filter:

```
Q1 — TRUTH:    "What is the most important factual claim? Can I verify it?"
Q2 — STRUCTURE: "If I follow this literally, will I hit a dead end?"
Q3 — UTILITY:   "Does this solve the ACTUAL problem stated?"

ALL 3 PASS → proceed to nature-specific testing
ANY FAIL   → reject or revise BEFORE detailed testing
```

## The 12 Output Natures

| # | Nature | Unique Risk | 30-Second Diagnostic |
|---|---|---|---|
| 1 | Factual Claims | Hallucinated stats | *"Can I find this claim in a credible source?"* |
| 2 | Code | Hallucinated APIs | *"Does every import actually exist?"* |
| 3 | Workflows/SOPs | Plausible nonsense | *"Is the historical grounding verifiable?"* |
| 4 | Analysis | Hidden false premises | *"What hidden assumption does this depend on?"* |
| 5 | Creative Content | Constraint drift | *"Does this meet EVERY stated requirement?"* |
| 6 | Instructions | Missing prereqs | *"Could a beginner get stuck at any step?"* |
| 7 | Data/Tables | Wrong math | *"Do the numbers add up manually?"* |
| 8 | Recommendations | Missing risks | *"What could go wrong that wasn't mentioned?"* |
| 9 | Summaries | Injected claims | *"Is every claim actually in the source?"* |
| 10 | Plans/Architecture | Infeasible timelines | *"Is this possible with real-world resources?"* |
| 11 | Translations | Semantic distortion | *"Does a back-translation preserve the meaning?"* |
| 12 | Multimodal | Prompt mismatch | *"Does every element match what was requested?"* |

## Quick Start

### As a Human Framework

Read the [core workflow](docs/workflow.md), then study the [worked example](examples/worked-example.md) to see a real defect caught by nature-specific testing.

### As an AI / IDE Skill

Drop the [`skill/`](skill/) directory into your coding agent's skill folder:

| Agent | Installation |
|-------|-------------|
| **Antigravity** | Copy `skill/` to `.agent/skills/verifying-ai-output/` |
| **Claude Code** | Reference `skill/SKILL.md` in `~/.claude/CLAUDE.md` |
| **Codex** | Symlink `skill/SKILL.md` into `~/.codex/skills/verify-ai/` |
| **Cursor** | Add `skill/SKILL.md` to `.cursor/rules/` |

Then trigger it with natural language:

```
"Verify this code for me"
"Check if this AI output is correct"
"Audit this plan before I deploy"
```

## The 5 Immovable Anchors

These rules override everything. They cannot be relaxed.

1. **Never use AI self-assessment as verification.** "Is this correct?" is not a test.
2. **Always verify AI math independently.** LLMs are architecturally bad at arithmetic.
3. **Load-bearing claims must be externally verified.** Check against a source outside the AI.
4. **Nature-specific tests cannot be substituted.** Each nature has unique failure modes.
5. **Test by APPLICATION, not declaration.** "Apply this to X" is a test. "Is this right?" is not.

## Repository Structure

```
verify-ai-output/
├── README.md                    # You are here
├── LICENSE                      # MIT License
├── CONTRIBUTING.md              # How to contribute
├── CHANGELOG.md                 # Version history
│
├── docs/                        # Human-readable documentation
│   ├── workflow.md              # The complete verification workflow
│   ├── five-anchors.md          # The 5 immovable rules
│   └── failure-diagnostics.md   # Common failure patterns & fixes
│
├── skill/                       # IDE / AI agent skill (drop-in)
│   ├── SKILL.md                 # Main skill instructions
│   └── resources/               # Supporting references
│       ├── PROTOCOLS.md         # Full 12-nature protocol library
│       └── INTEROP.md           # Framework integration hooks
│
├── examples/                    # Worked examples
│   └── worked-example.md        # Sales report: gate passes, nature test catches defect
│
└── .github/                     # GitHub configuration
    └── ISSUE_TEMPLATE/
        ├── new-protocol.md      # Template for new nature protocols
        └── failure-pattern.md   # Template for failure pattern reports
```

## Verdicts

Every verification run ends with one of three verdicts:

| Verdict | Criteria | Action |
|---|---|---|
| 🟢 **PASS** | All tests passed at appropriate depth | Deploy with confidence |
| 🟡 **CONDITIONAL** | Minor issues, no load-bearing failures | Deploy with caveats |
| 🔴 **FAIL** | Any load-bearing test failed | Reject. Do not deploy. |

## Part of the Living Practice Ecosystem

This skill was built using [The Way of Water V2](https://github.com/jasylvanus/way-of-water) and integrates with the [CRAFT Framework](https://github.com/jasylvanus/craft-framework) for AI knowledge architecture.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The most valuable contributions are:

- **New failure patterns** — domain-specific AI failures you've discovered
- **Nature protocol improvements** — better tests for specific output types
- **Worked examples** — real cases where verification caught a defect

## License

[MIT](LICENSE) — use freely, verify everything.

---

<div align="center">

*Living Practice — Iteration 1.0*

**Trust, but verify. Then verify again.**

</div>
