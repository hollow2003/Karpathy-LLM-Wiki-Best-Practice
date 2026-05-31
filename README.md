---
title: Karpathy LLM Wiki 知识库模板
tags:
  - knowledge-base
  - llm-wiki
---

# Karpathy LLM Wiki 知识库模板

这是一个面向 LLM Agent + Obsidian 的长期知识库模板。核心思想是：不要只把资料丢给 RAG 临时检索，而是让 LLM 持续维护一个结构化、互相链接、会积累的 Markdown Wiki。

## 三层结构

- `raw/`：原始资料层。文章、论文、仓库、图片、数据等来源材料，原则上不可变。
- `wiki/`：LLM 维护的知识层。总览、实体、概念、对比、问题沉淀、项目追踪、流程和决策都放这里。
- `schema/`：规则层。告诉 LLM 如何读取、写入、查询、维护知识库。

## 关键文件

- `AGENTS.md`：给 Codex / LLM Agent 的入口规则。
- `schema/AGENTS.md`：详细维护规则。
- `index.md`：内容索引，按知识类型组织。
- `log.md`：时间线日志，记录 ingest / query / lint 等操作。
- `inbox.md`：临时但可能有价值的待归档信息。
- `Karpathy LLM Wiki 最佳实践.md`：本模板的实践说明。

## 推荐启动流程

1. 把资料放入 `raw/` 对应目录。
2. 让 LLM 先读 `schema/AGENTS.md` 和 `index.md`。
3. 对每个来源执行一次 ingest：提炼、拆页、补链、更新索引和日志。
4. 平时查询时只读 `index.md` 和少量相关页面。
5. 定期执行 lint：检查孤立页、过时结论、重复概念、缺失链接。
