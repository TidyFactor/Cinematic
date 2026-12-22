# BENCHMARK — `tidyfactor-cinematic`

> **Single Source of Truth** for evaluation and security evidence. Unrun live evaluation dimensions are marked **`Pending`** — no estimated or fabricated numbers are published.

| Field | Value |
| :--- | :--- |
| **Skill Version** | `v3.6.0` |
| **Repository** | `https://github.com/TidyFactor/Cinematic` |
| **Scanner** | `SkillSpector v2.14.0` (`--no-llm`, clean copy excluding `dist/`) |
| **Measured Date** | `2026-12-22` |
| **Baseline Policy** | [`.skillspector-baseline.json`](.skillspector-baseline.json) |

## Five Evaluation Dimensions (`baseline → with skill`)

| Dimension | Status | Evidence / Notes |
| :--- | :---: | :--- |
| **Security (Tier 1)** | `PASS (baselined)` | Clean scan: `0 CRIT`, `6 HIGH` (`3` from `README.fa.md` Persian `U+200C` ZWNJ), `43 MED`, `7 LOW`. Includes scripts/openh264-1.8.0-win64.dll (0.79 MB, SHA-256: e3a5cf05b673a17ebfe95ac6b479607cf4df2289fe4a6d5f3d3ff09aa8f56192); review before redistributing in strict environments. |
| **Correctness (Tier 3)** | `Pending` | Live agent eval dataset (`evals/evals.json`) not yet executed. |
| **Discoverability (Tier 3)** | `Pending` | Positive + negative trigger (`anti-triggers`) evals pending. |
| **Effectiveness (Tier 3)** | `Pending` | Sandbox `baseline → with skill` run pending. |
| **Efficiency (Tier 3)** | `Pending` | Token delta measurement pending. |

## Related Artifacts
- [Skill Card](skill-card.md)
- [CHANGELOG](CHANGELOG.md)
- [Baseline Suppressions](.skillspector-baseline.json)
