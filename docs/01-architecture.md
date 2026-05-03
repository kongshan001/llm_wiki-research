# 架构全貌

## 技术栈概览

```
┌─────────────────────────────────────────────────┐
│                  Frontend (TypeScript)           │
│  React 19 + TailwindCSS 4 + shadcn/ui          │
│  Milkdown (Markdown编辑器) · Mermaid · KaTeX    │
│  sigma.js + graphology (知识图谱可视化)          │
│  react-resizable-panels (三栏布局)              │
│  i18next (国际化)                               │
│  Zustand (状态管理)                             │
└────────────────────┬────────────────────────────┘
                     │ Tauri IPC (invoke/event)
┌────────────────────▼────────────────────────────┐
│                Backend (Rust)                   │
│  Tauri 2 (桌面框架)                             │
│  pdfium-render (PDF渲染/文本提取)               │
│  calamine + docx-rs (Office文档解析)            │
│  lancedb (向量数据库)                           │
│  tokio (异步运行时)                             │
│  Claude CLI 子进程 (LLM调用)                   │
└─────────────────────────────────────────────────┘
```

## 前端架构 (src/)

### 目录结构

```
src/
├── App.tsx                    # 主应用入口
├── main.tsx                  # React DOM 挂载
├── index.css                  # 全局样式 (Tailwind)
├── vite-env.d.ts
│
├── components/                # UI 组件
│   ├── chat/                  # 聊天面板
│   │   ├── chat-panel.tsx     # 聊天主容器
│   │   ├── chat-message.tsx   # 消息渲染
│   │   └── chat-input.tsx     # 输入框
│   ├── editor/                # Wiki 编辑器
│   │   ├── wiki-editor.tsx    # Markdown 编辑器
│   │   ├── wiki-reader.tsx    # Markdown 阅读视图
│   │   ├── frontmatter-panel.tsx  # frontmatter 编辑
│   │   └── file-preview.tsx   # 源文件预览
│   ├── graph/                 # 知识图谱
│   │   └── graph-view.tsx     # sigma.js 可视化
│   ├── layout/                # 布局组件
│   │   ├── app-layout.tsx     # 三栏主布局
│   │   ├── knowledge-tree.tsx # 知识树
│   │   ├── file-tree.tsx      # 文件树
│   │   ├── icon-sidebar.tsx   # 左侧图标导航
│   │   ├── activity-panel.tsx # 实时处理状态
│   │   ├── research-panel.tsx # Deep Research
│   │   └── preview-panel.tsx  # 右侧预览
│   ├── search/                # 搜索
│   │   └── search-view.tsx
│   ├── lint/                  # Wiki 一致性检查
│   │   └── lint-view.tsx
│   ├── review/                # 人工审核队列
│   │   └── review-view.tsx
│   ├── project/               # 项目管理
│   │   ├── create-project-dialog.tsx
│   │   ├── welcome-screen.tsx
│   │   └── template-picker.tsx
│   ├── settings/              # 设置面板
│   │   ├── settings-view.tsx
│   │   ├── llm-presets.ts
│   │   ├── preset-resolver.ts
│   │   └── sections/
│   └── ui/                    # shadcn/ui 基础组件
│       ├── button.tsx, dialog.tsx, input.tsx
│       ├── resizable.tsx, scroll-area.tsx
│
├── lib/                       # 核心业务逻辑 (50+ 文件)
│   ├── ingest.ts              # 文档摄入核心 (1608行)
│   ├── ingest-queue.ts        # 持久化队列
│   ├── ingest-cache.ts         # SHA256 增量缓存
│   ├── ingest-sanitize.ts     # 内容清洗
│   ├── ingest-parse.ts        # LLM输出解析
│   ├── text-chunker.ts        # 分块策略
│   ├── search.ts              # RRF 混合搜索
│   ├── embedding.ts           # LanceDB 向量嵌入
│   ├── graph-relevance.ts     # 4信号相关性模型
│   ├── wiki-graph.ts          # Louvain 社区检测
│   ├── dedup.ts               # 重复实体检测/合并
│   ├── page-merge.ts          # 页面合并
│   ├── sweep-reviews.ts       # 异步审核系统
│   ├── deep-research.ts       # Deep Research
│   ├── lint.ts                # Wiki 一致性检查
│   ├── enrich-wikilinks.ts    # Wiki链接丰富化
│   ├── frontmatter.ts         # YAML 解析/写入
│   ├── wikilink-transform.ts  # [[wikilink]] 转换
│   ├── image-caption-pipeline.ts  # VLM 图片标注
│   ├── extract-source-images.ts   # 嵌入式图片提取
│   ├── vision-caption.ts      # VLM caption 生成
│   ├── llm-client.ts          # LLM 调用抽象
│   ├── llm-providers.ts       # 多 Provider 支持
│   ├── claude-cli-transport.ts # Claude CLI 子进程
│   ├── tauri-fetch.ts         # Tauri HTTP 封装
│   ├── output-language.ts     # 输出语言检测
│   ├── detect-language.ts     # 源文档语言检测
│   ├── project-store.ts       # 项目状态持久化
│   ├── project-mutex.ts       # 项目锁 (摄入串行化)
│   ├── project-identity.ts    # 项目路径注册表
│   ├── persist.ts             # 通用持久化
│   ├── sources-merge.ts       # 来源合并
│   ├── wiki-page-delete.ts    # 页面删除逻辑
│   ├── wiki-cleanup.ts        # Wiki 清理
│   └── __tests__/            # 大量单元测试
│
├── stores/                    # Zustand 状态管理
│   ├── wiki-store.ts          # Wiki 状态
│   ├── chat-store.ts          # 聊天状态
│   ├── review-store.ts        # 审核队列状态
│   ├── activity-store.ts      # 活动/进度状态
│   ├── research-store.ts      # 研究状态
│   └── update-store.ts        # 更新检查状态
│
├── i18n/                      # 国际化
│   ├── index.ts
│   ├── en.json               # 13,633b 英文翻译
│   ├── zh.json               # 13,470b 中文翻译
│   └── i18n-parity.test.ts   # 中英文 parity 测试
│
├── types/
│   └── wiki.ts               # Wiki 类型定义
│
├── commands/
│   └── fs.ts                 # Tauri FS 命令封装
│
└── test-helpers/
    ├── fs-temp.ts             # 临时文件系统
    ├── mock-stream-chat.ts    # Mock LLM 流
    ├── real-content.ts       # 真实测试内容
    └── scenarios/             # 场景驱动测试数据
```

## 后端架构 (src-tauri/)

```
src-tauri/
├── Cargo.toml                 # Rust 依赖定义
├── Cargo.lock
├── tauri.conf.json           # Tauri 配置
├── tauri.linux/macos/windows.conf.json  # 平台特定配置
├── build.rs
│
├── pdfium/                   # PDFium 二进制 (跨平台)
│   ├── libpdfium.so          # Linux
│   ├── libpdfium.dylib       # macOS
│   └── pdfium.dll           # Windows
│
└── src/
    ├── main.rs               # 入口
    ├── lib.rs                # 库入口
    ├── panic_guard.rs        # Panic 捕获
    ├── proxy.rs              # 代理配置
    │
    ├── commands/             # Tauri IPC 命令
    │   ├── mod.rs
    │   ├── fs.rs             # 文件读写 + 文档解析 (1807行!)
    │   ├── claude_cli.rs     # Claude CLI 子进程管理
    │   ├── extract_images.rs # 嵌入式图片提取 (36k行)
    │   ├── vectorstore.rs    # LanceDB 向量存储
    │   └── project.rs        # 项目管理
    │
    └── types/
        ├── mod.rs
        └── wiki.rs           # Wiki 类型
```

## 依赖生态详细

### 前端主要依赖

| 类别 | 技术 | 版本 |
|------|------|------|
| 桌面框架 | Tauri | 2.x |
| 前端框架 | React | 19.x |
| 样式 | TailwindCSS | 4.2.x |
| UI 组件 | shadcn/ui (base-ui) | 1.3.x |
| 字体 | Geist | 5.2.x |
| Markdown编辑 | Milkdown | 7.20.x |
| 图表渲染 | Mermaid | 11.14.x |
| 数学公式 | KaTeX | 0.16.x |
| 图谱可视化 | sigma.js + graphology | 3.0.x / 0.26.x |
| 社区检测 | graphology-communities-louvain | 2.0.x |
| 文档解析 | calamine, docx-rs | 0.34.x, 0.4.x |
| 向量数据库 | LanceDB (JS客户端) | 0.27.x |
| LLM 调用 | Claude CLI (子进程) | - |
| 国际化 | i18next + react-i18next | 26.x / 17.x |
| 状态管理 | Zustand | 5.0.x |
| Markdown | react-markdown + remark-gfm | 10.x / 4.x |
| 异步 | tokio (Rust) | 1.x |

### Rust 主要依赖

```toml
tauri = { version = "2" }
pdfium-render = "0.9"
lancedb = "0.27.2"
calamine = "0.34.0"
docx-rs = "0.4.20"
tokio = { features = ["process", "io-util", "sync", "macros", "rt"] }
which = "7"          # 路径查找
image = "0.25"       # PNG 编码
base64 = "0.22"      # Base64 序列化
sha2 = "0.10"         # SHA256 去重
tiny_http = "0.12"    # HTTP 服务器
arrow-array = "57"    # LanceDB 数据格式
```

## 文件大小分布

```
src/
├── lib/ingest.ts          66,333 bytes  ← 最大的核心文件
├── src-tauri/src/commands/fs.rs  73,922 bytes  ← 第二大
├── src/components/chat/chat-message.tsx  34,572 bytes
├── src-tauri/src/commands/vectorstore.rs  34,333 bytes
├── src-tauri/src/commands/extract_images.rs  36,837 bytes
└── src/lib/embedding.ts    16,014 bytes
```
