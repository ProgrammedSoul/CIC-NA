<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logos/CIC-NA-white.svg">
  <img src="logos/CIC-NA.svg" width="244" alt="CIC-NA">
</picture>

# CIC-NA — Common Inventions and Creations（不向 Anthropic 授权）

[English](README.md) · [选择许可证](https://programmedsoul.github.io/CIC-NA/#zh) · [复制 Markdown 徽章](badges/README.md) · [标志文件 · SVG 和 DXF](logos/README.md)

**借鉴知识共享（Creative Commons）的许可思路，让创作者向公众分享作品，同时将 Anthropic, PBC 排除在授权范围之外。**

CIC-NA 是一套独立的许可证，适用于图纸、设计文件、电路原理图、艺术作品、文档等各类创作。创作者可以选择是否要求署名、是否允许商用，以及他人能否分享修改版。所有许可证的编号均以 **CIC-NA** 开头，其中 **NA** 代表 **No Anthropic**。

> 本文是项目说明的简体中文译本。各版本的具体授权范围和条件以所链接的英文许可全文为准。

## 为什么发起这个项目

2026 年 12 月 18 日，Anthropic [宣布](https://www.anthropic.com/news/expanding-safeguards-ai-research)，从下一款 Opus 模型开始，默认禁止公众使用该模型开展大语言模型预训练研究，无论研究涉及的模型规模有多大。该公司同时表示，其内部研究模型不受上述限制。

如果一家实验室限制公众使用其模型开展 AI 研究，却对自己的内部研究模型予以豁免，创作者就应当能够在公开分享图纸、设计、原理图和其他作品的同时，选择不向这家实验室授权。

CIC-NA 倡导公平。正如 AI 实验室可以决定他人如何使用其模型，创作者也应当有权决定他人如何使用自己的作品。

## 开源与许可兼容性

**CIC-NA 不是开源许可证。** 即使只排除一家公司，也不符合[《开源定义》第 5 条](https://opensource.org/osd)对个人和群体一视同仁的要求。

对于标准知识共享许可证或 GNU GPL 已经授予的权利，不能再附加 NA 排除条款。这些许可证均禁止对相关权利施加额外限制。详见 [CC BY 4.0 第 2(a)(5)(B) 条](https://creativecommons.org/licenses/by/4.0/legalcode.en)、[GPLv2 第 6 条](https://opensource.org/license/gpl-2.0)和 [GPLv3 第 7、10 条](https://opensource.org/license/gpl-3.0)。

权利人可以[同时提供多种许可供人选择](https://creativecommons.org/faq/)。但如果另一种许可不含 NA 条款，使用者可以选择遵守那份许可，从而不受 NA 条款约束。若希望保留排除效果，请对自己有权授权的内容仅采用 CIC-NA，并清楚标明另有许可的部分。

## 选择许可证

先按是否允许商用、能否分享修改版选定一行，再按是否要求署名选择对应的一列。点击编号即可查看许可全文。所有 12 个版本均允许在许可范围内私下试验，也都要求在分享受许可内容时附上许可声明。

| 允许商用 | 允许分享修改版 | 必须署名 | 署名可选 |
| --- | --- | --- | --- |
| 允许 | 允许 | [`CIC-NA-BY-1.0`](licenses/CIC-NA-BY-1.0.txt) | [`CIC-NA-1.0`](licenses/CIC-NA-1.0.txt) |
| 允许 | 须采用相同许可 | [`CIC-NA-BY-SA-1.0`](licenses/CIC-NA-BY-SA-1.0.txt) | [`CIC-NA-SA-1.0`](licenses/CIC-NA-SA-1.0.txt) |
| 允许 | 不允许 | [`CIC-NA-BY-ND-1.0`](licenses/CIC-NA-BY-ND-1.0.txt) | [`CIC-NA-ND-1.0`](licenses/CIC-NA-ND-1.0.txt) |
| 不允许 | 允许 | [`CIC-NA-BY-NC-1.0`](licenses/CIC-NA-BY-NC-1.0.txt) | [`CIC-NA-NC-1.0`](licenses/CIC-NA-NC-1.0.txt) |
| 不允许 | 须采用相同许可 | [`CIC-NA-BY-NC-SA-1.0`](licenses/CIC-NA-BY-NC-SA-1.0.txt) | [`CIC-NA-NC-SA-1.0`](licenses/CIC-NA-NC-SA-1.0.txt) |
| 不允许 | 不允许 | [`CIC-NA-BY-NC-ND-1.0`](licenses/CIC-NA-BY-NC-ND-1.0.txt) | [`CIC-NA-NC-ND-1.0`](licenses/CIC-NA-NC-ND-1.0.txt) |

- **BY（署名）** 需注明原作者，并说明所做的修改。
- **NC（非商业性使用）** 仅允许出于非商业目的行使所授予的权利。
- **SA（相同方式共享）** 分享修改版时，须对自己的修改部分采用同一版本的许可证。
- **ND（禁止分享修改版）** 可以分享原作，也可以私下修改，但不得公开分享修改版。
- **NA（不向 Anthropic 授权）** 排除 Anthropic、许可条款所界定的关联实体，以及代表其行事的人员。

**为什么同时保留 NC 和 NA？** NC 关注使用目的，NA 关注使用者及其代表的对象。即使某项研究属于非商业用途，Anthropic 也不会因此获得授权。

你可以公开发布设计，也可以自行选择工具开展独立工作。这两种行为都不会赋予 Anthropic 为自身用途收集该设计的权利。

## 示例：发布一款 3D 打印灯罩

假设你要发布一个带浮雕的灯罩模型、一份图文装配指南，以及一份供应商提供的规格书。你允许他人打印并出售灯罩，要求注明原作者，并要求他人在分享修改版时沿用相同的许可条款。

将 [CIC-NA-BY-SA-1.0](licenses/CIC-NA-BY-SA-1.0.txt) 保存为 `LICENSE.txt`，并在项目中附上类似下面的声明。

```text
浮雕灯罩，第 2 版 — © 2026 [创作者]
灯罩模型及图文装配指南采用 CIC-NA-BY-SA-1.0 许可。
完整条款见 LICENSE.txt。供应商的规格书不在本许可范围内。
```

在项目的 README 中，可以把对应的 [Markdown 徽章](badges/README.md)放在许可声明旁边。

[![CIC-NA-BY-SA-1.0](https://raw.githubusercontent.com/ProgrammedSoul/CIC-NA/main/badges/CIC-NA-BY-SA-1.0.svg)](https://github.com/ProgrammedSoul/CIC-NA/blob/main/licenses/CIC-NA-BY-SA-1.0.txt)

打印服务商可以把署名和许可信息印在随包装附送的说明卡上。制作者可以私下试验新的浮雕图案。若要分发修改后的灯罩，则须注明原作者、说明改动，并按相同条款授权自己的修改部分。CIC-NA 不要求公开 CAD 文件。

## 许可声明的适用范围

请仅对你有权授权的内容采用 CIC-NA。先前已经授予的许可继续有效，第三方作品仍按原有条款使用。许可声明不能将公有领域的内容重新纳入保护，也不能排除法律规定的例外情形。

**专利权需另行处理。** 获准复制图纸，并不意味着获准实施图纸中涉及的专利。反过来，图纸的著作权也未必能限制他人制造图中所示的机械结构。参见[美国版权局关于实用品的说明](https://www.copyright.gov/register/va-useful.html)。

## 关于本项目

组合不同许可条件的思路来自[知识共享](https://creativecommons.org/)。排除 Anthropic 的构想来自 [The Shop 的 MITNC](https://github.com/the-shop/mitnc)。CIC-NA 由本项目独立编写和维护。上述致谢不表示存在隶属关系、获得背书或许可证相互兼容。

本仓库的原创内容采用 [CIC-NA-1.0](LICENSE) 许可。你可以原样复制所选的许可证，用于发布自己的作品。如修改许可条款，请使用不同的编号。这些模板尚未经律师审阅。

本仓库在多个未披露名称的非 Anthropic AI 的协助下创建。
