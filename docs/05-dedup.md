# 去重机制：重复实体检测与合并

## 问题背景

跨多次摄入，LLM 对同一实体可能给出不同命名:
- `paos` vs `聚磷菌`
- `dpao` vs `dpaos` (复数)
- `vfa` vs `volatile-fatty-acids`

`page-merge.ts` 只能处理**完全相同的 slug 碰撞**，无法处理"同义不同名"的软碰撞。

## 三阶段去重设计 (dedup.ts)

```typescript
// 阶段 1: 提取实体摘要 (纯数据操作，无 LLM)
export async function extractEntitySummaries(
  projectPath: string
): Promise<EntitySummary[]> {
  // 遍历 wiki/entities/ 和 wiki/concepts/
  // 解析 frontmatter: slug, title, type, description, tags
  // 返回: [{ slug, path, type, title, description, tags }, ...]
}

// 阶段 2: LLM 检测重复组 (LLM 调用)
export async function detectDuplicateGroups(
  summaries: EntitySummary[],
  llmConfig: LlmConfig
): Promise<DuplicateGroup[]> {
  // LLM 输入: 所有实体的 (slug, title, description, tags)
  // LLM 输出: JSON 数组，每项 { slugs: [], reason, confidence }
  // confidence: "high" | "medium" | "low"
}

// 阶段 3: 合并确认的重复组 (LLM 调用 + 全库重写)
export async function mergeDuplicateGroup(
  request: MergeRequest
): Promise<MergeResult> {
  // MergeRequest: {
  //   group: [{ slug, path, content }],
  //   canonicalSlug: "保留哪个",
  //   otherWikiPages: [{ path, content }]
  // }

  // 1. LLM 合并页面体 (body merge)
  // 2. 合并 frontmatter (union tags, union related)
  // 3. 重写全库 wikilinks (slug → canonicalSlug)
  // 4. 重写 frontmatter related 字段
  // 5. 重写 index.md 入口
}
```

## 阶段 2 Prompt (检测器)

```typescript
const DETECTOR_SYSTEM_PROMPT = `You are a wiki maintenance assistant.
You will receive a list of entity/concept pages from a wiki.
Identify groups of slugs that likely refer to the same underlying topic.

Examples:
- "paos" and "聚磷菌" (different languages, same meaning)
- "dpao", "dpaos", "反硝化除磷菌" (acronym variants)
- "vfa" and "volatile-fatty-acids" (full form vs abbreviation)

Return JSON: { "groups": [{ "slugs": [...], "reason": "...", "confidence": "high" }] }
`
```

## 阶段 3 Prompt (合并器)

```typescript
const MERGER_SYSTEM_PROMPT = `You are a wiki maintenance assistant.
You will be given several wiki pages that all describe the same entity
under different names. Merge them into a single coherent wiki page.

Keep the most comprehensive content. Preserve all unique information.
Use [[wikilink]] syntax for cross-references.
`
```

## Wiki 链接重写

合并后需要更新全库引用:

```typescript
// 将所有指向被删除 slug 的 wikilinks 重写为 canonical slug
// 例如: [[paos]] → [[聚磷菌]] (如果 canonicalSlug 是 聚磷菌)

// 搜索范围:
// 1. 所有 .md 文件的 [[wikilink]] body
// 2. frontmatter 的 related: [slug1, slug2]
// 3. wiki/index.md 中的入口
```

## 合并后的页面结构

```yaml
---
type: entity
title: "聚磷菌"           # 保留 canonical 的标题
created: 2026-04-10       # 最早 created
updated: 2026-05-03       # 最新 updated
tags: [microbiology, pa, dpao, vfa]  # union of all
related: [other-entity-slug]
sources: ["paper1.pdf", "paper2.pdf"]  # union of all
aliases: [paos, dpao, dpaos]  # 被合并的 slug 列表
---
# 聚磷菌

[合并后的正文内容]
```

## 与 page-merge.ts 的区别

| 方面 | page-merge.ts | dedup.ts |
|------|---------------|----------|
| **触发条件** | 完全相同的 slug | 同义不同名 |
| **检测方式** | 字符串相等 | LLM 语义判断 |
| **合并策略** | 用户选择保留哪个 | LLM 内容合并 + 全库重写 |
| **适用场景** | 用户手动触发 | 自动周期检测 |
