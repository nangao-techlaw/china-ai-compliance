# Regulatory Overview / 监管框架详解

> Last updated / 最后更新: 2026-03

## How China Regulates AI / 中国如何监管AI

China does not yet have a single AI law — one is in the works, but no timeline has been confirmed. In the meantime, AI is governed by a stack of existing laws, regulations, and standards that layer on top of each other.

中国目前没有一部统一的AI法（正在立法进程中，时间表未定）。现阶段，AI受到一系列已有法律、法规和标准的共同约束，层层叠加。

If you're building an AI product, this means there is no single checklist you can follow. You need to understand **which layers apply to your specific product** and comply with each of them.

如果你在做AI产品，这意味着没有一张万能清单可以照搬。你需要理解**哪些层级适用于你的具体产品**，然后逐一合规。

---

## Layer 1: Three Foundational Laws / 第一层：三部基础法律

Everything in China's AI compliance system traces back to these three laws. They are not AI-specific, but they define the ground rules.

中国AI合规体系的一切都追溯到这三部法律。它们不是专门针对AI的，但定义了基本游戏规则。

### Cybersecurity Law / 网络安全法 (2017)

**In one sentence / 一句话：** If your product is an online service, you're a "network operator" and owe the government baseline security obligations.

如果你的产品是一个在线服务，你就是"网络运营者"，必须履行基本的安全义务。

**What this means for AI builders / 对AI产品的影响：**

- You must implement security management systems, incident response plans, and user real-name verification / 你需要建立安全管理制度、应急预案、用户实名认证
- Log retention: at least 6 months / 日志留存不少于6个月
- If your product gets designated as Critical Information Infrastructure (CII), much stricter rules kick in — data must stay in China, security reviews become mandatory, procurement gets audited / 如果被认定为关键信息基础设施，要求大幅升级——数据必须留在国内、必须通过安全审查、采购受审计

### Data Security Law / 数据安全法 (2021)

**In one sentence / 一句话：** All data must be classified by importance. "Important data" gets special treatment. Moving data out of China triggers reviews.

所有数据必须分级。"重要数据"有额外保护要求。数据出境需要审查。

**What this means for AI builders / 对AI产品的影响：**

- Your training data might include "important data" (重要数据) — if so, you face enhanced security obligations and cannot freely transfer it abroad / 你的训练数据可能包含"重要数据"——如果是，你面临加强的安全义务，且不能自由传输到境外
- Buying or trading data for training purposes must comply with lawful transaction rules / 为训练目的采购或交易数据需合规
- Cross-border data transfer triggers a security assessment process / 数据出境触发安全评估流程

### Personal Information Protection Law (PIPL) / 个人信息保护法 (2021)

**In one sentence / 一句话：** China's GDPR. If your AI touches personal data — collecting it, training on it, or making decisions with it — PIPL applies.

中国版GDPR。只要你的AI涉及个人数据——收集、训练、或用它做决策——PIPL就适用。

**What this means for AI builders / 对AI产品的影响：**

- **Automated decision-making (Art. 24):** If your AI makes decisions that significantly affect users (recommendations, pricing, credit scoring), users have the right to an explanation and the right to opt out / **自动化决策（第24条）：** 如果你的AI做出显著影响用户的决策（推荐、定价、信用评分），用户有权要求说明并有权拒绝
- **Sensitive personal info (Art. 28-32):** Processing biometric data (face, voice, fingerprint), location, financial info, health data, or minors' data requires separate consent + a mandatory Personal Information Protection Impact Assessment (PIA) / **敏感个人信息（第28-32条）：** 处理生物特征（人脸、声纹、指纹）、位置、金融、健康数据或未成年人数据，需单独同意 + 强制做个人信息保护影响评估
- **Cross-border transfer (Art. 38-39):** Three paths to legally send personal data abroad — security assessment, standard contractual clauses, or certification / **跨境传输（第38-39条）：** 合法向境外传输个人信息的三条路——安全评估、标准合同、认证
- **PIA requirement (Art. 55):** Mandatory before processing sensitive personal info, using AI for automated decision-making, or transferring data abroad / **影响评估义务（第55条）：** 处理敏感信息、自动化决策、数据出境之前必须做PIA

---

## Layer 2: Four AI-Specific Regulations / 第二层：四部AI专项规章

These are the regulations that directly create compliance obligations for AI products. They were issued one after another, each adding new requirements. They overlap — a single product can be subject to multiple regulations at the same time.

这四部规章直接为AI产品创设了合规义务，按时间顺序依次出台，逐层叠加要求。它们有重叠——一个产品可以同时受多部法规约束。

### ① Algorithm Recommendation Regulation / 算法推荐管理规定 (2022.03)

**Created:** Algorithm filing (算法备案)

**创设制度：** 算法备案

**Scope:** Covers five types of algorithm technologies — personalized recommendation, generation/synthesis, ranking/curation, search/filtering, and scheduling/decision-making. Despite the name ("algorithm *recommendation*"), it goes far beyond recommendation systems.

**适用范围：** 覆盖五类算法技术——个性化推送、生成合成、排序精选、检索过滤、调度决策。虽然名称叫"算法*推荐*管理规定"，但范围远不止推荐系统。

**Who must file / 谁需要备案：** Any service provider using the above technologies AND serving the public with "public opinion attributes or social mobilization capability." In practice, this threshold is interpreted broadly — if your service is available to the general public, you likely need to file.

使用上述技术且面向公众提供服务、具有"舆论属性或社会动员能力"的服务提供者。实践中这个门槛被解释得很宽——只要你的服务面向公众开放，大概率需要备案。

**Key rules / 关键要求：**

- File within 10 working days of launch / 上线后10个工作日内备案
- Disclose algorithm basics to users (principles, purpose, mechanism) / 向用户公开算法基本原理、目的、运行机制
- Provide option to turn off algorithmic recommendations / 提供关闭算法推荐的选项
- No algorithmic discrimination (e.g. price discrimination / "big data price gouging") / 禁止算法歧视（如大数据杀熟）
- Special protections for minors and platform workers / 对未成年人和平台劳动者的特别保护

**Penalty / 处罚：** Warning → rectification order → fine ¥10K–100K → service suspension

未备案后果：警告 → 责令改正 → 1-10万罚款 → 暂停服务

### ② Deep Synthesis Regulation / 深度合成管理规定 (2023.01)

**Created:** Obligations for deep synthesis services (AI face-swapping, voice synthesis, virtual humans, etc.)

**创设制度：** 深度合成服务的合规义务（AI换脸、语音合成、虚拟人等）

**Scope:** Technologies that generate or edit text, speech, facial features, biometric data, and similar content using deep learning, GANs, or equivalent techniques.

**适用范围：** 使用深度学习、GAN等技术生成或编辑文本、语音、人脸、生物特征等内容的技术。

**Key rules / 关键要求：**

- Distinguishes "service providers" (提供服务的) from "technology supporters" (提供技术支持的) — different obligations for each / 区分"服务提供者"和"技术支持者"——义务不同
- Must prominently label content that may cause public confusion / 可能导致公众混淆的内容必须显著标识
- Real-name identity verification for users / 用户实名认证
- Individual consent required for using someone's face or voice / 使用他人人脸或声音需本人单独同意
- Training data must be from lawful sources with proper annotation rules / 训练数据须来源合法并有标注规则

**Relationship to algorithm filing / 与算法备案的关系：** Deep synthesis services with public opinion attributes must ALSO complete algorithm filing under Regulation ①. The two stack.

具有舆论属性的深度合成服务需要**同时**按照规定①完成算法备案。两者叠加。

### ③ GenAI Services Regulation / 生成式AI管理暂行办法 (2023.08)

**Created:** Model filing (大模型备案) and model registration (大模型登记)

**创设制度：** 大模型备案和大模型登记

**Scope:** Generative AI services that produce text, images, audio, video, or other content and are available to the public in China.

**适用范围：** 面向中国境内公众提供的、能够生成文本、图片、音频、视频等内容的生成式AI服务。

**Two tracks / 两条路径：**

| | 大模型备案 Model Filing | 大模型登记 Model Registration |
|---|---|---|
| **For whom / 适用于** | You built your own model / 自研模型 | You call a filed model's API / 调用已备案模型API |
| **Review level / 审批层级** | National CAC via provincial CAC / 国家网信办（经省级） | Provincial CAC / 省级网信办 |
| **Key materials / 核心材料** | Application, security assessment report (often 100+ pages), training data rules, keyword blocklist, test sets / 申请表、安全评估报告（通常100+页）、语料规则、关键词库、测试题集 | Application, service description, called model's filing number, security commitments / 申请、服务说明、所调用模型的备案号、安全承诺 |
| **Complexity / 复杂度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Timeline / 周期** | 3-6+ months / 3-6个月+ | 1-3 months / 1-3个月 |

**Not exempt from algorithm filing / 不免除算法备案：** GenAI products must ALSO complete algorithm filing (Regulation ①), because "generation/synthesis" is one of the five covered algorithm types. Most GenAI companies need both.

生成式AI产品还需要**同时**完成算法备案（规定①），因为"生成合成"是五类算法技术之一。大多数生成式AI公司两个都要做。

**Key obligations beyond filing / 备案之外的核心义务：**

- Training data legality — lawful sources, no IP infringement, quality requirements (accuracy, objectivity, diversity) / 训练数据合法性——合法来源、不侵犯知识产权、质量要求（准确性、客观性、多样性）
- Content safety mechanisms — keyword blocking, model filtering, human review, refusal strategies / 内容安全机制——关键词拦截、模型过滤、人工审核、拒答策略
- User complaint and reporting channels / 用户投诉举报渠道
- Ongoing duties — change reporting, periodic re-evaluation / 持续义务——变更报告、定期复评

**Scale:** As of November 2025, 611 GenAI services have completed national filing, 306 have completed local registration — and growing fast.

**规模：** 截至2025年11月，全国611款完成国家级备案，306款完成地方登记——且持续快速增长。

### ④ AI Content Labeling Rules / AI生成合成内容标识办法 (2025.09)

**Created:** Mandatory labeling of all AI-generated content — both explicit (user-visible) and implicit (metadata).

**创设制度：** 所有AI生成内容的强制标识——显式（用户可见）和隐式（元数据）。

**Companion standard:** GB 45438-2025 (mandatory national standard, effective same date)

**配套标准：** GB 45438-2025（强制性国家标准，同日生效）

**Who must do what / 各主体义务：**

| 主体 Who | 义务 Obligation |
|---|---|
| AI服务提供者 AI service providers | 添加显式标识 + 隐式标识 Add explicit + implicit labels |
| 内容传播平台 Content platforms | 核验隐式标识、检测生成合成痕迹 Verify implicit labels, detect AI content |
| 应用分发平台 App stores | 上架审核时核验标识材料 Check labeling compliance during review |
| 用户 Users | 发布AI内容时主动声明并使用标识功能 Declare and use labeling features when publishing |

**Labeling types / 标识类型：**

| 内容 Content | 显式 Explicit (user-visible) | 隐式 Implicit (metadata) |
|---|---|---|
| 文本 Text | Interface prompt + text marker / 界面提示 + 文末标识 | File metadata / 文件元数据 |
| 图片 Image | Corner text overlay / 边角提示文字 | Metadata + watermark encouraged / 元数据 + 鼓励水印 |
| 音频 Audio | Start/end voice prompt / 开头结尾语音提示 | Metadata / 元数据 |
| 视频 Video | Start screen + in-play prompt / 起始画面 + 播放提示 | Metadata + watermark encouraged / 元数据 + 鼓励水印 |

**Enforcement is live / 执法已经启动：** CAC has already taken action — apps pulled from stores, official warnings, rectification orders.

网信办已经出手——有APP被下架、被约谈、被责令整改。

**Prohibited / 禁止行为：** Malicious deletion, alteration, forgery, or concealment of labels.

恶意删除、篡改、伪造、隐匿标识均被禁止。

---

## Layer 3: Technical Standards / 第三层：技术标准

Standards translate regulatory requirements into concrete specs. When you're actually implementing compliance, these are what you follow.

技术标准把法规要求转化为具体的技术规范。实际落地合规的时候，参照的就是这些。

| 标准 Standard | 性质 Type | 内容 What it covers |
|---|---|---|
| GB 45438-2025 | 强制 Mandatory | AI内容标识的具体实现方法——各模态的显式/隐式标识怎么做 Specific implementation of labeling across content types |
| 生成式AI服务安全基本要求 (TC260) | 推荐 Recommended | 写安全评估报告的参考框架——评估什么、怎么评估 Reference framework for security assessment reports |
| 服务提供者编码规则 | 指南 Guidance | 标识体系中服务提供者的编码规则 Coding rules for providers in the labeling system |

---

## What's Coming / 接下来的变化

**Comprehensive AI Law / 综合性人工智能法：** The National People's Congress is working on China's first unified AI law. Drafts have been discussed, but no official timeline. When it arrives, it will sit above all current regulations and likely restructure some obligations.

全国人大正在推进中国首部综合性人工智能法。草案已在讨论中，但无正式时间表。出台后将高于现有所有规章，可能重构部分义务。

**Local AI regulations / 地方AI法规：** Shanghai, Shenzhen, Beijing and others have enacted or are enacting local AI promotion and regulation measures, often with financial incentives (subsidies, compute credits) for companies that complete filing.

上海、深圳、北京等地已出台或正在制定地方AI促进条例和监管措施，通常附带完成备案后的资金激励（补贴、算力券等）。

---

## How These All Fit Together / 这些法规之间的关系

A common source of confusion is that the regulations overlap. Here is how they stack for a typical GenAI product:

让人困惑的是这些法规互相重叠。以下是一个典型生成式AI产品需要同时满足的要求：

```
一个典型的生成式AI产品 / A typical GenAI product
│
├─ 网络安全法 → 安全管理制度、日志留存、实名认证
│  Cybersecurity Law → security systems, log retention, real-name verification
│
├─ 数据安全法 → 训练数据分级、重要数据保护
│  Data Security Law → training data classification, important data protection
│
├─ 个人信息保护法 → PIA、自动化决策告知、敏感信息同意
│  PIPL → PIA, automated decision-making notice, sensitive data consent
│
├─ 算法推荐管理规定 → 算法备案
│  Algorithm Regulation → algorithm filing
│
├─ 深度合成管理规定 → 如涉及换脸/拟声/虚拟人，额外义务
│  Deep Synthesis Regulation → extra obligations if face-swap/voice/virtual humans involved
│
├─ 生成式AI管理暂行办法 → 大模型备案或登记 + 训练数据合规 + 内容安全
│  GenAI Regulation → model filing or registration + training data + content safety
│
└─ AI内容标识办法 → 显式标识 + 隐式标识
   Content Labeling Rules → explicit + implicit labels
```

This is why compliance is not a one-time task — it's a system of overlapping obligations that need to be addressed together.

这就是为什么合规不是一次性的工作——它是一个需要同时处理的重叠义务体系。

---

*This document is part of the [china-ai-compliance](https://github.com/your-username/china-ai-compliance) project. Maintained by [Nan Gao](/README.md#-about-the-author--关于作者).*
