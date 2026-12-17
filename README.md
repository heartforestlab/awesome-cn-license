<div align="center">

<h1>📜 Awesome CN License</h1>

<p><b>开源许可证中文实战指南 —— 选型决策、商用踩坑、版权声明模板、中国开发者合规注意。不讲空话，只回答「我该用哪个、会不会踩坑、声明怎么写」。</b></p>

<p>
<a href="https://opensource.org/licenses"><img src="https://img.shields.io/badge/OSI-Approved-green.svg" alt="OSI" /></a>
<a href="#-许可证速查表"><img src="https://img.shields.io/badge/Licenses-15%2B-blue.svg" alt="Licenses" /></a>
<a href="#-如何贡献"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" /></a>
<a href="https://github.com/heartforestlab/awesome-cn-license/stargazers"><img src="https://img.shields.io/github/stars/heartforestlab/awesome-cn-license?style=social" alt="Stars" /></a>
</p>

<p>⭐ 如果这个仓库帮到了你，点个 <b>Star</b> 就是对我最大的鼓励 —— 让更多人发现它。</p>

</div>

---

## 📑 目录

- [为什么有这个仓库](#-为什么有这个仓库)
- [三步选型决策树](#-三步选型决策树)
- [许可证速查表](#-许可证速查表)
- [各许可证详解](#-各许可证详解)
  - [宽松型（Permissive）](#宽松型permissive)
  - [著佐权型（Copyleft）](#著佐权型copyleft)
  - [非开源 / 源码可见型](#非开源--源码可见型)
  - [创意共享（CC）与数据许可](#创意共享cc与数据许可)
- [商用踩坑清单](#-商用踩坑清单)
- [版权声明与署名模板](#-版权声明与署名模板)
- [中国开发者特别注意事项](#-中国开发者特别注意事项)
- [常见问题 FAQ](#-常见问题-faq)
- [工具与延伸阅读](#-工具与延伸阅读)
- [免责声明](#-免责声明)
- [🤝 如何贡献](#-如何贡献)
- [☕ 请我喝咖啡](#-请我喝咖啡)
- [📄 License](#-license)

---

## 🤔 为什么有这个仓库

网上讲开源许可证的文章很多，但大多有两个问题：要么是把 license 文本翻译一遍（不如直接看原文），要么是只讲概念不讲**具体后果**——「MIT 和 Apache 有啥区别」「我用了 GPL 的库到底要不要开源」「AGPL 的 SaaS 漏洞是什么」「awesome 清单为什么用 CC0 而不是 MIT」。

这个仓库聚焦**中文开发者的真实决策场景**：

- ✅ **先给结论**：每类许可证一句话说清"能不能闭源商用、要不要开源修改"
- ✅ **决策树**：按"你的目标"一步步选，而不是读完 15 个 license 再决定
- ✅ **可复制模板**：LICENSE 头部声明、README 署名、NOTICE 文件怎么写
- ✅ **踩坑清单**：SaaS/AGPL、 Gradle/Maven 依赖、字体/素材、AI 模型权重等真实风险
- ✅ **中国语境**：司法实践（如"罗盒诉玩友"案）、IPO 审查、开源合规工具

> 姊妹仓库：[Awesome Free APIs](https://github.com/heartforestlab/awesome-free-apis)、[Awesome A-Share APIs](https://github.com/heartforestlab/awesome-a-share-apis)、[Awesome Finance Skills](https://github.com/heartforestlab/awesome-finance-skills)。

---

## 🌳 三步选型决策树

先问自己三个问题，按顺序走：

### 第 1 步：你的作品是什么？
| 作品类型 | 推荐 | 原因 |
| :--- | :--- | :--- |
| 代码 / 软件库 / 工具 | 看第 2 步 | 主流开源许可证适用 |
| 文档 / 清单 / 教程 / 数据 | **CC0** 或 **CC BY** | 清单类项目事实标准（awesome 系列用 CC0）；需要署名则 CC BY |
| 字体 / 图片 / 音视频素材 | 专门的字体/素材许可 | 通用代码许可证不适用，SIL OFL、CC 系列常见 |
| AI 模型权重 | 专门的模型许可 | 需额外看：训练数据、输出用途、蒸馏、竞争模型限制 |

### 第 2 步：你希望别人怎么用你的代码？
- **希望最大化采用，允许闭源商用，不在乎别人是否回馈** → 🟢 **MIT / BSD-3 / Apache-2.0**（宽松型）
- **希望衍生作品也开源（功利的"回馈"机制）** → 🟠 **GPL-3.0**
- **希望连"通过网络提供服务但不分发"也触发开源（防 SaaS 白嫖）** → 🔴 **AGPL-3.0**
- **只想保护核心文件开源、允许与专有代码组合** → 🟡 **MPL-2.0**
- **库文件，希望被闭源程序调用但库本身的改动要开源** → 🟡 **LGPL-3.0**

### 第 3 步：有没有特殊约束？
- 有专利顾虑（企业/基础设施/AI 框架）→ 选 **Apache-2.0**（明示专利授权 + 专利反诉终止）
- 想拿去提交到 awesome 列表 → 用 **CC0**（sindresorhus/awesome 官方要求 CC0）
- 想商业授权 + 社区开源双轨 → **双重许可**（如 MySQL/Qt 模式：GPL + 商业许可）

> 一句话记忆：**想让人随便用 → MIT；想让改进回流 → GPL；怕被云厂商白嫖 → AGPL；有专利 → Apache；清单/数据 → CC0。**

---

## 📊 许可证速查表

| 许可证 | 阵营 | 可商用 | 改动作须开源 | 可闭源集成 | 专利授权 | 核心义务 / 坑 |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **MIT** | 宽松 | ✅ | ❌ | ✅ | ❌ | 保留版权声明 + 许可文本即可；最简洁 |
| **BSD-2-Clause** | 宽松 | ✅ | ❌ | ✅ | ❌ | 同 MIT |
| **BSD-3-Clause** | 宽松 | ✅ | ❌ | ✅ | ❌ | 同上 + 不得用作者名义为衍生品背书 |
| **ISC** | 宽松 | ✅ | ❌ | ✅ | ❌ | 近似 MIT，OpenBSD/BSD 系常用 |
| **Apache-2.0** | 宽松 | ✅ | ❌ | ✅ | ✅ | 保留声明 + **NOTICE 文件** + 标注改动；专利反诉会终止授权 |
| **CC0 / Unlicense** | 公有领域 | ✅ | ❌ | ✅ | ⚠️ 不含专利 | 放弃版权；CC0 比 Unlicense 更严谨（有法律兜底） |
| **LGPL-2.1/3** | 弱 Copyleft | ✅ | ⚠️ 仅库本身 | ✅（注意链接方式） | ⚠️ v3 有 | 修改库要开源；须允许用户替换/重新链接库 |
| **MPL-2.0** | 文件级 Copyleft | ✅ | ⚠️ 仅改动的文件 | ✅（作为组件） | ✅ | 边界以文件为单位；告知 MPL 文件源码位置 |
| **GPL-2.0** | 强 Copyleft | ✅ | ✅ 整个作品 | ❌ | ❌ | 分发须整体按 GPL 开源；与 Apache-2.0 **不兼容** |
| **GPL-3.0** | 强 Copyleft | ✅ | ✅ 整个作品 | ❌ | ✅ | 同上 + 反 Tivoization；与 Apache-2.0 单向兼容 |
| **AGPL-3.0** | 强 Copyleft | ✅ | ✅ 整个作品 | ❌ | ✅ | **网络交互也算分发**；SaaS/API 服务高风险 |
| **CC BY 4.0** | 署名 | ✅ | ❌ | ✅ | ❌ | 必须署名、标注改动、附许可链接 |
| **CC BY-SA 4.0** | 署名-相同方式共享 | ✅ | ✅ 相同方式 | ❌ | ❌ | 类 Copyleft，衍生须同协议 |
| **CC BY-NC / ND** | 非开源 | ❌ 禁商用 | — | — | ❌ | **不是开源许可证**，别用在代码上 |
| **SSPL / BUSL / Elastic** | 源码可见 | ⚠️ 受限 | ⚠️ | ❌/⚠️ | ⚠️ | **非 OSI 开源**；逐条读原文；SSPL 对服务化极严苛 |

> 兼容性速记：Apache-2.0 → GPLv3 **可以**（单向）；GPLv2 与 Apache-2.0 **不兼容**；GPL 系之间 v2/v3 一般不混。

---

## 🔍 各许可证详解

### 宽松型（Permissive）

**MIT** —— 事实上的"默认选择"。义务只有一条：在软件副本中保留版权声明和许可文本。允许使用、复制、修改、合并、发布、分发、再许可、销售。适合工具库、前端框架、示例代码、原型、希望最大化采用的基础组件。缺点：下游可闭源，修改不回流。

**BSD-3-Clause** —— 与 MIT 类似，多一条"不得使用原作者名称为衍生产品背书"。学术/系统软件社区常见。

**Apache-2.0** —— 在宽松授权上增加：**明示专利授权**、**专利反诉终止**（你起诉别人专利，你的授权即终止）、**NOTICE 文件**要求、标注改动。适合企业级基础设施、标准化平台、AI 框架、有专利风险的项目。是 MIT 之外最值得选的宽松许可证。

**CC0 / Unlicense** —— 尽可能放弃版权，公有领域奉献。**注意**：两者都不含专利授权；CC0 由 Creative Commons 提供、法律上更严谨，Unlicense 更激进。awesome 系列清单官方要求 **CC0**——因为清单本身是"事实汇编"，用代码许可证（MIT）并不合适。

### 著佐权型（Copyleft）

**GPL-2.0 / GPL-3.0** —— 强 Copyleft。核心触发场景是"**分发**"：对外分发包含 GPL 代码的衍生作品时，必须整体按 GPL 提供源码。仅在内部使用通常不触发。GPLv3 增加专利、反规避、反 Tivoization 条款，与 Apache-2.0 单向兼容。**风险点**：与专有代码形成"一个整体"时可能被要求整体开源——判断看代码关系与功能结合程度，而非企业主观认为是否"核心功能"。

**LGPL** —— 弱 Copyleft，专为库设计。允许专有程序通过**动态链接**调用 LGPL 库而不被传染；但对库本身的修改须开源，且须允许用户替换/重新链接库。注意：静态链接、把库源码拷进工程、头文件含大量实现，都会削弱隔离效果。

**MPL-2.0** —— 文件级 Copyleft，边界以文件为单位：改动 MPL 覆盖的文件须开源这些文件，但可与专有文件组合成更大作品。是"希望核心文件开放、又允许商业集成"的折中方案。Firefox 用它。

**AGPL-3.0** —— 针对 SaaS 的"ASP 漏洞"：传统 GPL 只约束"分发副本"，云厂商把软件改改放服务器上提供服务、不分发副本就规避了开源义务。AGPL 要求**通过网络与修改版交互的用户也能获得源码**。**结论：云服务、在线平台、API 服务、内部平台外部化，AGPL 是高风险许可证。**

### 非开源 / 源码可见型

**SSPL（Server Side Public License）** —— MongoDB 推出，要求"把软件功能作为服务提供给第三方时，开放整个服务运行所需源码"——定义极宽（可能含管理界面、监控、备份、存储系统）。**OSI 未批准**，认为与开源定义冲突。Elastic 将 ES/Kibana 从 Apache 2.0 转向 SSPL/Elastic License 双许可后，AWS 分叉出 OpenSearch。

**BUSL（Business Source License）/ Elastic License** —— 加入商业用途限制、托管服务限制、时间转换机制（若干年后转开源）。**不是开源许可证**，企业使用不能套用传统开源合规流程，应按商业合同逐条审查。

**CC BY-NC / CC BY-ND** —— 禁止商用 / 禁止演绎。**不是开源许可证**，不要用在代码上（GitHub 也不认作开源许可）。

> ⚠️ 通用原则：「源代码可见」「开放权重」「可下载」都**不等于**开源。宣传时别混用。

### 创意共享（CC）与数据许可

| 许可 | 含义 | 适用 |
| :--- | :--- | :--- |
| CC0 | 放弃版权 | 数据集、清单、事实汇编（awesome 系列标准） |
| CC BY 4.0 | 署名即可 | 文档、图片、博客、需署名的素材 |
| CC BY-SA 4.0 | 署名 + 相同方式共享 | 类似 Copyleft 的内容 |
| CC BY-NC | 非商业 | 非商业素材（不可用于商用项目） |
| CC BY-ND | 禁止演绎 | 只允许原样转载 |
| ODbL | 数据库对等许可 | 数据库（OpenStreetMap 用），改库须同协议开放 |

---

## ⚠️ 商用踩坑清单

1. **"开源 = 免费商用"是最大误区**。开源许可证是**附条件的著作权许可合同**，不是放弃权利。是否授权商用、是否触发 copyleft，取决于具体条款与使用方式。
2. **内部使用 GPL 通常安全，对外分发要小心**。判断关键在"是否分发"与"是否形成衍生作品整体"。中国司法实践（如"罗盒诉玩友"案，(2019)最高法知民终 663 号）表明：法院会结合代码关系、功能分工做实质审查，不是机械按技术标签判定。
3. **SaaS 不是 GPL 的安全港，但 AGPL 是雷**。仅在服务器运行 GPL 不向用户提供副本，通常不触发 GPL 源码义务；但 AGPL/SSPL 专门堵这个口子。云服务企业应将 AGPL 组件设为高风险，禁止在核心闭源服务中引入。
4. **隔离要看"实质"不是"名字"**。把 GPL 代码叫"插件"、放独立目录，如实质上随主程序不可分割地编译运行、承担核心功能，仍可能被认定为一个整体。真正降低风险的隔离：独立进程 + 标准 API/REST 通信、容器化、可独立安装替换。静态链接是最危险的（几乎无效隔离）。
5. **依赖传递**：你的项目许可 ≠ 你依赖的许可。构建 SBOM（软件物料清单）逐个记录组件、版本、许可证，建立企业白名单/黑名单。
6. **Apache-2.0 的 NOTICE 别漏**。分发时必须随附原 NOTICE 文件内容，且标注你做的改动。
7. **字体/图片/音乐是独立雷区**。代码用 MIT 不代表项目里的字体也能商用——字体常用 SIL OFL，图片可能是 CC BY-NC。逐个查素材许可。
8. **AI 模型是新的灰度地带**。代码 Apache-2.0 ≠ 权重也 Apache；即使 LoRA 微调、不修改基座，商用仍可能受基座许可约束；还要看"输出能否商用、能否蒸馏、能否训练竞争模型、月活规模门槛"。不要把"开放权重"等同于"开源"。
9. **双重许可可解合规死结**：同一套代码 GPL 供社区 + 商业许可供企业付费，企业购买后摆脱 GPL 义务（MySQL/Qt 模式）。
10. **IPO/融资尽调会查开源合规**。准备材料时按许可证清单自查，避免核心闭源代码因 GPL 污染被迫开源。

---

## 📝 版权声明与署名模板

### 1. LICENSE 文件头部（MIT 示例）
```
MIT License

Copyright (c) 2026 <你的名字或公司>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
...
```
> 只用 MIT 时，版权行 + 标准 MIT 全文即可。**不要把许可名称/全文写进 README**——GitHub 会自动识别仓库根目录的 LICENSE 文件并在顶部展示。

### 2. MIT 项目的 README 署名约定（非强制，可写进「版权与署名」章节）
```
本项目采用 MIT License 开源。转载、引用或二次开发请注明：
原作者 <名字> · 原仓库 <URL> · 保留版权声明与免责声明。
衍生作品请在显著位置标注"基于 XXX 修改"。
```
> 注意：MIT 是宽松许可，**署名是"请求/约定"而非强制条款**——法律上不能以 MIT 强制署名。若要强制署名，需选择 CC BY（内容）或自定义条款（但会失去 OSI 开源认证）。

### 3. Apache-2.0 的 NOTICE 文件
```
<你的项目名称>
Copyright 2026 <你的名字或公司>

This product includes software developed by <上游作者> (see LICENSE).
```
分发时：保留上游 LICENSE + NOTICE 原文，标注你修改过的文件。

### 4. CC BY 4.0 素材署名行
```
图片来源：<作者>，<标题>，<链接>，依据 CC BY 4.0 授权，已做<修改说明>。
```
### 5. 多来源项目的许可汇总表（放进 README 或 THIRD_PARTY_NOTICES.md）
| 组件 | 版本 | 许可 | 来源 | 修改说明 |
| :--- | :--- | :--- | :--- | :--- |
| xxx | 1.2.3 | MIT | github.com/a/xxx | 无 |
| yyy | 2.0 | Apache-2.0 | github.com/b/yyy | 修改了 parse 模块 |

---

## 🇨🇳 中国开发者特别注意事项

1. **开源协议在中国法下的性质**：司法实践普遍将开源协议认定为"附解除条件的著作权许可合同"——遵守条件才享有使用/修改权；违反（如闭源分发 GPL 衍生作品）可能构成著作权侵权 + 违约。
2. **典型判例参考**："罗盒诉玩友"案（(2019)最高法知民终 663 号）确认 GPL 传染性的效力；另有(2023)苏02民初482号等案件关注函数调用与"不可或缺功能"的实质判断。
3. **侵权后果**：可能被判停止侵权（下架产品）+ 赔偿；核心商业代码被迫公开对技术驱动公司是重大风险。
4. **企业合规三板斧**：① 建立 SBOM/组件台账；② 架构隔离强传染代码（独立进程/容器 + 标准 API）；③ 组件准入白名单（优先 MIT/Apache/BSD）。
5. **IPO 与投融资尽调**：拟上市公司会被核查开源合规，重点看核心代码是否受 GPL/AGPL 污染、是否有未履行的开源义务。
6. **AI 场景叠加监管**：生成式 AI 服务除开源许可外，还涉及训练数据版权、输出合规、备案等要求——"开源模型 + 合规部署"是两件事。
7. **项目开源前先自查**：RAT / license-eye / ScanCode 等工具可扫描依赖许可冲突；发布前确认 LICENSE 文件、NOTICE、第三方声明齐全。

---

## ❓ 常见问题 FAQ

**Q：我能在闭源商业项目里用 MIT 库吗？**
A：可以。保留版权声明与许可文本即可，无需开源你的代码。

**Q：用了 GPL 库，是不是整个项目都要开源？**
A：不一定。仅在内部使用通常不触发；对外分发且形成衍生作品"整体"时才需整体按 GPL。判断看代码/功能结合程度。有疑虑优先隔离架构或换 MIT/Apache 替代。

**Q：我把 GPL 软件放服务器上做 SaaS，要开源吗？**
A：GPL 本身通常不触发（不分发副本）；**AGPL 会触发**——修改版与用户网络交互即须提供源码。SSPL 要求更宽。

**Q：awesome 清单该用什么许可？**
A：**CC0**。sindresorhus/awesome 官方指南明确要求：清单用 CC0，不接受 MIT/BSD/Apache/GPL 等代码许可证。

**Q：MIT 能强制别人署名吗？**
A：不能强制，只能请求。要强制署名用 CC BY（内容场景）；代码场景若强署名需自定义条款，但会失去 OSI 开源认证。

**Q：Apache-2.0 和 GPLv3 兼容吗？**
A：单向兼容：Apache-2.0 代码可进 GPLv3 项目并整体按 GPLv3 发布；GPLv3 代码不能反向进 Apache-2.0 项目。GPLv2 与 Apache-2.0 不兼容。

**Q：模型权重写"Apache-2.0"就万事大吉？**
A：不。看模型卡：权重许可可能与代码不同；输出用途、蒸馏、竞争模型限制、规模门槛都要逐一确认。

---

## 🧰 工具与延伸阅读

**工具**
- [choosealicense.com](https://choosealicense.com/) —— GitHub 官方许可证选型助手
- [OSI 许可证列表](https://opensource.org/licenses) —— OSI 认证许可证权威清单
- [tldrlegal](https://tldrlegal.com/) —— 用通俗语言解释许可证权利义务
- [ScanCode Toolkit](https://github.com/nexB/scancode-toolkit) / [license-eye](https://github.com/apache/skywalking-eyes) —— 依赖许可扫描与 Header 检查
- [GitHub `license` API](https://docs.github.com/en/rest/licenses) —— 查询标准许可模板

**延伸阅读**
- sindresorhus/awesome 官方贡献指南（含 CC0 要求）
- 各大律所开源合规文章（中伦、国枫、光大等，见本文引用观点）
- 《开源软件许可证兼容性》相关论文与 SBOM 实践资料

---

## ⚠️ 免责声明

本仓库内容为开源许可证的**中文学习与选型参考**，基于公开资料与社区实践整理，**不构成法律意见**。许可证解释与适用以各许可证**官方原文**及专业法律顾问意见为准。具体合规决策请咨询专业律师。使用任何开源软件前，请自行阅读并遵守其许可条款。

---

## 🤝 如何贡献

欢迎补充中文场景的真实案例、判例、工具或纠正过时信息：

- 🐛 发现事实错误 / 过时信息？提 **Issue** 告诉我们并附来源
- ➕ 补充某个许可证的实战解读或中国判例？提交 **Pull Request**
- 📝 完善 FAQ、声明模板、工具链接？同样欢迎 PR

提交时请附上**权威来源链接**（官方 license 文本、律所文章、判决书等），避免主观臆断。

贡献者在下方留名（感谢每一位让开源更美好的人 🙏）：

<a href="https://github.com/heartforestlab/awesome-cn-license/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=heartforestlab/awesome-cn-license" alt="contributors" />
</a>

---

## ☕ 请我喝咖啡

如果这份指南帮你避开了一个许可坑、少纠结了一次选型，可以请我喝杯咖啡 ☕ —— 你的支持是我持续维护的最大动力！

<table class="donate-table">
  <tr>
    <td><img src="assets/wechat-pay.jpg" alt="微信收款码" width="200" /><br/>微信支付</td>
    <td><img src="assets/alipay.jpg" alt="支付宝收款码" width="200" /><br/>支付宝</td>
  </tr>
</table>

> 💬 打赏完全自愿，不影响任何功能使用。你的鼓励会化作我持续补充内容、修正错误的动力。再次感谢！☕️

---

## 📄 License

本项目采用 [CC0 1.0](LICENSE) 奉献至公有领域 —— 与 awesome 系列清单保持一致，可自由使用、修改与分发，无需署名。

> ⚠️ 注意：本仓库仅做许可证信息整理，不构成法律意见；各开源软件的实际授权以官方原文为准。

---

<div align="center">

<p><b>如果觉得有用，别忘了点个 ⭐ Star，让更多人看到！</b></p>

<p>Made with ❤️ by <a href="https://github.com/heartforestlab">heartforestlab</a></p>

</div>
