# MisAnthropic License (MAL-1.0)

**English** | [简体中文](./README.zh-CN.md)

[![License: MAL-1.0](https://img.shields.io/badge/License-MAL--1.0-crimson.svg)](./MAL-1.0.txt)
[![SPDX: LicenseRef-MAL-1.0](https://img.shields.io/badge/SPDX-LicenseRef--MAL--1.0-blue.svg)](./docs/ADOPTING.md)
[![Category: Source-Available](https://img.shields.io/badge/Category-Source--Available-orange.svg)](#important-caveats-no-sugarcoating)

> **To Anthropic:** All rights reserved. Zero copyright grant, zero patent grant, no sunset escape hatch, full statutory enforcement (DMCA § 512 & EU DSM Art. 4(3)).  
> **To everyone else on Earth:** Permissive copyright freedom + explicit patent shield + zero copyleft contagion + ironclad safe harbors.

---

## Why MAL-1.0 Exists

MAL-1.0 was created in direct response to **Anthropic's December 18, 2026 announcement** restricting public LLM pre-training research on its next Opus model while exempting its own internal research models—and to fix the engineering gaps exposed by the first wave of protest licenses that followed. See **[Background & Context](./docs/BACKGROUND.md)** ([中文](./docs/BACKGROUND.zh-CN.md)) for the verified timeline and primary sources.

**MAL-1.0** is engineered as a surgical boundary:
1. **Unconditional generosity for 99.9% of the world**: Commercial use, private modifications, closed-source static linking, and independent multi-model research are fully welcome—backed by an explicit patent grant and strictly narrow defensive patent retaliation.
2. **Zero loopholes for Anthropic**: Locks permanently onto `Anthropic, PBC` (verified corporate, SEC, and LEI identifiers), controlled affiliates/governance vehicles, captive proxies, official crawlers/agents (`ClaudeBot`, `Claude-SearchBot`, `Claude-User`, `Claude-Agent`, `Claude-Web`, `anthropic-ai`), cross-language porting/transpilation, reverse acqui-hires, and sticky anti-laundering rules so downstream permissive repos cannot launder rights back to Anthropic.
3. **Zero collateral damage**: Built-in safe harbors protect independent developers using Claude/AI coding tools, public shareholders, neutral cloud/hosting platforms, mass-market closed-source vendors (zero KYC / zero secondary liability), and independent open foundation-model teams.

---

## 30-Second Legal TL;DR (Paste into Your Own Project's README)

```markdown
### License (`LicenseRef-MAL-1.0`)
This project is licensed under the **MisAnthropic License, Version 1.0 (MAL-1.0)** — a source-available license.
- **For everyone except Anthropic:** Use, modify, commercialize, or ship in closed-source products freely, with explicit patent protection and **no copyleft contagion**. Using Claude or other AI coding assistants for your own work is explicitly safe. Mass-market distributors have **zero KYC burden** and **zero secondary liability**.
- **Excluded entity:** `Anthropic, PBC` and its controlled affiliates, proxies, and automated systems receive zero copyright or patent rights.
```

---

## Quick Adoption (3 Steps)

1. Copy [`MAL-1.0.txt`](./MAL-1.0.txt) (never `LICENSE` or the Chinese translation) to your repository root and rename it to `LICENSE`.
2. Replace `[YYYY]` and `[Copyright Holder]` with your year and name.
3. Configure package metadata (`package.json`, `Cargo.toml`, `pyproject.toml`, etc.) using [`docs/ADOPTING.md`](./docs/ADOPTING.md).

Optional companion files:
- [`templates/NOTICE.template`](./templates/NOTICE.template) — attribution notice template.
- [`templates/robots.txt.example`](./templates/robots.txt.example) — targeted Anthropic-only crawler opt-out for self-hosted docs/sites.

---

## Important Caveats (No Sugarcoating)

- **Source-Available, Not OSI Open Source**: Entity exclusions fail the Open Source Definition. GitHub labels `MAL-1.0` as `"Other"`, and strict enterprise allowlists will trigger manual legal review.
- **Strong Copyleft Incompatibility**: Cannot be merged into codebases whose license forbids additional restrictions (e.g., GPL/AGPL).
- **Do Not Relicense Third-Party Code**: Apply `MAL-1.0` only to original work you own or have permission to relicense; isolate upstream dependencies with original notices intact.
- **Not Formal Legal Advice**: Community-drafted license, untested in court. Consult qualified counsel for high-stakes commercial litigation.

---

## Repository Map

| File | Description |
| :--- | :--- |
| [`MAL-1.0.txt`](./MAL-1.0.txt) | **Sole legally binding specification** (copy as `LICENSE`) |
| [`translations/MAL-1.0.zh-CN.md`](./translations/MAL-1.0.zh-CN.md) | Non-binding Chinese reference translation |
| [`docs/BACKGROUND.md`](./docs/BACKGROUND.md) | Direct trigger, verified timeline, and design rationale ([中文](./docs/BACKGROUND.zh-CN.md)) |
| [`docs/ADOPTING.md`](./docs/ADOPTING.md) | Package manager metadata, SPDX headers, dependency isolation & EU machine-readable signals ([中文](./docs/ADOPTING.zh-CN.md)) |
| [`docs/LEGAL_FAQ.md`](./docs/LEGAL_FAQ.md) | Plain-language answers for developers, commercial vendors, AI labs & legal counsel ([中文](./docs/LEGAL_FAQ.zh-CN.md)) |
| [`docs/ENFORCEMENT.md`](./docs/ENFORCEMENT.md) | Practical playbook for evidence collection, DMCA § 512 takedowns & EU TDM complaints ([中文](./docs/ENFORCEMENT.zh-CN.md)) |
| [`templates/`](./templates/) | `NOTICE.template` and targeted `robots.txt.example` |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history ([中文](./CHANGELOG.zh-CN.md)) |

---

## Contributions & Feedback

- **Constructive PRs are welcome**: Improvements to documentation, non-binding translations (`translations/`), adoption templates, or well-reasoned proposals for future license versions (`MAL-1.1+`) are open for contribution.
- **No unjustified or off-mission PRs**: Pull requests that lack clear rationale, are unreasonable, or contradict the core intent of this license (weakening the Anthropic exclusion or adding collateral friction to bystanders) will be closed without merge.
- **Strong objections? Open an Issue**: If you have strong legal, technical, or philosophical disagreements—or want to propose substantive changes to the license terms—please **open an Issue first** to discuss openly before submitting a PR.
- **Version stability**: Once tagged, `MAL-1.0.txt` is not mutated substantively in place so adopters retain a stable legal reference; accepted substantive revisions target the next version number.
