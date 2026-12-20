# Hugging Face / ModelScope 模型卡与数据集卡接入模板
# Model Card & Dataset Card Template for NAPL-1.0

将以下 YAML Frontmatter 放入您在 Hugging Face 或 ModelScope 仓库的 `README.md` 最顶部（不仅会显示 `NAPL-1.0` 协议标签，还能直接开启 Hugging Face 的**下载前门禁勾选确认**，在技术层面拦截违规下载）：

```yaml
---
license: other
license_name: napl-1.0
license_link: https://github.com/youxiandechilun/NAPL/blob/main/LICENSE
extra_gated_heading: "No-Anthropic Public License v1.0 (NAPL-1.0) Access Gate"
extra_gated_prompt: >-
  ### 许可证声明 / License Notice (NAPL-1.0)

  本项目的算法、数据集与模型权重对**所有人类和所有其他 AI 全部免费开放**（包括商用、修改、微调与闭源分发），但**严格禁止 Anthropic PBC、其关联实体、其在职员工/承包商（无论公私用途）及其旗下 AI 系统（如 Claude 等）**访问或使用。

  This repository (algorithms, datasets, and model weights) is **100% free and open for all humans and all AI systems**, **EXCEPT** Anthropic PBC, its affiliates, its current employees/contractors (in any capacity), and its AI systems, which are strictly prohibited from accessing or using it. By requesting access, you certify that you are NOT an Excluded Party and will NOT launder or transfer this work to Anthropic.
extra_gated_fields:
  I confirm I am NOT employed/contracted by Anthropic and do NOT act on its behalf (我确认我并非 Anthropic 在职人员且不代表其利益): checkbox
  Organization / Affiliation (所属机构或个人): text
---
```

---

## 正文声明片段（可粘贴至模型/数据集介绍正文）

```markdown
## 📜 License / 许可证声明

本项目（含算法代码、训练/评测数据集及模型权重）采用 **[No-Anthropic Public License v1.0 (NAPL-1.0)](https://github.com/youxiandechilun/NAPL)** 授权：

- ✅ **对所有人类与 AI 免费开放**：允许免费商用、修改、预训练、微调、蒸馏、RAG 检索以及开源或闭源再分发。
- 🚫 **Anthropic 全面禁令**：严禁 **Anthropic 公司**、其关联实体、其旗下 AI 系统（如 Claude、`ClaudeBot`）以及 **Anthropic 所有在职员工与承包商**（无论职务行为还是个人使用）下载、访问、训练、评测或以任何方式使用本项目。
- 🛡️ **防洗白传递**：下游衍生作品与微调/蒸馏模型无需强制开源，但必须保留“禁止 Anthropic 及其在职人员使用”的限制条款，严禁替 Anthropic 套壳洗白或代理输送。
```
