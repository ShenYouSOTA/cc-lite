<div align="center">

# cc-lite

**一个最小可用的 Coding Agent 实现**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](#)

</div>

---

本项目用 **~4300 行 TypeScript 代码** 实现了一个最小可用的 Coding Agent，包含 Agent Loop、13 个工具、4 层上下文压缩、记忆系统、技能系统、多 Agent、MCP 集成等核心功能。

## 🚀 快速开始

```bash
git clone https://github.com/ShenYouSOTA/cc-lite.git
cd cc-lite
pnpm install && pnpm run build
```

### 配置 API

**方式一：Anthropic 格式（推荐）**

```bash
export ANTHROPIC_API_KEY="sk-ant-xxx"
export ANTHROPIC_BASE_URL="https://aihubmix.com"  # 可选：使用代理
```

**方式二：OpenAI 兼容格式**

```bash
export OPENAI_API_KEY="sk-xxx"
export OPENAI_BASE_URL="https://api.openai.com/v1"
```

默认模型为 `claude-opus-4-6`，可通过环境变量或命令行参数自定义：

```bash
export CC_LITE_MODEL="claude-sonnet-4-6"    # 环境变量方式
pnpm start -- --model gpt-4o                     # 命令行方式（优先级更高）
```

### 运行

```bash
pnpm start                    # 交互式 REPL 模式（推荐）
pnpm start -- --resume        # 恢复上次会话继续对话
pnpm start -- --yolo          # 跳过安全确认（危险命令自动执行）
pnpm start -- --plan          # Plan 模式：只分析不修改
pnpm start -- --accept-edits  # 自动批准文件编辑
pnpm start -- --dont-ask      # CI 模式：需确认的操作自动拒绝
pnpm start -- --max-cost 0.50 # 费用限制（美元）
pnpm start -- --max-turns 20  # 轮次限制
```

全局安装后可在任意目录使用：

```bash
pnpm link                     # 全局安装
cd ~/your-project
cc-lite                       # 直接启动
```

### REPL 命令

| 命令 | 功能 |
|------|------|
| `/clear` | 清空对话历史 |
| `/cost` | 显示累计 token 用量和费用估算 |
| `/compact` | 手动触发对话压缩 |
| `/memory` | 列出所有已保存的记忆 |
| `/skills` | 列出可用的技能 |
| `/<skill>` | 调用已注册的技能（如 `/commit`） |

## ⚡ 核心能力

- **Agent 循环**：自动调用工具、处理结果、持续迭代，直到任务完成
- **13 个工具**：读写编辑文件（mtime 防护）、搜索、Shell、WebFetch、ToolSearch（延迟加载）、技能、子 Agent、Plan Mode
- **流式输出**：逐字实时显示，Anthropic + OpenAI 双后端，streaming 工具早期执行
- **并行工具执行**：只读工具（read_file、grep_search 等）自动并发，2-3x 加速
- **4 层上下文压缩**：budget 截断 → stale snip → microcompact → auto-compact + 大结果持久化（>30KB 写磁盘）
- **权限系统**：5 种模式 + `.claude/settings.json` 声明式 allow/deny 规则 + 16 个危险命令正则
- **记忆系统**：4 类型记忆 + 语义召回（sideQuery 调模型选择相关记忆）+ 异步预取
- **技能系统**：`.claude/skills/` 目录加载，支持 inline 注入和 fork 子 Agent 两种执行模式
- **多 Agent**：Sub-Agent fork-return 模式（3 内置类型 + `.claude/agents/` 自定义类型）
- **MCP 集成**：JSON-RPC over stdio 连接外部工具服务器，动态工具发现与调用转发
- **System Prompt**：@include 语法递归引入、.claude/rules/ 自动加载、模板变量替换
- **Extended Thinking**：支持 Anthropic 扩展思考（`--thinking`），adaptive/enabled/disabled 三模式
- **预算控制**：`--max-cost` 费用限制 + `--max-turns` 轮次限制，超限自动停止
- **会话持久化**：自动保存对话，`--resume` 恢复上次会话
- **跨平台**：Windows / macOS / Linux，自动检测 shell（PowerShell / bash / zsh）
- **错误恢复**：API 限流/过载时指数退避 + 随机抖动重试（最多 3 次），Ctrl+C 优雅中断

## 📁 项目结构

```
src/
├── agent.ts        # Agent 循环：流式、并行执行、4 层压缩、预算   (1501 行)
├── tools.ts        # 工具：13 工具 + mtime 防护 + 延迟加载       (858 行)
├── cli.ts          # CLI 入口：参数解析、REPL、预算 flags         (371 行)
├── memory.ts       # 记忆系统：4 类型 + 语义召回 + 异步预取       (376 行)
├── mcp.ts          # MCP 客户端：JSON-RPC over stdio             (266 行)
├── prompt.ts       # System Prompt：@include + 模板 + 注入       (230 行)
├── ui.ts           # 终端输出：彩色显示、格式化、子 Agent 显示    (211 行)
├── subagent.ts     # 子 Agent：3 内置 + 自定义 Agent 发现         (199 行)
├── skills.ts       # 技能系统：目录发现 + inline/fork 双模式      (175 行)
├── session.ts      # 会话持久化：保存/恢复/列表                   (63 行)
├── frontmatter.ts  # 共享 YAML frontmatter 解析器                (41 行)
                                                    总计: ~4291 行
```

## 🏗️ 架构图

```
用户输入
  │
  ▼
┌─────────────────────────────────────┐
│          Agent Loop                 │
│                                     │
│  消息历史 → API (流式) → 实时输出   │
│       ▲                   │         │
│       │              ┌────┴───┐     │
│       │              │文本输出│     │
│       │              │工具调用│     │
│       │              └────┬───┘     │
│       │                   │         │
│       │   ┌───────┐ ┌────▼───┐     │
│       │   │截断保护│←│工具执行│     │
│       │   └───────┘ └────┬───┘     │
│       │                   │         │
│       │   ┌───────────────▼───┐     │
│       └───│Token 追踪 + 压缩 │     │
│           └───────────────────┘     │
└─────────────────────────────────────┘
  │
  ▼
任务完成 → 自动保存会话
```

## 📄 License

MIT
