# Adopting MAL-1.0

**English** | [简体中文](./ADOPTING.zh-CN.md)

This guide covers clean technical configuration across ecosystems so package registries, CI linters, and legal scanners handle `MAL-1.0` without errors.

---

## 1. Canonical File & Custom SPDX Identifier

- Always copy the English **`MAL-1.0.txt`** as your root `LICENSE` file. Never use a non-binding translation as `LICENSE`.
- In all SPDX metadata fields, use the valid custom identifier format:

```text
LicenseRef-MAL-1.0
```

> Do not write bare `MAL-1.0` in strict SPDX parsers—custom identifiers require the `LicenseRef-` prefix.

---

## 2. Source File Header Template

For files likely to be vendored or copied individually:

```text
// Copyright 2026 <Your Name or Organization>
// SPDX-License-Identifier: LicenseRef-MAL-1.0
```

---

## 3. Package Manager Metadata

### JavaScript / TypeScript (`package.json`)
npm rejects non-standard SPDX strings unless referencing a local file:

```json
{
  "license": "SEE LICENSE IN LICENSE"
}
```

### Rust (`Cargo.toml`)
`crates.io` rejects `LicenseRef-` inside `license`. Omit `license` and point to the file:

```toml
[package]
name = "your-crate"
version = "0.1.0"
license-file = "LICENSE"
```

### Python (`pyproject.toml` — PEP 639)

```toml
[project]
name = "your-package"
version = "0.1.0"
license = "LicenseRef-MAL-1.0"
license-files = ["LICENSE", "NOTICE*"]
```

*(Legacy backends without PEP 639 support: use `license = { file = "LICENSE" }`.)*

### Go
Place `LICENSE` at the module root and include the SPDX header comment in `.go` source files.

---

## 4. Isolating Third-Party Dependencies

You cannot unilaterally apply `MAL-1.0` to third-party code you do not own.
- Place vendored third-party libraries in a dedicated folder (e.g., `third_party/` or `vendor/`).
- Preserve all upstream license and copyright files verbatim.
- Document third-party components and their original licenses in `THIRD_PARTY_NOTICES.md`.

---

## 5. EU Machine-Readable Opt-Out (Important for Self-Hosted Sites)

In the European Union, appellate case law (*Kneschke v. LAION*, Hamburg Higher Regional Court, Dec 2025) held that an Article 4(3) DSM Directive TDM opt-out for online content requires a **machine-readable signal**—prose inside a `LICENSE` file alone may not suffice. Meanwhile, the EU AI Act and the EU General-Purpose AI Code of Practice (Copyright Measure 1.3) treat targeted `robots.txt` rules as a recognized machine-readable opt-out.

- **Recommended default (zero collateral damage)**: On any self-hosted website or documentation domain you control, deploy [`templates/robots.txt.example`](../templates/robots.txt.example), which disallows **only** Anthropic crawlers while leaving every other crawler unaffected. *(Note: GitHub ignores `robots.txt` inside repository roots.)*
- **Why we do NOT ship a default `tdmrep.json`**: Under W3C TDMRep (`/.well-known/tdmrep.json`), setting `"tdm-reservation": 1` is a global flag. Even if you attach `"tdm-policy"` pointing to your `MAL-1.0` URL, simple parsers that ignore `tdm-policy` may interpret it as opting out against **all** independent AI labs. Only add `tdmrep.json` if you consciously accept blocking other TDM parsers on your docs site.
