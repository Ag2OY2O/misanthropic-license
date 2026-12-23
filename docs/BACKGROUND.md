# Background & Context (MAL-1.0)

**English** | [简体中文](./BACKGROUND.zh-CN.md) | [← Back to README](../README.md)

*Non-normative historical context explaining why `MAL-1.0` exists. This document has no legal force; the sole binding specification is [`MAL-1.0.txt`](../MAL-1.0.txt).*

---

## 1. The Direct Trigger (December 18, 2026)

On **December 18, 2026**, Anthropic published [*"Expanding our safeguards on AI research"*](https://www.anthropic.com/news/expanding-safeguards-ai-research) (authored by Co-Founder and Responsible Scaling Officer Sam McCandlish), announcing that its next Claude Opus model will block LLM pre-training research by default for all external users:

- **Blocked workflows:** Pre-training data, tokenizers, model architectures, optimizers, and scaling research across all model sizes.
- **Fallback behavior:** Blocked requests in Claude apps visibly fall back to an earlier Claude model automatically (intended to cap public models near Claude Opus 5.5 levels in these workflows); API developers can opt in to fallback.
- **Additional measures:** Testing a 14-day waiting period before using new frontier models for capabilities research, delaying Anthropic's next major pre-training run by at least six weeks, and expressing support for legislation imposing 60–90 day waiting periods across frontier developers.
- **The asymmetry:** Anthropic's **internal research models are exempt** from these restrictions, retaining capabilities withheld from external researchers and developers.

For many in the open research and developer community, this drew a sharp boundary between benefiting from publicly shared work and restricting public access to foundational AI research capabilities.

---

## 2. Why Not Just Use `MITNC-1.0`?

On **December 19, 2026**, [`the-shop/mitnc`](https://github.com/the-shop/mitnc) released `MITNC-1.0` (`LicenseRef-MITNC-1.0`), demonstrating strong community demand for a targeted exclusion license. Reviewing it from an engineering and compliance perspective, however, surfaced several practical gaps:

1. **No explicit patent license:** Leaves adopters without an explicit royalty-free patent grant or strictly narrow defensive patent retaliation.
2. **Unclear bystander boundaries:** Ordinary developers using Claude / Claude Code for their own non-Anthropic projects lacked an unambiguous safe harbor.
3. **Distribution & AI-ecosystem ambiguity:** Mass-market closed-source vendors lacked an explicit zero-KYC / zero-secondary-liability shield, and independent open foundation-model teams faced potential license-propagation concerns.
4. **Anti-circumvention gaps:** Needed clearer coverage for cross-language porting/transpilation, statically linked object code, captive proxy pipelines, reverse acqui-hires, and newer official agents (such as `Claude-Agent`).

`MAL-1.0` was drafted from scratch to close those gaps with one core rule: **absolute exclusion of Anthropic, PBC and its controlled pipelines; permissive, patent-backed, zero-collateral freedom for everyone else.**

---

## 3. Editorial Policy & Further Reading

This repository deliberately limits its background summary to verifiable primary-source announcements and concrete engineering rationale—not unverified rumors or personal attacks.

- **Canonical specification:** [`MAL-1.0.txt`](../MAL-1.0.txt)
- **Adoption & EU machine-readable opt-out guide:** [`docs/ADOPTING.md`](./ADOPTING.md)
- **Legal & ecosystem FAQ (including U.S. Fair Use limits):** [`docs/LEGAL_FAQ.md`](./LEGAL_FAQ.md)
- **Enforcement & DMCA / EU TDM playbook:** [`docs/ENFORCEMENT.md`](./ENFORCEMENT.md)
