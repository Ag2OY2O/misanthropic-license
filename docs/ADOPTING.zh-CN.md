# MAL-1.0 工程接入指南

[English](./ADOPTING.md) | **简体中文**

本指南给出各主流语言生态的标准元数据写法与合规细节，确保发包校验、CI 检查和法务扫描器都能干净识别。

---

## 1. 权威文件与 SPDX 标识

- 请务必将仓库根目录的英文原版 **`MAL-1.0.txt`** 复制到你的项目根目录并重命名为 `LICENSE`（切勿使用中文参考译文作为 `LICENSE`）。
- 在所有 SPDX 字段中使用合法自定义标识：

```text
LicenseRef-MAL-1.0
```

> 请勿在严格 SPDX 字段中裸写 `MAL-1.0`，SPDX 规范要求非列表协议必须带 `LicenseRef-` 前缀。

---

## 2. 源码文件头注释模板

当代码文件可能被单独拷贝或引用时，建议在文件顶部加上：

```text
// Copyright 2026 <你的名字或组织>
// SPDX-License-Identifier: LicenseRef-MAL-1.0
```

---

## 3. 各生态包管理器配置

### JavaScript / TypeScript (`package.json`)
npm 会校验标准 SPDX 列表，自定义协议必须指向本地文件：

```json
{
  "license": "SEE LICENSE IN LICENSE"
}
```

### Rust (`Cargo.toml`)
`crates.io` 禁止在 `license` 字段中填 `LicenseRef-`。请删除 `license` 字段，改用 `license-file`：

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

*（如构建后端尚未支持 PEP 639，请改用 `license = { file = "LICENSE" }`。）*

### Go
在模块根目录放置 `LICENSE`，并在 `.go` 文件顶部添加 SPDX 注释。

---

## 4. 隔离第三方依赖（避免越权）

你**无权**单方面把别人写的第三方库改成 `MAL-1.0`。
- 将内置/拷贝的第三方代码放在独立目录（如 `third_party/` 或 `vendor/`）。
- 完整保留上游原本的版权声明和协议文件。
- 在 `THIRD_PARTY_NOTICES.md` 中列明第三方组件及其原始许可证。

---

## 5. 欧盟机器可读拒爬信号（自建站强烈建议配置）

在欧盟法域下，德国汉堡高等法院（*Kneschke v. LAION*，2025 年 12 月二审裁定）明确指出，在线内容的 DSM 指令第 4(3) 条 TDM 权利保留**必须采用机器可读方式**，仅靠纯文本协议声明可能不足；而欧盟《AI 法案》及《通用 AI 行为准则》已将定向 `robots.txt` 规则作为核心合规依据。

- **推荐默认配置（零误伤）**：如果你有自建官网或文档站，直接部署 [`templates/robots.txt.example`](../templates/robots.txt.example)，只精确屏蔽 Anthropic 爬虫，不影响其他任何爬虫。*（注：GitHub 仓库内的 `robots.txt` 不会对 GitHub 页面生效，仅自建域名有效。）*
- **为什么不默认附带 `tdmrep.json`**：W3C TDMRep 协议（`/.well-known/tdmrep.json`）中的 `"tdm-reservation": 1` 是全局开关。即便在 `"tdm-policy"` 里指向 `MAL-1.0`，不少简陋解析器并不会去读策略文本，可能误判为你屏蔽了**所有** AI 实验室。除非你明确接受连带挡掉其他爬虫，否则不建议盲目启用。
