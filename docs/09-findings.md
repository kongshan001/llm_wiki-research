# 关键发现：核心创新点、风险、启发

## 一、核心创新点

### 1. 两步链式思考摄入 (Two-Step Chain-of-Thought Ingest)

**这是 LLM Wiki 最重要的技术创新。**

大多数 RAG 系统做的是:
```
文档 → 切片 → 向量索引 → (用户查询) → 检索 → 拼 prompt → 回答
```

LLM Wiki 做的是:
```
文档 → Step1 LLM分析 → 结构化分析 → Step2 LLM生成 → Wiki页面
```

**为什么更好?**
- Step 1 强制 LLM 先理解文档结构 (实体/概念/论点/关联)
- Step 2 基于分析结果生成，比直接生成更一致、更有结构
- 分析结果还产生 `review` 信号，发现矛盾和知识空白

**Prompt 设计启发:**

```typescript
// Step 1: 分析 Prompt 非常结构化
"## Key Entities
List people, organizations, products, datasets, tools mentioned.

## Key Concepts
List theories, methods, techniques, phenomena.

## Main Arguments & Findings
...

## Connections to Existing Wiki
...

## Contradictions & Tensions
...
"

// Step 2: 生成 Prompt 明确禁止:
"DO NOT output any preamble"
"DO NOT echo or restate the analysis — that was stage 1's job"
"The FIRST character of your response MUST be -"
```

### 2. 持久化知识 vs 临时 RAG

传统 RAG 每次查询都是独立的，没有知识积累。

LLM Wiki 的持久化体现在:
- Wiki 页面一旦生成，就固化在文件系统
- wikilink 交叉引用形成网络效应
- 后续查询基于高知识密度页面，而非原始文档切片
- 新文档摄入时，LLM 会参考现有 index 和 overview

### 3. Source Overlap 是最强相关性信号 (×4.0)

来自同一篇文档的 Wiki 页面天然高相关。这个发现说明:
- 文档级别的上下文比页面级别更重要
- 图谱相关性计算应该优先考虑文档来源关系

### 4. 项目锁 + 队列持久化

```typescript
// 分析阶段读 wiki/index.md
// 生成阶段写 wiki/index.md
// 无锁会导致互相覆盖对方的修改

// 队列持久化到 .llm-wiki/ingest-queue.json
// 崩溃后自动恢复，失败任务最多重试3次
```

## 二、主要风险

### 1. 项目极新 (2026年4月创建)

- 仅 25 天历史
- v0.4.x 还在密集开发，API 可能大幅变化
- 核心只有 nashsu 一人维护
- 建议等 v1.0 后再用于核心生产

### 2. 许可证状态存疑

- Repo API 返回 `license: NOASSERTION`
- README 声称 GPL v3
- 代码中无 `SPDX` identifier
- **生产使用前必须确认**

### 3. Claude CLI 强依赖

- 没有 API Key 机制，必须安装 Claude CLI
- Windows 支持刚修复 (PR #107)
- CLI 认证流程需要用户手动在终端完成

### 4. Rust crates.io 国内网络问题

- 国内无法直接 `cargo build`
- 需要配置代理或使用离线构建

### 5. 多模态刚发布 (v0.4)

- PDF/Office 图片提取是 Phase 1
- VLM captioning 依赖外部多模态模型
- 效果稳定性待验证

## 三、对其他项目的启发

### 启发1: FILE block 格式胜过 Markdown

```markdown
---FILE: wiki/entities/attention.md---
---
type: entity
title: "Attention Mechanism"
---
# Attention Mechanism

Body...
---END FILE---
```

比直接让 LLM 输出 Markdown 好，因为:
- 可以精确解析文件名和内容边界
- 支持多文件一次性输出
- frontmatter 格式要求严格，避免 LLM 自由发挥

### 启发2: 软删 vs 硬删

```typescript
// 页面删除是软删
// 移动到 .llm-wiki/trash/ 目录
// 保留 30 天可恢复
```

### 启发3: Review 系统作为 Human-in-the-loop

```typescript
// LLM 发现问题时，不自己做决定
// 而是将决策权交还给用户

type ReviewItem = {
  type: "contradiction" | "duplicate" | "missing-page" | "suggestion"
  title: string
  description: string
  options: ["Create Page", "Skip"]
  searchQueries: string[]  // 预生成搜索查询
}
```

### 启发4: Overview.md 自动更新

每次摄入后，overview.md 重新生成全局摘要。这比静态 overview 更能反映知识库的真实状态。

### 启发5: 项目模板

```typescript
const templates = {
  research: {
    purpose: "深入研究特定领域...",
    schema: "实体类型定义..."
  },
  reading: {
    purpose: "整理阅读笔记...",
    schema: "..."
  },
  personal: {
    purpose: "个人知识管理...",
    schema: "..."
  }
}
```

## 四、架构设计模式

### 模式1: Tauri IPC 分层

```
Frontend (React)          Backend (Rust)
     │                          │
     ├─ invoke("cmd", data) ──→│ 执行命令
     │←── Promise<Result> ──────┤
     │                          │
     ├─ listen("event:name") ←─┤ 异步事件
     │←── event payload ────────┤
```

### 模式2: 向量搜索解耦

```typescript
// 前端: 构建 embedding
const embedding = await embedText(text, config)

// 后端 (Rust): LanceDB 存储
await vectorstore.upsert(pageId, chunks, embeddings)

// 搜索时相同
const results = await lancedb.search(queryEmbedding, topK)
```

### 模式3: 状态 + 持久化分离

```typescript
// Zustand store: 内存状态
const useWikiStore = create((set) => ({
  fileTree: null,
  setFileTree: (tree) => set({ fileTree: tree }),
}))

// persist.ts: 自动落盘
// 项目配置、设置、队列状态都持久化
```

## 五、可借鉴到其他项目的点

1. **两步链式 Prompt**: 复杂文档处理都可以借鉴
2. **FILE block 输出格式**: 结构化 LLM 输出
3. **RRF 搜索融合**: 混合检索
4. **Review 信号机制**: Human-in-the-loop
5. **增量缓存**: SHA256 避免重复 LLM 调用
6. **项目锁**: 防止并发写入冲突
