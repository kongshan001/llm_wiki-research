# 工程质量：984测试、类型安全、错误处理

## 测试覆盖

```
npm run test:mocks
├── 62 个测试文件
├── 984 个测试用例
└── 全部通过 ✅

测试分布:
├── lib/__tests__/          # 核心业务逻辑测试
│   ├── dedup.test.ts        # 去重逻辑
│   ├── dedup.ts             # 核心实现
│   ├── search.scenarios.test.ts  # 场景驱动测试
│   ├── enrich-wikilinks.scenarios.test.ts
│   ├── ingest-*.test.ts    # 摄入相关
│   ├── text-chunker.test.ts # 分块策略
│   └── ...
├── stores/                  # 状态管理测试
│   └── review-store.test.ts
└── i18n/                    # 国际化测试
    └── i18n-parity.test.ts  # 中英文 parity
```

## 场景驱动测试

大量使用 `*.scenarios.test.ts` 模式:

```typescript
// search.scenarios.test.ts
describe("search scenarios", () => {
  for (const scenario of searchScenarios) {
    it(scenario.name, () => {
      const results = search(scenario.query, scenario.fileNodes)
      expect(results).toMatchSnapshot(scenario.expected)
    })
  }
})

// enrich-wikilinks.scenarios.test.ts
describe("enrich wikilinks scenarios", () => {
  for (const scenario of enrichScenarios) {
    it(scenario.name, () => {
      const enriched = enrichWikilinks(scenario.input, allPages)
      expect(enriched).toEqual(scenario.expected)
    })
  }
})
```

测试数据在 `src/test-helpers/scenarios/` 中集中管理。

## TypeScript 类型安全

```bash
npm run typecheck
> tsc --build --pretty

✅ 0 错误
```

### 关键类型定义

```typescript
// wiki.ts
interface FileNode {
  name: string
  path: string
  is_dir: boolean
  children?: FileNode[]
}

// ingest-queue.ts
interface IngestTask {
  id: string
  projectId: string
  sourcePath: string
  folderContext: string
  status: "pending" | "processing" | "done" | "failed"
  addedAt: number
  error: string | null
  retryCount: number
}

// review-store.ts
interface ReviewItem {
  id: string
  type: "contradiction" | "duplicate" | "missing-page" | "suggestion"
  title: string
  description: string
  pages: string[]
  searchQueries: string[]
  createdAt: number
  resolved: boolean
}
```

## 错误处理策略

### 1. AbortSignal 支持

所有 LLM 调用都支持取消:

```typescript
const controller = new AbortController()

await streamChat(config, messages, {
  onToken: (t) => { /* */ },
  onDone: () => { /* */ },
  onError: (e) => { /* */ },
}, controller.signal)

// 用户取消
controller.abort()
```

### 2. 错误分类与用户可读消息

```typescript
// 网络错误 (DNS, TLS, 连接拒绝)
if (isFetchNetworkError(err)) {
  return `Network error reaching ${url}. Check endpoint URL, API key, and connectivity.`
}

// 超时
if (timeoutFired) {
  return `Request timed out after 30 min. Try a faster model or a smaller context.`
}

// Chain-of-thought 模型产生思考但无回答
if (contentCharsEmitted === 0 && reasoningCharsObserved > 200) {
  return `Model produced ${reasoningChars} chars of reasoning but no answer.
  Try increasing max_tokens or use a non-reasoning model.`
}
```

### 3. 崩溃恢复

```typescript
// ingest-queue.ts: 队列持久化，崩溃后恢复
const tasks = JSON.parse(await readFile(queueFilePath))
// pending/processing 任务重新入队

// ingest-cache.ts: SHA256 缓存
// 崩溃的任务在下次摄入时自动重试
```

### 4. LLM 输出解析容错

```typescript
// ingest-parse.ts: 11 个已知 hazard 的精确处理
// H1: CRLF 归一化
// H3: fence-aware parser
// H5/H6: warning 表面而非静默丢弃

// 即使 LLM 输出格式错误，也不完全失败
if (warnings.length > 0) {
  activity.updateItem(activityId, {
    detail: `${warnings.length} ingest warnings...`
  })
}
```

## 路径安全

```typescript
// isSafeIngestPath: 防止路径遍历攻击
function isSafeIngestPath(p: string): boolean {
  // 禁止: 绝对路径、控制字符、.. 穿越
  // 必须: 以 wiki/ 开头
  const normalized = p.replace(/\\/g, "/")
  if (normalized.split("/").some(seg => seg === "..")) return false
  if (!normalized.startsWith("wiki/")) return false
  return true
}

// Rust 端白名单验证
fn validate_page_id(page_id: &str) -> Result<(), String> {
  if !page_id.chars().all(|c| c.is_alphanumeric() || c == '-' || c == '_' || c == '.') {
    return Err("Invalid page_id".to_string())
  }
  Ok(())
}
```

## 日志策略

```typescript
// 诊断日志前缀 [ingest:diag]
console.log(`[ingest:diag] autoIngestImpl ENTRY for "${fileName}"`)
console.log(`[ingest:diag] cache check for "${fileName}":`, cachedFiles === null ? "MISS" : "HIT")
console.log(`[ingest:diag] full-pipeline branch: starting image extraction`)

// 警告日志
console.warn(`[ingest] FILE block "${path}" was not closed before end of stream`)

// 错误日志
console.error(`[ingest] Failed to write "${path}": ${err.message}`)
```

## 项目锁机制

```typescript
// project-mutex.ts: 防止同一项目并发摄入
export async function withProjectLock<T>(
  projectPath: string,
  fn: () => Promise<T>
): Promise<T> {
  // 分析阶段读 wiki/index.md
  // 生成阶段写 wiki/index.md
  // 无锁会导致互相覆盖

  // 使用简单文件锁 (flock)
  const lockPath = `${projectPath}/.llm-wiki/.project-lock`
  await acquireLock(lockPath)
  try {
    return await fn()
  } finally {
    await releaseLock(lockPath)
  }
}
```

## CI/CD

```yaml
# .github/workflows/ci.yml
# 每次 PR 和 push 运行:
# 1. npm install
# 2. npm run typecheck
# 3. npm run test:mocks
# 4. (需要 Claude API key) npm run test:llm
```

最近一个 CI fix: `ci: install xdg-utils on Ubuntu runners (ARM64 image lacks it)`
