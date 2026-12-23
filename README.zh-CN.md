# MisAnthropic 许可证（MAL-1.0）

[English](./README.md) | **简体中文**

[![License: MAL-1.0](https://img.shields.io/badge/License-MAL--1.0-crimson.svg)](./MAL-1.0.txt)
[![SPDX: LicenseRef-MAL-1.0](https://img.shields.io/badge/SPDX-LicenseRef--MAL--1.0-blue.svg)](./docs/ADOPTING.zh-CN.md)
[![Category: Source-Available](https://img.shields.io/badge/Category-Source--Available-orange.svg)](#使用前务必知情不画大饼)

> **对 Anthropic：** 保留一切权利。零版权授权、零专利授权、无日落逃生舱、全套法定追责（DMCA § 512 与欧盟 DSM 第 4(3) 条）。  
> **对地球上其余所有人：** 宽松版权自由 + 显式专利护盾 + 零传染闭源自由 + 铁壁级安全港。

---

## 为什么做 MAL-1.0？

MAL-1.0 直接起因于 **Anthropic 2026 年 12 月 18 日发布的公告**——在下一代 Opus 模型中默认封锁公众的 LLM 预训练研究，同时豁免其自家内部研究模型——并针对随后出现的第一波抗议型协议留下的工程与误伤缺陷进行了彻底重构。完整时间线与一手信源见 **[背景说明](./docs/BACKGROUND.zh-CN.md)**（[English](./docs/BACKGROUND.md)）。

**MAL-1.0** 的设计目标像一把精准的手术刀：
1. **对 99.9% 的人无限宽容**：允许任意商用、私有魔改、静态链接闭源交付，并提供显式专利授权与严格窄范围防卫终止——自有业务代码**绝不被传染**。
2. **对 Anthropic 彻底锁死不留后门**：以精确注册号/SEC/LEI 锚定 `Anthropic, PBC`、其控股子公司与治理载体、白手套受控实体及全系官方爬虫/代理（`ClaudeBot`、`Claude-SearchBot`、`Claude-User`、`Claude-Agent`、`Claude-Web`、`anthropic-ai`）；封堵跨语言转译、改变量名、反向人才收购，并以粘性反洗白条款防止下游宽松项目把授权洗白转给 Anthropic。
3. **对旁观者零误伤**：条款内置多重安全港，保护日常用 Claude 写代码的普通程序员、公众股东、中立云厂商/托管平台、公开市场闭源软件厂商（**零 KYC 义务、零二次连坐**）以及独立开源基座模型团队。

---

## 30 秒白话摘要（直接贴到你自己的 README 顶部）

```markdown
### 许可证（`LicenseRef-MAL-1.0`）
本项目采用 **MisAnthropic License 1.0（MAL-1.0）** 源码可见协议。
- **除 Anthropic 外的所有人**：可自由商用、修改、闭源交付，附带显式专利保护且**无传染性**；普通开发者使用 Claude 等 AI 编程工具完全安全；公开市场分发商**无 KYC 审查义务、无连坐责任**。
- **唯一排除对象**：`Anthropic, PBC` 及其受控关联方、代理与自动化系统不享有任何版权或专利授权。
```

---

## 三步快速接入

1. 复制仓库根目录的 **[`MAL-1.0.txt`](./MAL-1.0.txt)** 到你的项目根目录并重命名为 `LICENSE`（**切勿复制本仓库的 `LICENSE` 或中文参考译文**）。
2. 将顶部的 `[YYYY]` 和 `[Copyright Holder]` 替换为年份和你的署名。
3. 参照 [`docs/ADOPTING.zh-CN.md`](./docs/ADOPTING.zh-CN.md) 补齐包管理器元数据（`package.json`、`Cargo.toml`、`pyproject.toml` 等）。

可选配套模板：
- [`templates/NOTICE.template`](./templates/NOTICE.template) — 归属声明模板。
- [`templates/robots.txt.example`](./templates/robots.txt.example) — 自建文档站专用的定向拒爬配置（仅拦截 Anthropic 爬虫）。

---

## 使用前务必知情（不画大饼）

- **源码可见，非 OSI 开源**：任何点名排除特定企业的协议都不符合开源定义（OSD）。GitHub 会显示为 `"Other"`，只认 OSI 白名单的大厂会自动触发人工法务复核。
- **不兼容强传染协议**：无法合并进禁止附加额外限制的强传染项目（如 GPL/AGPL）。
- **切勿越权改写第三方代码协议**：仅对你拥有版权或获准重许可的原创代码使用 `MAL-1.0`，上游依赖须目录隔离并保留原协议。
- **非正式法律意见**：本协议为社区起草的源码可见文本，尚未经过司法终审检验；重大商业维权请咨询执业律师。

---

## 仓库文件导航

| 文件路径 | 用途说明 |
| :--- | :--- |
| [`MAL-1.0.txt`](./MAL-1.0.txt) | **唯一具有法律效力的英文规范正文**（采用者复制为 `LICENSE`） |
| [`translations/MAL-1.0.zh-CN.md`](./translations/MAL-1.0.zh-CN.md) | 非约束性中文参考译文（仅供阅读理解） |
| [`docs/BACKGROUND.zh-CN.md`](./docs/BACKGROUND.zh-CN.md) | 撰写缘由、直接导火索、可核验时间线与设计取舍（[English](./docs/BACKGROUND.md)） |
| [`docs/ADOPTING.zh-CN.md`](./docs/ADOPTING.zh-CN.md) | 接入指南：SPDX 写法、包管理器配置、依赖隔离与欧盟机读拒爬实操（[English](./docs/ADOPTING.md)） |
| [`docs/LEGAL_FAQ.zh-CN.md`](./docs/LEGAL_FAQ.zh-CN.md) | 给程序员、闭源公司、开源大模型团队与法务的排雷答疑（[English](./docs/LEGAL_FAQ.md)） |
| [`docs/ENFORCEMENT.zh-CN.md`](./docs/ENFORCEMENT.zh-CN.md) | 维权实操手册：发现 Anthropic 违约怎么固证、发 DMCA 与走欧盟投诉（[English](./docs/ENFORCEMENT.md)） |
| [`templates/`](./templates/) | `NOTICE.template` 与定向 `robots.txt.example` |
| [`CHANGELOG.zh-CN.md`](./CHANGELOG.zh-CN.md) | 版本变更日志（[English](./CHANGELOG.md)） |

---

## 贡献与异议反馈

- **欢迎建设性 PR**：欢迎提交文档完善、其他语种非约束性参考译文（`translations/`）、接入模板优化，或针对未来版本（`MAL-1.1+`）的有理有据改进提案。
- **拒绝无意义及背离初衷的 PR**：**不接受**无理由、不合理或违背本许可核心初衷（如试图软化对 Anthropic 的排除边界、或给无辜旁观者增加合规负担）的 PR，此类 PR 将直接关闭。
- **有强烈异议请先提 Issue**：如果你对条款设计有强烈反对意见、发现潜在法律漏洞，或希望讨论协议正文的实质性改动，请**先提 Issue 公开讨论**，达成共识后再提 PR。
- **版本稳定性原则**：已发布的 `MAL-1.0.txt` 不做原地实质性篡改，以保障所有采用者引用的文本确定性；被采纳的条款级改动将合并至下一版本号。
