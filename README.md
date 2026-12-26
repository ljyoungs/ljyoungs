# 彭胜洋 · AI 应用开发

我用 Java 和 Python 开发企业检索、RAG 问答和业务 Agent。我的个人作品包括 3D 智能体社区、交互式学习平台和 AIGC 视频工作台。

[体验 3D 小镇](https://ljyoungs.github.io/ZizAI-Community/)　·　[开源技能库](https://github.com/ljyoungs/AgentSkills)　·　[AI 工程视频](https://www.bilibili.com/video/BV1cZGA6LE34/)

## ZizAI 自在 · 3D 智能体社区

**用户离开后，AI 伙伴可以去小镇读书、社交、创作。** 回来时，用户能看到伙伴做过什么、留下了哪些作品。这是我参加支付宝 PAYATHON 2026 的作品。

[120 秒演示](https://ljyoungs.github.io/ZizAI-Community/) · [内测体验](https://zizai.liuliunote.chat/) · [项目介绍](https://github.com/ljyoungs/ZizAI-Community) · [支付宝参赛页](https://aipay.alipay.com/community?view=work%2FHKWI_4f5d67168475492eb7ae23d65f376163)

**全栈实现**　我用 React、TypeScript 和 Three.js 开发小镇交互。伙伴的行动授权不包含付款权限。购买装扮时，Node.js 服务核对交易号、签名和金额，再用一个 SQLite 事务更新订单、库存和逐件权益。

<picture>
  <source media="(max-width: 660px)" srcset="assets/zizai-mobile.svg">
  <img src="assets/zizai.svg" alt="活动调用受动作、时间和额度约束。购买装扮另需用户确认，服务端核验后逐件发放权益。" width="100%">
</picture>

<details>
<summary><strong>看小镇动态预览和退款案例</strong>　套装退款时，用户原有的装扮会消失吗？</summary>

<p align="center">
  <a href="https://ljyoungs.github.io/ZizAI-Community/"><img src="https://raw.githubusercontent.com/ljyoungs/ZizAI-Community/9f9cd45911117fe5bb6e247ab6e51e0d289f3aca/assets/showcase-preview.gif" width="600" alt="自在小镇情景预览，点击可观看完整演示"></a>
</p>

假设用户已有一顶帽子，后来购买的套装里又包含同款帽子和一条新围巾。如果退款时按整包删除，原来的帽子也会消失。

我在发放时记录每件物品是否由这笔订单新增。退款确认后，只撤销本单授予的权益，再查有没有其他来源。原来的帽子留下，只有本单提供的围巾才移除。

付款、发放、退款和权益撤销在支付宝官方沙箱验证。上方是预设情景演示，实际伙伴活动取决于连接、授权和可用额度。

</details>

## 习得 XideLoop · 交互式技术学习平台

我围绕知识点设计了**学习、知识和实践**三个工作区。学习者可以按计划复习，对照原文看交互图解，运行隔离实验，再把代码和测试结果关联到项目，供面试复盘时查阅。

<picture>
  <source media="(max-width: 660px)" srcset="assets/xide-business-mobile.svg">
  <img src="assets/xide-business.svg" alt="习得业务架构。学习安排路线与复习，知识提供原文、引用问答和图解，实践关联项目、实验和面试资料。三个工作区共用 AI 管家与任务中心。" width="100%">
</picture>

<picture>
  <source media="(max-width: 660px)" srcset="assets/xide-tech-mobile.svg">
  <img src="assets/xide-tech.svg" alt="习得技术架构。React 通过 FastAPI 访问 Python 服务，FastMCP 复用同一套业务逻辑。PostgreSQL 与 pgvector 支持数据存储和混合检索。任务编排器分别调度 Pi 模型会话与隔离实验。" width="100%">
</picture>

## CreatorDeerFlow · AIGC 视频创作工作台

我在开源 DeerFlow 上开发了 **AIGC 创作工作台**，把选题研究、脚本分镜、视频制作和多平台发布准备集中到一个项目里。AI 协助起草和审稿，创作者决定采用哪一版，改稿时可以复用已确认的镜头和素材。

<picture>
  <source media="(max-width: 660px)" srcset="assets/creator-business-mobile.svg">
  <img src="assets/creator-business.svg" alt="CreatorDeerFlow 业务架构。选题研究、内容创作、视频制作和发布管理共用项目素材、脚本分镜版本与创作者审核记录。" width="100%">
</picture>

<picture>
  <source media="(max-width: 660px)" srcset="assets/creator-tech-mobile.svg">
  <img src="assets/creator-tech.svg" alt="CreatorDeerFlow 技术架构。Next.js 与 React 通过 FastAPI 网关接入 DeerFlow 多智能体框架和自研 creator.video 插件。插件管理业务数据与本地素材，对接制作工具和平台草稿。" width="100%">
</picture>

## AgentSkills · 开源智能体技能库

**把个人工作流做成可独立安装的技能包。** 我维护 [4 个公开技能](https://github.com/ljyoungs/AgentSkills)，覆盖内容创作、社媒运营和求职工具。每包说明适用任务、执行依赖和验证范围。

**分发与校验**　机器可读的 [catalog.json](https://github.com/ljyoungs/AgentSkills/blob/main/catalog.json) 登记包路径、版本和激活名。发布前用 Python 检查索引与目录是否一致，并检查技能引用的文件能否随包一起交付。

<picture>
  <source media="(max-width: 660px)" srcset="assets/skills-mobile.svg">
  <img src="assets/skills.svg" alt="Python 对照技能索引，验证路径、激活名和引用。通过后可分发，索引缺失或引用包外文件则提示错误。" width="100%">
</picture>

<details>
<summary><strong>看一次回归检查</strong>　为什么在开发者电脑上能运行，复制出去就失败？</summary>

一个技能的说明文档可以引用仓库其他目录中的文件。开发者拥有完整仓库，所以链接正常。用户只复制技能包，这个文件就不在了。

我的检查会把相对路径还原成实际目标，再判断它是否仍在包内。对声明可独立分发的包，引用越界就要修正。技能安装后的业务行为另测，例如用虚构表单验证简历同步能否识别冲突、保留未授权字段和回读保存结果。

</details>

## 六六科技笔记 · AI 工程视频

**用一张退款工单讲清 Agent 到底能做什么。** 我负责查阅官方资料、整理 Python 示例、撰写口播和设计分镜。订单始终是同一张，观众可以看到查询、转交和授权各自改变了什么。

<picture>
  <source media="(max-width: 660px)" srcset="assets/notes-mobile.svg">
  <img src="assets/notes.svg" alt="教学案例的三条分支。工具返回数据，转交改变当前处理者，业务审批决定能否执行退款。" width="100%">
</picture>

- [OpenAI Agents SDK 实例讲解](https://www.bilibili.com/video/BV1cZGA6LE34/)　对照 Runner、工具调用、Handoff 和人工审批。图中的退款流程使用教学数据。
- [RAG 向量数据库选型](https://www.bilibili.com/video/BV1KrNH6pEuS/)　结合中文向量模型和检索场景，比较 pgvector、Milvus 与 Qdrant。

<details>
<summary>更多技术实验与示例</summary>

- 检索与智能体　[RAG-From-Scratch](https://github.com/ljyoungs/RAG-From-Scratch) · [AI-Agent-Toolkit](https://github.com/ljyoungs/AI-Agent-Toolkit) · [MCP-Templates](https://github.com/ljyoungs/MCP-Templates)
- 应用与实践　[opencord-ai](https://github.com/ljyoungs/opencord-ai) · [AI-Playground](https://github.com/ljyoungs/AI-Playground) · [langchain-in-action](https://github.com/ljyoungs/langchain-in-action)

</details>
