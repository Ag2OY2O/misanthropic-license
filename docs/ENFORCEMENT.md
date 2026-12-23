# Enforcement Playbook (MAL-1.0)

**English** | [简体中文](./ENFORCEMENT.zh-CN.md)

A license without an operational path is just a README slogan. This guide outlines practical, lawful steps if you have concrete evidence that an Excluded Entity has infringed your `MAL-1.0`-licensed Work.

---

## 1. Preserve Evidence First (Before Contacting Anyone)

Never send takedown notices based on rumors or hunches. Build a dated evidentiary record first:
- **Prove authorship & license date**: Archive the exact commit SHA, signed Git tag, release archive SHA-256 hash, and public timestamp (e.g., Wayback Machine or registry publish log) showing `MAL-1.0` was in place prior to the infringement.
- **Capture the infringing copy**: Save exact URLs, HTTP headers/logs (including `User-Agent` strings such as `ClaudeBot` or `Claude-Agent` if your self-hosted `robots.txt` was ignored), verbatim code matches, decompiled/binary symbols, or reproducible prompts showing verbatim regurgitation of distinctive non-trivial code blocks.
- **Verify it is NOT a Safe Harbor case**: Confirm the target is actually an Excluded Entity (Section 1) and **not** an independent developer using Claude tools (Section 5(b)), a mass-market distributor (Section 5(d)), or an independent open-model project (Section 5(c)).

---

## 2. U.S. DMCA Takedown Notice (17 U.S.C. § 512(c))

Because Section 2.1 defines the exclusion as a **scope limitation** (not merely a contract promise), unauthorized hosting, redistribution, or verbatim copying of your Covered Material by an Excluded Entity on a third-party platform (GitHub, PyPI, npm, cloud buckets, Hugging Face, etc.) is actionable as direct copyright infringement.

A valid DMCA § 512(c)(3) notice sent to the platform's designated DMCA agent must include:
1. Identification of the copyrighted Work (repo URL, release tag, specific files).
2. Exact URLs/locations of the infringing copies to be removed.
3. Your contact details (name, email, address/phone).
4. Good-faith belief statement that the disputed use is not authorized by the copyright owner, its agent, or the law (explicitly citing **MAL-1.0 Section 2.1 — zero grant to `Anthropic, PBC`**).
5. Accuracy statement under penalty of perjury that you are the copyright owner or authorized to act on the owner's behalf.
6. Your physical or electronic signature.

> **WARNING — 17 U.S.C. § 512(f) Misrepresentation Risk**: U.S. law imposes liability for damages and attorneys' fees on anyone who knowingly files a materially false DMCA takedown. Always consider statutory Fair Use before filing, and **never** file DMCA takedowns against lawful non-Excluded downstream users.

---

## 3. EU DSM Article 4(3) & EU AI Act Track

For rights holders in the EU—or targeting General-Purpose AI (GPAI) models placed on the EU market regardless of where training occurred (EU AI Act Recital 106):
- Ensure your self-hosted web/doc assets carried a machine-readable opt-out (`robots.txt` targeting Anthropic crawlers) at the time of scraping, consistent with *Kneschke v. LAION* (OLG Hamburg, Dec 2025).
- Document server logs showing crawler non-compliance or evidence of ingestion despite reservation.
- Escalation options include formal cease-and-desist correspondence to Anthropic's EU legal entity (`Anthropic Ireland`) and reporting GPAI copyright-compliance failures under the EU AI Act framework to the European AI Office or relevant national market surveillance authorities (with qualified EU IP counsel).

---

## 4. Patent Infringement Track

If an Excluded Entity implements patented methods covered by your Work (even via a clean-room rewrite that avoids literal copyright copying):
- Under Section 2.1 and Section 3.2, the Excluded Entity received **zero patent license** and cannot benefit from third-party cross-licenses or pass-through rights under `MAL-1.0`.
- Consult patent litigation counsel before sending patent assertion letters, as unsolicited patent threat letters can trigger declaratory judgment jurisdiction in U.S. federal courts.
