# 核心流程：文档摄入 → 两步链式思考 → Wiki生成

## 概述

`ingest.ts` 是整个应用最复杂的模块，**1608 行代码**，分 6 个阶段处理文档摄入。

## 全流程总览

```
源文件 (PDF/Word/Markdown/...)
    │
    ▼
┌──────────────────────────────────────────────────┐
│  阶段 0: 源文件读取 (Tauri IPC → Rust fs.rs)      │
│  ├─ PDF → pdfium-render 文本提取                   │
│  ├─ DOCX/PPTX/XLSX → calamine + docx-rs          │
│  ├─ 图片 → 占位符文本                               │
│  └─ 普通文本 → 直接读取                             │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 0.5: 嵌入式图片提取 (Rust extract_images)   │
│  ├─ PDF: 从 PDF 内部流提取位图                     │
│  └─ Office: 从 OOXML 内部提取媒体文件              │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 0.6: VLM 图片标注 (可选，多模态 LLM)        │
│  └─ SHA256 去重缓存，避免重复标注                   │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 1: 分析 (LLM 第一次调用)                    │
│  "You are an expert research analyst"            │
│  输出: Entities/Concepts/Arguments/Connections/  │
│        Contradictions/Recommendations            │
│  Temperature: 0.1 (低随机性)                     │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 2: 生成 Wiki 页面 (LLM 第二次调用)          │
│  "You are a wiki maintainer"                     │
│  输入: 分析结果 + 原始文档内容                     │
│  输出: FILE blocks (---FILE: path--- ... ---END FILE---)│
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 3: 解析 & 写入                             │
│  parseFileBlocks() — 11 个已知 hazard 精确解析    │
│  isSafeIngestPath() — 路径遍历防护                │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 3.5: 嵌入式图片注入源摘要页                 │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 4: 审核项解析                               │
│  parseReviewBlocks() → review-store             │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 5: 增量缓存                                 │
│  SHA256(sourceContent) → writtenPaths[]          │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│  阶段 6: 向量嵌入 (可选)                          │
│  LanceDB upsert (v2 chunk 模式)                 │
└──────────────────────────────────────────────────┘
```

## 阶段 1 Prompt — 分析 (buildAnalysisPrompt)

```typescript
export function buildAnalysisPrompt(purpose, index, sourceContent): string {
  return `You are an expert research analyst. Read the source document
  and produce a structured analysis.

  ## Key Entities
  List people, organizations, products, datasets, tools mentioned.

  ## Key Concepts
  List theories, methods, techniques, phenomena.

  ## Main Arguments & Findings
  What are the core claims or results? Evidence? Strength?

  ## Connections to Existing Wiki
  What existing pages does this source relate to?

  ## Contradictions & Tensions
  Does anything conflict with existing wiki content?

  ## Recommendations
  What wiki pages should be created or updated?

  [Wiki Purpose if exists]
  [Wiki Index if exists]
  `
}
```

## 阶段 2 Prompt — 生成 (buildGenerationPrompt)

```typescript
export function buildGenerationPrompt(schema, purpose, index,
                                      sourceFileName, overview,
                                      sourceContent): string {
  return `You are a wiki maintainer. Based on the analysis provided,
  generate wiki files.

  ## What to generate
  1. wiki/sources/${sourceBaseName}.md (源摘要页)
  2. wiki/entities/*.md (实体页)
  3. wiki/concepts/*.md (概念页)
  4. wiki/index.md (更新)
  5. wiki/log.md (日志条目)
  6. wiki/overview.md (全局概述)

  ## Frontmatter Rules (CRITICAL)
  - 第一行必须是: ---
  - type: entity | concept | source | ...
  - sources: ["${sourceFileName}"]  ← 必须包含原文件名
  - related: [slug1, slug2]  ← 不用 [[]]，用 bare slugs

  ## Output Format
  ---FILE: wiki/path/to/page.md---
  ---
  type: entity
  title: "Title"
  ...
  ---
  # Title
  Body...
  ---END FILE---

  ## STRICT Rules
  1. 第一个字符必须是 -
  2. 禁止 preamble ("Here are the files...")
  3. 禁止 echo 分析内容
  4. 禁止 markdown tables outside FILE blocks
  5. 最后一个字符不能是 -END FILE--- 以外的任何内容
  `
}
```

## 增量缓存机制

```typescript
// ingest-cache.ts
const cacheKey = sha256(sourceContent)
const cachedFiles = await checkIngestCache(projectPath, fileName, sourceContent)

// 如果缓存命中 (SHA256 没变)，跳过 LLM 调用，只更新图片
if (cachedFiles !== null) {
  // 图片提取/标注仍运行 (可能之前版本没有)
  return cachedFiles
}
```

## 持久化队列 (ingest-queue.ts)

```typescript
interface IngestTask {
  id: string
  projectId: string        // 项目 UUID
  sourcePath: string       // 相对路径: "raw/sources/folder/file.pdf"
  folderContext: string    // "AI-Research > papers"
  status: "pending" | "processing" | "done" | "failed"
  addedAt: number
  error: string | null
  retryCount: number
}

// 队列持久化到 .llm-wiki/ingest-queue.json
// 支持崩溃恢复、取消、重试 (最多3次)
```

## LLM 输出解析器 (parseFileBlocks)

解决了 11 个已知 hazard：

| Hazard | 问题 | 解决方案 |
|--------|------|----------|
| H1 | CRLF 行尾导致 regex 失效 | 归一化为 LF |
| H2 | 流截断，最后 block 无 closing | 表面为 warning |
| H3 | `--- END FILE ---` 大小写/空格变体 | 大小写不敏感 + 宽松空白 |
| H5 | `---END FILE---` 出现在 fenced code 内 | fence-aware parser |
| H6 | 空 path 被静默丢弃 | 表面为 warning |

路径安全检查:
```typescript
function isSafeIngestPath(p: string): boolean {
  // 禁止: 绝对路径、.. 穿越、control chars
  // 必须: 以 wiki/ 开头
}
```

## 与 Karpathy 原版的差异

| 方面 | Karpathy 原版 | LLM Wiki 实现 |
|------|---------------|---------------|
| 摄入 | 单次 LLM 调用 | **两步链式调用** |
| 增量 | 无 | SHA256 缓存 + 队列持久化 |
| 分析结构 | 无 | 强制结构化 (6个维度) |
| 输出格式 | 随意 Markdown | 严格 FILE block 格式 |
| 错误恢复 | 无 | 崩溃恢复 + 重试机制 |
