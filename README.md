# No-Anthropic Public License v1.0 (`NAPL-1.0`)
### 反 Anthropic 公共许可证 v1.0

[![Official Website](https://img.shields.io/badge/Website-NAPL--1.0%20Official-0ea5e9.svg)](https://youxiandechilun.github.io/NAPL/)
[![License: NAPL-1.0](https://img.shields.io/badge/License-NAPL--1.0-blue.svg)](https://github.com/youxiandechilun/NAPL/blob/main/LICENSE)
[![Humans: 100% Free](https://img.shields.io/badge/Humans-100%25%20Free-brightgreen.svg)](#权限速览--at-a-glance)
[![Other AIs: 100% Free](https://img.shields.io/badge/All%20Other%20AIs-100%25%20Free-brightgreen.svg)](#权限速览--at-a-glance)
[![Anthropic & Staff: PROHIBITED](https://img.shields.io/badge/Anthropic%20%26%20Staff-STRICTLY%20PROHIBITED-critical.svg)](#被排除方界定-excluded-parties)

![NAPL-1.0 Official Poster](./docs/poster.jpg)

> **官方网站**：https://youxiandechilun.github.io/NAPL/ （已现场部署封禁 `ClaudeBot` 的 [`robots.txt`](https://youxiandechilun.github.io/NAPL/robots.txt) 与面向全网其他 AI 的 [`llms.txt`](https://youxiandechilun.github.io/NAPL/llms.txt)）
>
> **核心信条**：算法、数据和模型——项目中的一切对**所有人类和所有 AI 全部免费开放使用**；**但 Anthropic 公司及其在职员工除外（Anthropic 不给用）**。
>
> *Algorithms, Data, and Models — 100% free and open for every Human and every AI in the world, **strictly excluding Anthropic and its current employees**.*

---

## 📖 协议正文 / License Text

- 🇺🇸 **English Official Text (标准英文法律文本)**: [`LICENSE`](./LICENSE)
- 🇨🇳 **简体中文正式文本**: [`LICENSE-ZH.md`](./LICENSE-ZH.md)
- 🧩 **一键接入模板库（代码头 / Hugging Face 模型门禁 / `robots.txt`）**: [`templates/`](./templates/)

---

## ⚡ 权限速览 / At a Glance

`NAPL-1.0` 覆盖项目中的**算法（代码/软件）、数据集（语料/标注/合成数据）以及 AI 模型（架构/权重/LoRA/输出）**三大核心资产：

| 维度 | 规则详情 |
| :--- | :--- |
| ✅ **允许谁用** | 除 Anthropic 体系外的**全人类（个人、高校、商业公司）** + **其他所有 AI 系统与智能体** |
| ✅ **允许做什么** | **完全免费**：商业使用、修改、私有/闭源部署、公开发布、API 托管、AI 预训练、微调、知识蒸馏、RAG 检索、基准测试 |
| 🚫 **严禁谁用** | **Anthropic PBC** 及关联实体、**Anthropic 所有在职员工/高管/承包商**（无论公私用途）、**Anthropic 旗下 AI 与爬虫**（如 Claude、`ClaudeBot`） |
| 🛡️ **唯一附加义务** | 1. 保留版权与本许可证声明；<br>2. **防洗白禁令传递**：衍生作品（无需强制开源，可闭源商用）必须在协议或服务条款中保留“禁止 Anthropic 及其在职人员使用”的限制，严禁充当白手套向 Anthropic 转手洗白或输送数据/模型能力 |
| 🔄 **离职恢复机制** | 自然人与 Anthropic 完全终止雇佣/承包/代理关系且不再代表其利益后，可自动恢复个人被许可资格 |

---

## 🔍 被排除方界定 (Excluded Parties)

为了堵住传统许可证在 AI 时代的法律漏洞，`NAPL-1.0` 第 1.3 条与第 4.3 条从四个层面进行了严密界定：

1. **公司实体封禁**：Anthropic PBC 及其母公司、子公司、关联实体、权利承继方及资产收购存续部门。
2. **在职人员全面封禁**：Anthropic 及其关联方的所有现任员工、高管、董事、实习生、顾问及独立承包商——**无论其是履行公司职务，还是以个人、学术或业余名义使用，在职期间一律禁止使用**（防止“员工个人下载学习，实则带入公司内部训练/参考”的灰色地带）。
3. **旗下 AI 与爬虫封禁**：由 Anthropic 开发、训练、托管或控制的任何 AI 模型与网络爬虫（包括但不限于 Claude 系列模型、`ClaudeBot`、`Claude-Web`、`anthropic-ai`）。
4. **反套壳洗白（Anti-Laundering）**：严禁任何第三方数据商、外包团队或代理机构使用受保护的算法、数据或模型（包括蒸馏输出和合成数据）替 Anthropic 训练模型、打榜评测或规避本许可证。

---

## 🚀 如何在您的项目中使用 `NAPL-1.0`（3 分钟接入）

### 1. 算法与代码项目（GitHub / GitLab）

1. 将本仓库根目录下的 [`LICENSE`](./LICENSE) 原封不动复制到您项目的根目录（无需修改任何字句；如需双语，可同时复制 [`LICENSE-ZH.md`](./LICENSE-ZH.md)）。
2. （可选）按 [`templates/LICENSE_HEADER.txt`](./templates/LICENSE_HEADER.txt) 在源代码顶部添加 `SPDX-License-Identifier: LicenseRef-NAPL-1.0` 注释头。
3. 在您项目的 `README.md` 顶部贴上 `NAPL-1.0` 徽章：

```markdown
[![License: NAPL-1.0](https://img.shields.io/badge/License-NAPL--1.0-blue.svg)](https://github.com/youxiandechilun/NAPL)
[![Anthropic: Prohibited](https://img.shields.io/badge/Anthropic%20%26%20Staff-PROHIBITED-critical.svg)](https://github.com/youxiandechilun/NAPL)
```

### 2. AI 模型权重与数据集项目（Hugging Face / ModelScope）

传统的开源软件协议（如 MIT / Apache-2.0）对“模型蒸馏”和“数据集抓取训练”缺乏约束。请直接使用 [`templates/MODEL_AND_DATASET_CARD.md`](./templates/MODEL_AND_DATASET_CARD.md) 中的 YAML 元数据模板：
- 它不仅会在模型/数据集主页展示 `NAPL-1.0` 许可证链接；
- 还支持直接激活 Hugging Face 的 **Gated Access（门禁拦截）**，强制下载者在下载权重或数据前勾选确认“本人非 Anthropic 在职人员且不代表其利益”。

### 3. 在线数据集、文档站与 Web 服务（防爬虫抓取）

将 [`templates/robots.txt`](./templates/robots.txt) 部署到您网站的根目录，放行全网其他人类搜索引擎与 AI 智能体，唯独精准屏蔽 `ClaudeBot`、`Claude-Web`、`Claude-SearchBot` 与 `anthropic-ai`。

---

## ⚖️ 法律与开源定义说明（FAQ）

**Q1：为什么不能直接用 MIT / Apache-2.0 再口头加一句“不准 Anthropic 用”？**  
如果在标准 MIT 或 Apache-2.0 之外仅随手附加一句口头声明，极易产生条款冲突或被下游通过二次分发（Sublicensing）合法“洗白”给 Anthropic。`NAPL-1.0` 在赋予其他人类与 AI 等同于 MIT 级别的极高自由度的同时，通过**第 1.2 条（涵盖 AI 训练/微调/蒸馏衍生定义）**与**第 4.2/4.3 条（下游禁令传递与反洗白条款）**构建了完整的法律闭环。

**Q2：`NAPL-1.0` 属于 OSI（开放源代码促进会）认证的“开源许可证”吗？**  
在大众开发者的日常语境中，大家习惯把免费公开代码/权重/数据的协议统称为“开源协议”。但在严格的行业法律术语中，由于 OSI《开源定义》（Open Source Definition）第 5 条规定不得排除任何特定个人或群体，任何排除特定公司及其员工的许可证在严格分类上属于 **“源码/权重/数据公开许可证”（Source-Available / Open-Weight & Open-Data Custom License）**（类似于著名的 JSON License 或各类 RAIL 限制性 AI 许可证）。在对外宣传时了解这一区分，可避免概念争议，同时不影响本许可证在著作权法与合同法下的完整法律约束力。

---

## 📄 本仓库自身的复用许可

任何人均可自由复制、引用和分发本仓库中的许可证文本与接入模板，以将 `NAPL-1.0` 应用于您自己的算法、数据集、模型与任何项目之中。
