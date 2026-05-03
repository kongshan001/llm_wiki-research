# Rust 后端：文件解析、向量化存储

## 命令模块概览

```
src-tauri/src/commands/
├── fs.rs              # 73,922 bytes — 文件读写 + 文档解析
├── claude_cli.rs      # 12,042 bytes — Claude CLI 子进程管理
├── extract_images.rs  # 36,837 bytes — 嵌入式图片提取
├── vectorstore.rs     # 34,333 bytes — LanceDB 向量存储
└── project.rs         # 7,306 bytes — 项目管理
```

## fs.rs — 文件读写与文档解析

### read_file 命令

```rust
#[tauri::command]
pub async fn read_file(path: String) -> Result<String, String> {
  tauri::async_runtime::spawn_blocking(move || {
    // spawn_blocking 是必须的！
    // PDF/Office 解析可能阻塞 10 秒以上
    // 直接在 async fn 内做会阻塞 tokio worker

    let ext = path.extension().to_str().to_lowercase()

    match ext.as_str() {
      "pdf"  => extract_pdf_text(&path),
      "docx" | "pptx" | "xlsx" => extract_office_text(&path, ext),
      "png" | "jpg" | ...      => Ok("[Image: filename (size)]"),
      _ => fs::read_to_string(&path),
    }
  }).await
}
```

### PDF 文本提取 (pdfium-render)

```rust
// PDF 解析使用 pdfium-render (PDFium FFI 绑定)
// 支持: 文本提取、嵌入式图片提取

fn extract_pdf_text(path: &str) -> Result<String, String> {
  // 加载 PDFium 库 (bundled in pdfium/ dir)
  // 逐页渲染文本
  // 返回纯文本
}
```

### Office 文档解析 (calamine + docx-rs)

```rust
// calamine: Excel (.xlsx, .xls, .ods)
// docx-rs: Word (.docx)
// 注意: 不支持旧版 .doc / .xls / .ppt

fn extract_office_text(path: &str, ext: &str) -> Result<String, String> {
  match ext {
    "xlsx" | "xls" | "ods" => {
      // calamine 读取第一个 sheet
      let mut workbook: Xlsx<BufReader<File>> = open_workbook()?;
      let sheet = workbook.ws_iter().next();
      // 返回 tab-separated 文本
    }
    "docx" => {
      // docx-rs 解析 document.xml
      let doc = Document::read_from_file(path)?;
      // 返回纯文本
    }
    _ => unreachable!()
  }
}
```

### 支持的文件格式

```rust
const OFFICE_EXTS: &[&str] = &["docx", "pptx", "xlsx", "odt", "ods", "odp"];
const IMAGE_EXTS: &[&str] = &["png", "jpg", "jpeg", "gif", "webp", "bmp", ...];
const MEDIA_EXTS: &[&str] = &["mp4", "webm", "mov", "avi", ...];
const LEGACY_DOC_EXTS: &[&str] = &["doc", "xls", "ppt", "pages", ...];
```

## extract_images.rs — 嵌入式图片提取

### Phase 1 多模态: 从 PDF/Office 提取嵌入图片

```rust
// 提取流程:
// 1. PDF: 遍历页面对象，提取 XObject 图像流
// 2. Office: 解压 OOXML (ZIP)，提取 media/ 目录
// 3. 转为 PNG (image crate)
// 4. 保存到 wiki/media/<source-slug>/
```

```rust
pub async fn extract_images(
  project_path: String,
  source_path: String
) -> Result<Vec<SavedImage>, String> {
  let ext = source_path.extension().to_str().to_lowercase()

  match ext.as_str() {
    "pdf" => extract_from_pdf(source_path, target_dir),
    "docx" | "pptx" | "xlsx" => extract_from_ooxml(source_path, target_dir),
    _ => Ok(vec![])
  }
}
```

### PNG 重新编码

```rust
// image crate: RGBA bitmap → PNG
// PDFium 输出原始 RGBA bitmap
// image::ImageBuffer::from_raw(width, height, rgba_data)
// .write_to(&mut cursor, ImageFormat::Png)?
```

### SHA256 去重

```rust
// 图片缓存: 如果 SHA256 相同，不重复保存
// Phase 3 规划: dedup cache → same image = same caption
let hash = sha256(&png_bytes[..]);
if !cache.contains(&hash) {
  save_to_disk(&hash, &png_bytes)?;
  cache.insert(hash);
}
```

## vectorstore.rs — LanceDB 向量存储

### v1 vs v2 架构

```rust
// v1: 每页一行 (page_id → vector)
// v2: 每 chunk 一行 (chunk_id → vector)
// v2 支持: chunk 内搜索、heading path、snippet
```

### 表结构

```rust
// v2 表: wiki_chunks_v2
struct ChunkRow {
  page_id: String,         // 页面 ID (非 primary key)
  vector: FixedSizeList<Float32, dim>,  // 1536 或 3072 维
}

// dim 由 embedding 模型决定:
// - text-embedding-3-small: 1536
// - text-embedding-3-large: 3072
```

### 注入向量

```rust
#[tauri::command]
pub async fn vector_upsert_chunks(
  project_path: String,
  page_id: String,
  chunks: Vec<ChunkUpsertInput>,  // [{chunk_index, chunk_text, heading_path, embedding}]
) -> Result<(), String> {
  // 1. 验证 page_id (白名单过滤)
  validate_page_id(&page_id)?

  // 2. 构建 Arrow RecordBatch
  // 3. LanceDB upsert (根据 page_id + chunk_index)

  // 脏数据处理:
  // upsert 前先 delete 旧 chunks (同一 page_id 可能有旧版本)
}
```

### 搜索

```rust
// 不在本模块执行搜索 (搜索在前端 lib/embedding.ts)
// 这里只负责写入和删除
```

## 项目管理 (project.rs)

```rust
#[tauri::command]
pub async fn create_project(
  name: String,
  template: String,  // "research" | "reading" | "personal" | ...
  path: String
) -> Result<ProjectConfig, String>

#[tauri::command]
pub async fn get_projects() -> Result<Vec<ProjectSummary>, String>
```

## panic_guard.rs

```rust
// 捕获所有 panic，转为错误返回
// 避免 Tauri 命令 panics 崩溃整个应用

pub fn run_guarded<T>(name: &str, f: impl FnOnce() -> T) -> Result<T, String> {
  std::panic::catch_unwind(AssertUnwindSafe(f))
    .map_err(|_| format!("{} panicked", name))
}
```

## 平台特定配置

```json
// tauri.linux.conf.json
{ "build": { "devtools": true } }

// tauri.macos.conf.json
{ "build": { "minimumSystemVersion": "10.15" } }

// tauri.windows.conf.json
// 无特殊配置
```
