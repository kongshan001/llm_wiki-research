# Claude CLI 集成：子进程传输架构

## 核心设计思路

LLM Wiki 不依赖 HTTP API 调用 LLM，而是通过 **Claude Code CLI 子进程** 通信:

```
用户机器上已有 Claude Code CLI (OAuth 登录过)
LLM Wiki 复用这个订阅，不需单独的 API Key
```

## 调用链路

```
Frontend (TypeScript)
  └─ claude-cli-transport.ts
      ├─ createClaudeCodeStreamParser()
      └─ streamClaudeCodeCli()
          │
          ├─ invoke("claude_cli_spawn", payload)  ← Tauri IPC
          │
          └─ listen("claude-cli:{streamId}")       ← Tauri Event
              │
              └─ onToken(token)  → UI 更新
                  ...
              └─ listen("claude-cli:{streamId}:done")  ← 完成信号

Rust Backend (src-tauri/src/commands/claude_cli.rs)
  └─ claude_cli_spawn(streamId, model, messages)
      ├─ find_claude_command()  → which "claude"
      ├─ Command::new(claude)
      │   .arg("-p")
      │   .arg("--output-format=stream-json")
      │   .arg("--input-format=stream-json")
      │   .arg("--verbose")
      │   .arg("--model=<model>")
      ├─ stdin: 逐行写入 JSON 格式对话历史
      ├─ stdout: BufReader 按行读取 → emit Tauri event
      └─ stderr: 后台收集 → :done 事件携带
```

## Claude CLI 参数

```rust
cmd.arg("-p")                              // 提示模式 (非交互)
cmd.arg("--output-format=stream-json")     // 流式 JSON 输出
cmd.arg("--input-format=stream-json")      // 流式 JSON 输入
cmd.arg("--verbose")                       // 详细输出 (含 delta)
cmd.arg("--model=<model>")                 // 指定模型
```

## stream-json 协议

### stdin 格式 (逐行写入)

```json
{"type":"system","message":{"role":"system","content":[{"type":"text","text":"系统提示词..."}]}}
{"type":"user","message":{"role":"user","content":[{"type":"text","text":"用户消息..."}]}}
{"type":"assistant","message":{"role":"assistant","content":[{"type":"text","text":"助手回复..."}]}}
```

**注意**: `content` 必须是**数组**而非字符串，否则 CLI 会崩溃。

### stdout 格式

```json
// 增量文本 (type=stream_event)
{"type":"stream_event","event":{"type":"content_block_delta","delta":{"type":"text_delta","text":"这是"}}}

// 完整消息 (type=assistant)
{"type":"assistant","message":{"role":"assistant","content":[{"type":"text","text":"这是完整回复"}]}}
```

## Parser 设计 (claude-cli-transport.ts)

```typescript
function createClaudeCodeStreamParser() {
  let sawDelta = false        // 是否见过增量事件
  let emittedFromAssistant = ""  // 已发送的文本

  return function parseLine(line): string | null {
    const evt = JSON.parse(line)

    // 路径1: 增量事件 (优先，token级精度)
    if (evt.type === "stream_event") {
      const event = evt.event
      if (event?.type === "content_block_delta") {
        sawDelta = true
        return event.delta.text  // 增量返回
      }
      return null
    }

    // 路径2: 完整消息 (兜底)
    if (evt.type === "assistant") {
      const text = extractText(evt.message.content)

      if (sawDelta) {
        // 增量已覆盖，跳过
        return null
      }
      if (text.startsWith(emittedFromAssistant)) {
        // 增量追加
        const novel = text.slice(emittedFromAssistant.length)
        emittedFromAssistant = text
        return novel || null
      }
      // 非前缀变化，整段发送
      emittedFromAssistant = text
      return text
    }

    return null  // 其他事件类型忽略
  }
}
```

## 错误诊断 (buildExitError)

```typescript
// 三层诊断，按优先级:
if (/unauthenticated|please.*log\s*in/i.test(stderr)) {
  return "Claude Code CLI is not authenticated. Please run `claude` to login."
}
if (stderr) {
  return `claude CLI exited with code ${code}: ${stderr}`
}
if (unparsedStdout) {
  return `claude CLI exited with code ${code} (no stderr).\nCaptured stdout: ${unparsedStdout}`
}
return `claude CLI exited silently with code ${code}. Try running 'claude -p' in terminal.`
```

## 检测命令 (claude_cli_detect)

```rust
// 3 秒超时检测 CLI 是否可用
async fn claude_cli_detect() -> Result<DetectResult, String> {
  let path = find_claude_command()?  // which::which("claude")

  let output = tokio::time::timeout(
    Duration::from_secs(3),
    Command::new(&path).arg("--version").output()
  ).await?

  // 检测 macOS Gatekeeper quarantine
  if stderr.contains("quarantine") {
    return Ok(DetectResult {
      error: Some("Binary quarantined — try: xattr -d com.apple.quarantine <path>")
    })
  }
}
```

## 子进程管理 (ClaudeCliState)

```rust
#[derive(Default)]
pub struct ClaudeCliState {
  children: Arc<Mutex<HashMap<String, Child>>>
}

// 注册
state.children.lock().await.insert(stream_id.clone(), child);

// 终止
#[tauri::command]
async fn claude_cli_kill(stream_id: String) -> Result<(), String> {
  if let Some(mut child) = state.children.lock().await.remove(&stream_id) {
    let _ = child.start_kill();  // SIGKILL
  }
  Ok(())
}
```

## 与 HTTP API 的对比

| 方面 | HTTP API (OpenAI/Anthropic) | Claude CLI 子进程 |
|------|------------------------------|-------------------|
| **认证** | API Key | Claude Code OAuth |
| **网络** | 需要互联网 | 需要互联网 |
| **延迟** | 直接 HTTP | stdin/stdout IPC |
| **成本** | 按 token 付费 | 复用 Claude Code 订阅 |
| **隔离性** | 共享配额 | 独立进程 |
| **中断支持** | AbortSignal | SIGKILL |
| **配置复杂度** | 需要 API Key | `claude` 命令即可 |

## Windows 兼容性

```rust
#[cfg(windows)]
{
  // Windows 上查找 claude.cmd 或 claude.exe
  if let Ok(path) = which::which("claude.cmd") {
    return Ok(path);
  }
  if let Ok(path) = which::which("claude.exe") {
    return Ok(path);
  }
}
```

最近 PR #107 修复了 Windows 上的 Claude CLI spawn 问题。
