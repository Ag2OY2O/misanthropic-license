# Legal & Ecosystem FAQ (MAL-1.0)

**English** | [简体中文](./LEGAL_FAQ.zh-CN.md)

*Plain-language summary of MAL-1.0's design intent. In any conflict, `MAL-1.0.txt` controls. Not formal legal advice.*

---

## For Developers & Open-Source Projects

### Q1: I use Claude / Claude Code / Cursor (powered by Claude) to write code. Am I violating MAL-1.0?
**No.** Section 5(b) grants an explicit safe harbor to independent developers using Anthropic-powered coding tools or APIs for their own non-Anthropic projects. Routine usage—even accidental exposure—never revokes your license, while simultaneously granting Anthropic zero right to train on or reuse the code.

### Q2: My project uses a permissive license (e.g., MIT). Can I merge MAL-1.0 code?
**Yes, without infecting your own code.** Your independent files keep their existing license (Section 4.2). You only need to preserve the `MAL-1.0` notice for the incorporated `Covered Material` (including your modifications or refactored derivatives of it) so Section 2 cannot be stripped to launder rights to Anthropic.

### Q3: Can I merge MAL-1.0 code into a strong copyleft project (e.g., GPL/AGPL)?
**No.** Strong copyleft licenses forbid adding extra restrictions. Because MAL-1.0 excludes Anthropic, it is incompatible with GPL/AGPL codebases.

### Q4: What if someone renames variables or uses an LLM to port my code from Python to Rust?
**Still covered.** Section 1 defines `Covered Material` to explicitly include cross-language ports, human- or machine-assisted transpilation, refactoring, renaming, and obfuscation created by relying on the Work. Genuine clean-room implementations that do not copy protected expression remain explicitly allowed for non-Excluded parties (Section 4.3).

---

## For Commercial & Closed-Source Vendors

### Q5: Can we modify MAL-1.0 code, statically link it, and ship a closed-source product?
**Yes.** Section 4.2 is strictly non-contagious. You **never** have to publish your private patches or proprietary source code. Just include the attribution/license notice (e.g., in `About` or `THIRD_PARTY_NOTICES`) as you would with any standard permissive library.

### Q6: If we sell closed-source software publicly (App Store, Steam, SaaS, COTS), must we run KYC checks to stop Anthropic from buying it?
**No—zero KYC burden.** Section 5(d) eliminates any screening obligation and grants zero secondary liability for good-faith mass-market distribution or public hosting. The only bar (Section 4.1(d)) is knowingly and purposefully entering into a bespoke B2B contract, OEM/SDK deal, or direct source delivery to supply `Covered Material` to Anthropic.

### Q7: Is the patent clause enterprise-safe?
**Yes.** Section 3.2 grants an explicit, royalty-free patent license for claims necessarily infringed by a contribution. Termination is **strictly narrow**: it triggers only if you sue alleging that the `Covered Material` itself infringes a patent—never for unrelated patent litigation.

### Q8: We are a startup with standard VC funding/API credits, or an enterprise running on AWS / Google Cloud. Any risk?
**None.** Section 5(a) explicitly carves out public/minority/non-voting shareholders (including `ANT` stock/ETF holders), neutral cloud/hosting/registry operators, and independent startups or universities receiving ordinary funding or API credits without exclusive delivery obligations back to Anthropic.

### Q9: What if a legitimate startup using MAL-1.0 gets acquired—or "reverse acqui-hired"—by Anthropic?
Under Section 2.5, that entity's rights terminate **prospectively** on the transaction date. Past compliant acts remain lawful, and existing downstream customers keep all their rights undisturbed.

---

## For Independent AI Labs & Researchers

### Q10: Will including a MAL-1.0 repository in our open foundation-model pre-training corpus "infect" our model weights?
**No.** Section 5(c) explicitly states that lawful general pre-training by a non-Excluded party does not attach `MAL-1.0` restrictions to independent model weights or routine outputs (unless built as a proxy or targeted distillation pipeline for Anthropic).

### Q11: Can independent labs run public multi-model benchmarks comparing Claude against other models using MAL-1.0 code?
**Yes.** Explicitly protected under Section 5(b).

---

## Realistic Legal Boundaries

### Q12: Why is there no sunset / auto-unban clause?
Copyright holders already retain inherent authority to relicense their own work at any time. Hard-coding an automatic unban clause invites policy-wording loopholes and disputes; keeping the exclusion permanent keeps the boundary unambiguous.

### Q13: Can MAL-1.0 guarantee victory against U.S. Fair Use arguments?
**No license overrides statutory law.** In the U.S., whether training on lawfully accessed public code qualifies as Fair Use remains actively litigated. MAL-1.0's strongest legal levers are: (1) unauthorized reproduction, internal codebase reuse, redistribution, or compiled extraction (**direct copyright/patent infringement & DMCA § 512 takedowns**), and (2) **EU DSM Directive Article 4(3) + EU AI Act** compliance when paired with machine-readable signals.
