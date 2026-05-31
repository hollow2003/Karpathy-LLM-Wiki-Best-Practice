---
title: Karpathy LLM Wiki 最佳实践
tags:
  - llm-wiki
  - best-practices
  - obsidian
---

# Karpathy LLM Wiki 最佳实践

## 一句话原则

把 LLM 当作 wiki 维护者，而不是一次性问答器。资料先进入 `raw/`，LLM 再把它编译成持续演化的 `wiki/`，每次新增资料和高价值问题都会让知识库变得更强。

## 为什么不是普通 RAG

普通 RAG 往往在每次提问时重新检索、重新拼接、重新综合。LLM Wiki 则把综合结果保存下来：实体页已经建立，概念页已经抽取，对比页已经沉淀，矛盾和更新也已经标注。下一次提问时，LLM 不是从零开始，而是在已有知识结构上继续工作。

## 推荐结构

```text
.
├── AGENTS.md
├── index.md
├── log.md
├── inbox.md
├── raw/
│   ├── articles/
│   ├── papers/
│   ├── assets/
│   ├── data/
│   └── git repositories/
├── wiki/
│   ├── overviews/
│   ├── entities/
│   ├── concepts/
│   ├── comparisons/
│   ├── questions/
│   ├── projects/
│   ├── workflows/
│   └── decisions/
├── schema/
└── templates/
```

## 页面分工

- `raw/` 保存事实来源，不承担解释工作。
- `wiki/overviews/` 是地图，只放摘要、导航、关键结论。
- `wiki/entities/` 记录稳定对象，例如项目、系统、人物、组织。
- `wiki/concepts/` 记录可复用机制，例如架构模式、算法思路、工作流。
- `wiki/comparisons/` 记录取舍和差异，适合后续决策复用。
- `wiki/questions/` 记录高价值问答，避免好答案散落在聊天历史里。
- `wiki/projects/` 记录长期项目状态、下一步、里程碑和风险。
- `wiki/workflows/` 记录可重复使用的操作流程。
- `wiki/decisions/` 记录重要决策、理由、备选方案和影响。

## Ingest 最佳实践

1. 一次处理一个来源更稳，批处理只适合格式统一的材料。
2. 先读来源，再判断应该更新哪些页面，不要把全文摘要塞进一个大页。
3. 总览页只做导航；细节拆到实体、概念、对比、问题、项目、流程或决策页。
4. 每次 ingest 至少更新 `index.md`，必要时更新 `log.md`。
5. 新结论如果推翻旧结论，要在相关页面标注，而不是静默覆盖。
6. 来源不确定时写清楚“事实、推断、不确定处”。

## Query 最佳实践

1. 先读 `index.md` 找入口。
2. 只读 3-5 个最相关页面，必要时再扩展。
3. 优先引用 wiki 归纳层；关键事实再回查 raw。
4. 问答中产生的长期价值内容，应建议沉淀为 `wiki/questions/`、`wiki/concepts/`、`wiki/workflows/` 或 `wiki/decisions/`。
5. 回答要说明依据、限制和下一步可验证点。

## Lint 最佳实践

定期让 LLM 检查知识库健康度：

- 孤立页面：没有被 `index.md` 或其他页面链接。
- 重复概念：同一机制有多个名字。
- 过时结论：新来源已经改变旧判断。
- 总览膨胀：总览页承担了太多细节。
- 缺失页面：频繁出现的术语没有概念页。
- 未处理来源：`raw/` 中有资料没有进入 wiki。

## 定时任务 Prompt

适合用于每日、每周或每月自动唤醒的知识库维护任务。可直接复制给 Codex 自动化、提醒器或其他 Agent。

### 每日轻量巡检

```text
请对这个 Obsidian LLM Wiki 做一次每日轻量巡检。

步骤：
1. 先读取 schema/AGENTS.md 和 index.md。
2. 读取 log.md 最近 7 天的记录。
3. 检查 inbox.md 是否有可归档内容。
4. 检查 raw/ 中是否有明显未 ingest 的新资料。
5. 不要全库扫描；只读取必要文件。
6. 不要直接写入长期记忆。先列出候选更新、建议归档位置和理由，等待我确认。

输出：
- 今日发现
- 建议写入
- 建议清理
- 需要我确认的问题
```

### 每周知识库健康检查

```text
请对这个 Obsidian LLM Wiki 做一次每周 lint。

步骤：
1. 先读取 schema/AGENTS.md、index.md 和 log.md 最近 30 天记录。
2. 根据 index.md 抽查 wiki/overviews、wiki/concepts、wiki/entities、wiki/questions、wiki/projects、wiki/workflows、wiki/decisions 中最可能需要维护的页面。
3. 检查孤立页、重复概念、命名不一致、总览页膨胀、过时结论、缺失链接和未处理 raw 来源。
4. 不要删除、合并或重命名页面。只提出修改计划。

输出：
- 高优先级问题
- 中低优先级问题
- 建议新增页面
- 建议合并或重命名页面
- 下周可以关注的 3 个问题
```

### 每月复盘与路线更新

```text
请基于这个 Obsidian LLM Wiki 做一次月度复盘。

步骤：
1. 先读取 schema/AGENTS.md、index.md 和 log.md 本月记录。
2. 重点查看 wiki/projects、wiki/decisions、wiki/workflows 和 wiki/questions。
3. 总结本月新增知识、关键决策、项目进展、反复出现的问题和可复用流程。
4. 找出应该沉淀但还没有沉淀的内容。
5. 写入前先列出候选更新，等待我确认。

输出：
- 本月知识增量
- 项目状态变化
- 新决策和影响
- 可复用流程
- 下月建议
```

## 正常对话预设 Prompt

适合每次打开新会话时粘贴，帮助 LLM 正确进入知识库工作模式。

### 通用启动 Prompt

```text
请使用当前目录作为我的 Obsidian LLM Wiki 长期知识库。

会话开始时：
1. 先读取 schema/AGENTS.md。
2. 再读取 index.md。
3. 判断当前任务需要哪些记忆文件。
4. 只读取与当前任务相关的文件，默认不超过 3-5 个。

工作原则：
- raw/ 是来源材料，默认不改写。
- wiki/ 是 LLM 维护的知识层。
- 重要项目状态写入 wiki/projects/。
- 可复用流程写入 wiki/workflows/。
- 重要决策和理由写入 wiki/decisions/。
- 高价值问答写入 wiki/questions/。
- 暂时无法归类但可能有用的信息写入 inbox.md。
- 写入长期记忆前先列出候选内容，等我确认后再写入。
- 当旧记忆和我的最新明确指令冲突时，以最新指令为准。
```

### Ingest Prompt

```text
请按 LLM Wiki ingest 流程处理这个新来源：{来源路径或链接}。

要求：
1. 先读取 schema/AGENTS.md 和 index.md。
2. 读取来源，提取长期有价值的信息。
3. 判断需要新增或更新哪些 wiki 页面。
4. 总览只写摘要和导航，细节拆到 entities、concepts、comparisons、questions、projects、workflows 或 decisions。
5. 更新前先列出候选改动和理由，等待我确认。
6. 确认后再更新 index.md 和 log.md。
```

### Query Prompt

```text
请基于这个 LLM Wiki 回答我的问题：{问题}。

要求：
1. 先读取 schema/AGENTS.md 和 index.md。
2. 只读取最相关的 3-5 个页面。
3. 必要时回查 raw 来源。
4. 回答中区分已记录事实、你的推断和不确定处。
5. 如果答案值得长期保存，请在最后给出建议沉淀位置，但不要直接写入，除非我确认。
```

### 决策沉淀 Prompt

```text
请把这次讨论中的长期决策整理为候选 wiki/decisions 页面。

要求：
1. 提炼决策标题、背景、最终选择、理由、备选方案、影响和后续检查点。
2. 不保存一次性聊天内容。
3. 不保存未经确认的猜想。
4. 先输出候选内容和建议文件名，等我确认后再写入。
```

### 流程沉淀 Prompt

```text
请把这次任务中可复用的操作步骤整理为候选 wiki/workflows 页面。

要求：
1. 提炼适用场景、输入、步骤、输出、检查清单和常见风险。
2. 保持流程可执行，不写成泛泛总结。
3. 先输出候选内容和建议文件名，等我确认后再写入。
```

## 适合 Obsidian 的做法

- 内部链接使用 `[[wikilink]]`，让重命名和图谱更稳定。
- 每页使用 YAML frontmatter，方便 Dataview 或后续脚本处理。
- 图片和附件放入 `raw/assets/`，避免远程链接失效。
- 通过图谱视图观察知识结构：枢纽页、孤立页、过密区域都很直观。
- 用 Git 管理整个库，获得历史、回滚、分支和协作能力。

## 适合 Codex / LLM Agent 的做法

- 入口规则写进 `AGENTS.md`，详细规则写进 `schema/AGENTS.md`。
- 明确要求 LLM 每次先读规则和索引。
- 限制默认读取页面数量，避免无差别扫描整个库。
- 对写入长期记忆设置确认机制，防止把临时聊天和未经验证猜想写进库。
- 让 LLM 在改动前列出候选页面和改动意图，尤其是删除、合并、重命名时。

## 当前模板相对原始 Karpathy 设想的优化

- 在 `wiki/` 下增加 `projects/`、`workflows/`、`decisions/`，把项目状态、复用流程和重要决策纳入同一个知识层。
- 保留 `inbox.md`，给暂时无法归类但可能有价值的信息一个缓冲区。
- 把维护规则放入 `schema/AGENTS.md`，便于跨 Agent 复用。
- 将 `wiki/questions/` 作为“好问题沉淀层”，让查询结果也能复利。
- 使用可解析的 `log.md` 标题格式，方便未来脚本或搜索工具读取。
- 增加定时任务 prompt 和正常对话预设 prompt，降低跨会话启动成本。

## 反模式

- 把 raw 来源直接改写成总结，导致证据丢失。
- 每个来源只生成一个长摘要，缺少实体、概念、对比拆分。
- 总览页无限膨胀，最后变成第二份原文。
- 不更新索引，导致 LLM 后续找不到自己写过的页面。
- 把一次性聊天、猜想和敏感内容写入长期知识库。
- 过早引入复杂工具；中小规模时 `index.md` + `rg` 已经足够。

## 最小可行流程

1. 新资料进入 `raw/`。
2. LLM 读取 `schema/AGENTS.md` 和 `index.md`。
3. LLM 生成或更新 `wiki/` 页面。
4. LLM 更新 `index.md` 和 `log.md`。
5. 用户在 Obsidian 中检查链接、图谱和重点页面。
6. 下次查询基于已有 wiki，而不是重新从 raw 中拼答案。
