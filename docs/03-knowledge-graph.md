# 知识图谱：4信号相关性模型 + Louvain 社区检测

## 概述

LLM Wiki 构建了一个**内存中的图结构**，从 Wiki 页面的 `[[wikilink]]` 和 frontmatter `sources[]` 中提取关系。

## 4信号相关性模型 (graph-relevance.ts)

```typescript
const WEIGHTS = {
  directLink:      3.0,   // [[wikilink]] 直接链接
  sourceOverlap:   4.0,   // 共享同一来源文件 (最强信号!)
  commonNeighbor:  1.5,   // Adamic-Adar: 共享邻居
  typeAffinity:    1.0,   // 同类型页面 bonus
} as const

const TYPE_AFFINITY = {
  entity:   { concept: 1.2, entity: 0.8, source: 1.0, synthesis: 1.0, query: 0.8 },
  concept:  { entity: 1.2, concept: 0.8, source: 1.0, synthesis: 1.2, query: 1.0 },
  source:   { entity: 1.0, concept: 1.0, source: 0.5, query: 0.8, synthesis: 1.0 },
  query:    { concept: 1.0, entity: 0.8, synthesis: 1.0, source: 0.8, query: 0.5 },
  synthesis:{ concept: 1.2, entity: 1.0, source: 1.0, query: 1.0, synthesis: 0.8 },
}
```

### 信号权重分析

**Source Overlap (×4.0) 是最强的相关性信号**

这意味着：来自同一篇 PDF 的不同 Wiki 页面天然被认为是高度相关的。这符合直觉——论文中的各个概念本就在同一上下文中被阐述。

### 实际计算方式

```typescript
function calculateRelevance(nodeA: RetrievalNode, nodeB: RetrievalNode,
                           allNodes: Map<string, RetrievalNode>): number {
  let score = 0

  // 1. 直接链接
  if (nodeA.outLinks.has(nodeB.id) || nodeB.outLinks.has(nodeA.id)) {
    score += WEIGHTS.directLink  // +3.0
  }

  // 2. 来源重叠
  const sharedSources = intersection(nodeA.sources, nodeB.sources)
  if (sharedSources.length > 0) {
    score += WEIGHTS.sourceOverlap  // +4.0
  }

  // 3. Adamic-Adar
  // score += WEIGHTS.commonNeighbor * adamicarAdar(nodeA, nodeB, allNodes)

  // 4. 类型亲和
  score += TYPE_AFFINITY[nodeA.type]?.[nodeB.type] ?? 1.0

  return score
}
```

## 图构建 (wiki-graph.ts)

```typescript
// 从 Wiki 文件系统构建图
function buildRetrievalGraph(fileNodes: FileNode[]): RetrievalGraph {
  // 1. 遍历所有 .md 文件
  // 2. 解析 frontmatter (title, type, sources[])
  // 3. 提取 [[wikilink]] 正则: /\[\[([^\]|]+?)(?:\|[^\]]+?)?\]\]/g
  // 4. 构建节点和边
}

// 节点结构
interface RetrievalNode {
  id: string          // slug (文件名去掉 .md)
  title: string
  type: 'entity' | 'concept' | 'source' | 'comparison' | 'query' | 'synthesis'
  path: string
  sources: readonly string[]   // 来源文件名
  outLinks: ReadonlySet<string>
  inLinks: ReadonlySet<string>
}
```

## Louvain 社区检测 (wiki-graph.ts)

```typescript
import louvain from 'graphology-communities-louvain'

function detectCommunities(nodes, edges) {
  // 构建 graphology 图
  const g = new Graph({ type: 'undirected' })
  for (const node of nodes) g.addNode(node.id)
  for (const edge of edges) g.addEdgeWithKey(key, source, target, { weight })

  // 运行 Louvain
  const communityMap = louvain(g, { resolution: 1 })
  // communityMap: { nodeId: communityId }

  // 计算每个社区的 cohesion
  // cohesion = 实际社区内边数 / 可能边数
  for (const [commId, memberIds] of groups) {
    const n = memberIds.length
    const possibleEdges = n * (n - 1) / 2
    const cohesion = actualIntraEdges / possibleEdges
  }
}

// 社区信息
interface CommunityInfo {
  id: number
  nodeCount: number
  cohesion: number      // 0~1，越高越紧密
  topNodes: string[]    // 连接数最多的节点
}
```

### Cohesion (内聚度)

$$cohesion = \frac{实际社区内边数}{可能的社区内边数} = \frac{E_{intra}}{\frac{n(n-1)}{2}}$$

- **高 cohesion (>0.5)**: 社区内节点高度互联，是核心主题簇
- **低 cohesion (<0.2)**: 社区松散，可能是边缘内容或跨领域节点

## Graph Insights

发现两类知识问题:

1. **意外连接 (Surprising Connections)**: 两个不相干社区之间存在边，说明内容跨越领域
2. **知识空白 (Knowledge Gaps)**: 高内聚社区缺少到某类节点的边

## sigma.js 可视化 (graph-view.tsx)

前端使用 sigma.js + graphology 渲染交互式图谱:

```typescript
import { Sigma } from 'sigma'
import graphology from 'graphology'

// 节点按社区着色
// 边粗细按 weight 缩放
// 支持缩放、拖拽、点击节点查看页面
```

## Wiki 链接解析 (wikilink-transform.ts)

```typescript
const WIKILINK_REGEX = /\[\[([^\]|]+?)(?:\|[^\]]+?)?\]\]/g
// 匹配: [[Page Name]] 或 [[Page Name|Display Text]]
// 提取: Page Name 作为链接目标
```

### Wikilink 丰富化 (enrich-wikilinks.ts)

检查 Wiki 中是否存在对应的页面，如果没有给出建议:
- 拼写纠错建议
- 大小写变体建议
- 创建新页面的选项
