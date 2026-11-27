---
name: personal-polish
description: >-
  Learn the user's personal writing habits incrementally into scenario-specific
  style cards and polish or rewrite Chinese text to remove AI-isms (neither
  overly defensive nor exaggerated) while matching human habits. Use when the
  user wants to extract their writing style from sample texts, update or create
  a style profile, or polish/rewrite text in their voice without AI tone—including
  Chinese triggers like "学习我的文风 / 总结语言习惯 / 更新风格卡 / 去 AI 味 / 润色 /
  改自然点 / 说人话 / 太生硬了 / 按我的口吻写". Do not use for translation,
  Simplified-to-Traditional Chinese conversion, proofread-only typo checks, or
  impersonating another real person without authorization.
metadata:
  version: "0.1.0"
  portability: "model-agnostic"
---

# Personal Polish（个人风格学习与去 AI 味润色）

本 Skill 用于两件事：**（1）从你的历史文字中增量提炼可复用的「场景风格卡」**；**（2）严格依据选定风格卡与去 AI 味规范润色或改写文稿**。全程使用纯 Markdown 规则，不绑定特定模型或专用工具；在无 Skill 加载器的环境（如网页端对话框）中，直接向模型提供本文件、相关 `references/` 文档及目标 `profiles/*.md` 即可同等生效。

## 核心交互原则（强制）

1. **写作/润色前必须选卡**：每次需要运用个人风格写作或润色时，**务必先扫描并读取 `profiles/` 目录下的已有风格卡清单**，列出可用场景卡并询问用户本次使用哪一个（或哪几个组合），不得跳过确认自行套用。若 `profiles/` 尚无可用风格卡，明确告知用户并询问是先提供样本学习建卡，还是仅按通用去 AI 味规范润色。
2. **学习新材料时必须由用户定夺归属**：每次学习用户提供的文字材料时，**先读取 `profiles/` 已有风格卡清单与摘要**，结合新材料特点向用户推荐「覆盖/合并更新到哪一张现有卡」或「新建哪一张场景卡」，**等待用户确认决策后**再落盘或输出更新后的风格卡。
3. **默认只输出正文**：润色/改写任务**默认只输出终稿正文**，不附带过程说明、修改感想或自查表；**仅当用户明确要求**（如“附自查表”“标出改动”“留痕”）时，才在正文后追加《红线自查表》。

## 工作流路由

根据用户意图选择对应工作流（若同时给材料又要求改稿，先完成工作流 A 确认风格卡，再进入工作流 B）：

### 工作流 A：增量学习并更新「场景风格卡」

当用户提供个人过往文章、聊天记录、笔记等语料，要求“学习我的语言习惯 / 总结文风 / 更新风格卡”时执行：

1. 读取 [references/style-extraction.md](references/style-extraction.md) 与 [references/style-card-template.md](references/style-card-template.md)。
2. 检查 `profiles/` 目录中已有的风格卡文件（排除 `README.md`）。
3. **逐步精读材料**：若材料有多篇或篇幅较长，逐篇/逐段拆解可观测特征，再进行增量归纳（见 `style-extraction.md`）。
4. 向用户展示简短的特征观察摘要，并给出**明确的归属建议**（更新到哪张现有卡，或新建什么场景卡，说明理由），**暂停等待用户决策**。
5. 用户确认后，按模板生成或增量合并写入 `profiles/<scene>.md`。确保**核心风格卡**保持精炼凝练、自成一体（不强卡固定字数死线，但默认不掺入冗长解释），长文参考例文放在卡片下半部分「长文参考例文（按需加载）」。

### 工作流 B：运用风格卡 + 去 AI 味规范进行润色/写作

当用户要求“按我的风格润色 / 去 AI 味 / 改写这段话 / 按我的口吻写”时执行：

1. **选卡确认**：列举 `profiles/` 中已有场景风格卡，询问用户本次使用哪一张或多张组合（若用户已在当前消息中点名指定卡片，则直接确认读取）。
2. **按需加载**：
   - 始终读取用户选定卡片的**核心风格卡**部分，以及 [references/de-ai-guidelines.md](references/de-ai-guidelines.md)。
   - 仅当待处理文本为**长文（如超过约 800 字、多章节文章或长篇评论）**，或用户主动要求参照具体例句时，再同时读取卡片中的**长文参考例文**；短文本或日常消息默认只用核心风格卡，减少上下文干扰。
3. **冲突仲裁顺序（前项优先）**：
   1. 原文事实、数据、引语、逻辑与证据强度（绝不为了像人或顺口而编造细节、更改因果或篡改不确定性）。
   2. 用户本次明确指定的用途、受众与选定的「核心风格卡」。
   3. 去 AI 味、不防御、不夸大规范（见 `de-ai-guidelines.md`）。
   4. 原文句序与局部措辞习惯。
4. **内部核对与输出**：
   - 在内部逐项核对「词 / 句式 / 结构」三维红线及个人风格卡的「绝对不会这么写」禁区。
   - **默认模式**：只输出润色/写作后的**正文**。
   - **自查表模式**（仅在用户要求时触发）：正文后附《红线自查表》，逐条列明红线类别、原文第几段、命中片段及三选一处理方式（`删` / `换具体说法` / `保留并说明理由`），改了的必须留痕。

### 工作流 C：导出给其他模型使用（普适性支持）

当用户需要把成果带到其他平台/模型（无 Skill 机制的网页对话、API System Prompt 等）使用时：
- 提供可直接复制的组合包：**选定场景的「核心风格卡」全文 + `references/de-ai-guidelines.md` 中的核心规则段**（长文任务再附例文）。

## 参考资料导航（按需读取）

- 学习材料、提取习惯与增量合并流程：[references/style-extraction.md](references/style-extraction.md)
- 风格卡文件标准格式：[references/style-card-template.md](references/style-card-template.md)
- 去 AI 味、不防御不夸大规范及自查表格式：[references/de-ai-guidelines.md](references/de-ai-guidelines.md)
- 个人场景风格卡存放目录：[profiles/README.md](profiles/README.md)
