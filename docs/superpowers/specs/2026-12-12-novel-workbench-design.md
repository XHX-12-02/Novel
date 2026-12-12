# Novel Workbench 设计文档

- 日期：2026-12-12
- 状态：设计已确认，待实现
- 项目位置：`c:\BC\project\Novel`

---

## 1. 概述与目标

搭建一个运行在个人电脑上的「小说生产工作台」（Web 界面，浏览器打开 `localhost`）。用户从一个点子出发，经一条有阶段闸门的流水线，自动生成大纲、分章计划和逐章正文，并可在每一步人工干预、确认、重写，最后导出成稿。

核心诉求：
- **单机个人工具**：无登录、无多租户、数据全在本机，一键启动。
- **模型无关**：后端定义统一 LLM 接口，切换模型只改配置文件。
- **阶段闸门 + 逐章精细控制**：大纲/分章计划生成后需用户确认；每章可重写、续写、局部改写。
- **上下文连续**：世界观、人物、风格指南、连续性事实四个资产库在生成时自动结构化注入。

## 2. 范围与非目标

### 2.1 范围内（MVP）
- 管理多本书，每本书走同一条流水线：点子 → 世界观+人物 → 全书大纲 → 分章计划 → 逐章初稿 → 润色导出。
- 两道闸门：大纲、分章计划生成完需确认/修改后才往下走。
- 每章内部操作：重写 / 续写 / 选定一段局部改写。
- 四个资产库：世界观、人物、风格指南、连续性事实，均支持 CRUD，生成时作为上下文注入。
- SSE 流式生成（打字机效果），生成失败可重试，部分产出不丢失。
- 新建作品两种模式：简单创建（空壳直进编辑器）/ 工作流创建（填点子自动拉起到第一道闸门）。
- 导出下载：Markdown / TXT。
- 每次生成留一条可追溯记录。

### 2.2 非目标（不做，避免 scope 膨胀）
- 多用户、登录、权限、云托管、移动端 App、多人实时协作。
- 模型微调/训练。
- 章节版本历史 / git 式历史（先靠导出 + 生成记录兜底）。
- 自动定时备份。
- 一致性自检（列为未来迭代）。

## 3. 技术栈

| 层 | 选型 | 理由 |
|---|---|---|
| 全栈框架 | Next.js 15（App Router）+ React 19 + TypeScript | 单仓单进程，Route Handlers 当后端，一键 `npm run dev` |
| 数据库 | SQLite 单文件（`data/app.db`） | 单机零配置 |
| ORM / 驱动 | Drizzle ORM + `node:sqlite` + drizzle-kit（迁移） | 类型安全、零原生编译、零二进制下载；已实测 Node 24.13.0 下 `node:sqlite` 开箱即用（仅 ExperimentalWarning，无需 flag）。**刻意避开 `better-sqlite3`**——其在 Node 24 下无预编译包、node-gyp 镜像证书问题导致安装失败 |
| UI | Tailwind CSS + shadcn/ui + lucide-react（图标） | 工作台类界面出活快 |
| 服务端状态 | TanStack Query（React Query v5） | 自动缓存/刷新 |
| 流式生成 | Route Handler 返回 SSE，前端 `fetch` + `ReadableStream` 边收边渲染 | 长输出体验好 |
| 测试 | Vitest（配置独立为 `vitest.config.ts`） | 单测 + 端到端冒烟；独立配置避免污染 `tsc -b` 构建类型 |
| Node 版本 | ≥ 23（`engines.node` 声明） | `node:sqlite` 在 23+ 免 flag 稳定可用 |

## 4. 项目结构

```
Novel/
  app/                      # Next.js App Router
    (pages)                 # 工作台各页面
    api/                    # Route Handlers = 后端 API
  db/
    schema.ts               # Drizzle schema（单一真值源）
    client.ts               # node:sqlite 实例 + drizzle；含 getDbPath() 自动建 data/
    migrate.ts              # 启动时自动跑迁移（幂等）
    migrations/             # drizzle-kit 生成的 SQL
  lib/
    llm/
      provider.ts           # LLMProvider 统一接口（模型无关）
      openai-compatible.ts  # 第一个适配器：OpenAI 兼容协议
      factory.ts            # 按配置加载 provider
    prompts/                # 各阶段提示词模板
    pipeline/               # 流水线编排 + 闸门逻辑
    continuity.ts           # 生成前拼装上下文（资产库 + 前文摘要）
    config.ts               # 读模型配置
  components/
    workbench/              # 编辑器、大纲、资产面板等业务组件
    ui/                     # shadcn 基础组件
  hooks/
  styles/
  data/                     # SQLite 文件所在（自动创建，gitignore）
  config/
    models.local.json       # provider / model / apiKey（gitignore，含密钥）
    models.example.json     # 模板，提交进仓库
  docs/superpowers/specs/   # 本设计文档所在
```

`.gitignore` 需包含：`data/`、`config/models.local.json`、`.superpowers/`、`node_modules/`、`.next/`。

## 5. 数据模型

以 **book 为聚合根**，其余表挂 `book_id` 外键；删书时在数据层单一 `deleteBook()` 中级联删除所有关联表（删除逻辑集中在数据层，避免前端/服务层散落导致遗漏脏数据）。

| 表 | 关键字段 | 说明 |
|---|---|---|
| `books` | id, title, premise, stage, stage_status, created_at, updated_at | 聚合根；`stage` 记录当前流水线阶段，`stage_status` 记录待生成/生成中/待确认/已确认 |
| `chapters` | id, book_id, idx, title, plan, content, summary, word_count, status, created_at, updated_at | 每章一行；`summary` 存本章摘要（供后文上下文注入，见 §7.2）；正文可被多次重写覆盖，MVP 不存历史版本 |
| `world_entries` | id, book_id, name, category, content, created_at | 世界观设定库；category 自由分类（金手指/地理/势力/规则…） |
| `characters` | id, book_id, name, role, description, traits, created_at | 人物档案；role 如主角/配角/反派 |
| `style_guides` | id, book_id, content, updated_at | 风格指南，每书一条 |
| `continuity_facts` | id, book_id, fact, source_chapter_id（可空）, created_at | 连续性事实/伏笔，可溯源到某章 |
| `generation_jobs` | id, book_id, chapter_id（可空）, stage, model, prompt_snapshot, output, status, error, created_at | 每次生成留一条：模型、prompt 快照、产出、状态、错误——可追溯、可重跑 |

状态字段用字符串枚举（SQLite 存 text），在 schema 中定义常量联合类型。

迁移：drizzle-kit generate 产出 SQL，启动时 `migrate.ts` 自动应用。**所有 `ALTER TABLE ADD COLUMN` 必须幂等**（try/catch 或先查 `PRAGMA table_info`），保证新库从 v0→最新不崩、旧库升级不崩。

数据库文件路径由 `getDbPath()` 单点决策，首次启动自动 `mkdir data/`；启用 WAL 模式。模型 API Key 不入库，放 `config/models.local.json`。

## 6. 模型抽象层（LLM Provider）

目标：切换模型只改配置，不改代码。

```ts
// lib/llm/provider.ts
interface ChatMessage { role: "system" | "user" | "assistant"; content: string; }
interface GenOpts { model?: string; temperature?: number; maxTokens?: number; signal?: AbortSignal; }

interface LLMProvider {
  id: string;
  streamChat(messages: ChatMessage[], opts: GenOpts): AsyncIterable<string>;
  generateChat(messages: ChatMessage[], opts: GenOpts): Promise<string>;
}
```

- 第一个适配器 `openai-compatible`：走 OpenAI Chat Completions 协议，`baseURL` + `apiKey` + `model` 可配。覆盖 OpenAI、DeepSeek、通义千问、Moonshot、Ollama（其提供 OpenAI 兼容端点）等。
- `factory.ts` 读 `config/models.local.json` 实例化 provider；新增厂商 = 实现接口 + 注册，不动调用方。
- 配置示例（`models.example.json` 进仓库；实际用 `models.local.json` 不进仓库）：
  ```json
  { "provider": "openai-compatible", "baseURL": "https://api.deepseek.com/v1", "apiKey": "sk-xxx", "model": "deepseek-chat" }
  ```
- UI 上生成时可临时切换 model / 调 temperature / max_tokens，不写死。

## 7. 流水线与闸门

### 7.1 阶段顺序（依赖在前，消费在后）
```
① 点子 (premise)
  └─> ② 世界观 + 人物（生成/编辑后落库）
        └─> ③ 全书大纲        ⬢ 闸门 1：确认/修改后才往下
              └─> ④ 分章计划  ⬢ 闸门 2：确认后开写
                    └─> ⑤ 逐章正文（可重写/续写/局部改）
                          └─> ⑥ 润色导出
```
约束性资产（世界观/人物/金手指规则/伏笔）必须先落库冻结，再生成依赖它们的大纲/章纲/正文——避免「先生成后补规则」导致的全局一致性返工。

**「冻结」的语义**：资产库在任何阶段都可继续 CRUD 编辑，不存在过闸门后锁死；"冻结"指**每次生成时，以当前已落库的资产状态做快照注入上下文**。闸门锁定的是阶段产出物（大纲、分章计划），不是资产库本身——用户可在任意阶段补/改资产，下次生成即生效。

**第 ⑥ 阶段「润色导出」在 MVP 中的边界**：导出（Markdown/TXT）为必选；另提供一个**可选的 LLM 润色 pass**（对选中章节或全书跑一次润色/去 AI 味 prompt，结果可预览对比后应用）。更深度的多轮「去 AI 味」专项 pass 列为后续迭代。

### 7.2 上下文注入（`lib/continuity.ts`）
每次生成前结构化拼装 prompt（不只塞自然语言，否则一致性冲突高发）：
- 本书 premise + 风格指南
- 世界观条目列表（name/category/content）
- 人物列表（含是否主角标记、动机、设定）
- 连续性事实 / 伏笔列表
- 生成第 N 章正文时：最近 3~5 章摘要（title + summary，**不是只给标题**）+ 全书大纲 + 本章计划

**章节摘要的来源与刷新**：`chapters.summary` 列在首次生成 / 重写本章时由模型一并产出（prompt 要求同时返回 content 与 summary，按 §13 #1/#2 做结构化解析与归一化）；续写 / 局部改写完成后，对最终正文跑一次轻量摘要刷新该列。摘要缺失时回退为截断正文前 N 字，保证上下文注入永不落空。

### 7.3 每章三种操作
- **重写**：本章计划 + 上文摘要为上下文，整章重新生成并覆盖 content。
- **续写**：现有正文末尾为起点，继续生成追加到 content。
- **局部改写**：用户选中一段文字 + 一句指令，将该段 + 指令 + 上下文发给模型，返回后替换选中文本。

### 7.4 闸门
大纲 / 分章计划阶段产出先进「待确认」态；用户点「确认」才推进 `stage`，点「重新生成」覆盖。流水线编排器在闸门未确认时拒绝推进后续阶段。

## 8. SSE 事件协议

`app/api/generate/route.ts` 返回 `text/event-stream`，前后端共享事件类型定义：

```
{ type: "start",  stage, jobId }
{ type: "delta",  text }          // 流式 token，前端边收边渲染
{ type: "done",   jobId, output } // 完成，落库
{ type: "failed", jobId, error }  // 失败，前端提示可重试
```

- 生成中边收边显示；`done` 时一次性持久化到 DB（避免每 token 写库）。
- 失败时 `generation_jobs` 记 failed 并存 error；已流出的部分内容保留在编辑器，用户可手动续或重试。
- 用户中止：前端 `AbortController` 取消 SSE，服务端停止读取流；已收到的 delta 保留但不写库。

## 9. 界面布局

三区结构（线框草图已在视觉伴侣中确认）：
- **左栏**：书列表（新建作品入口）+ 流水线导航（各阶段，闸门状态用徽章：待确认/已确认）+ 章节目录。
- **中栏**：当前阶段主编辑器（大纲阶段=大纲编辑器；分章阶段=章计划列表；正文阶段=大文本编辑器 + 重写/续写/局部改按钮）。
- **右栏**：上下文面板，内容随阶段变化——正文阶段显示本章计划 + 生成参数 + 「已注入上下文」清单；大纲/分章阶段显示生成按钮 + 确认/重生成；资产阶段显示四个库的编辑入口。

顶栏：App 标题 + 当前书名 + 模型选择器 + 设置。

新建作品弹窗提供创建模式选择：`simple`（空壳直进）/ `prepPipeline`（填点子自动拉起到闸门 1），默认 `prepPipeline`。

## 10. 错误处理与可靠性

| 场景 | 处理 |
|---|---|
| 模型调用失败（网络/超时/401/限流） | job 记 failed + 存 error；前端显示原因 + 重试；已流式部分保留 |
| 未配置 API Key | 启动/生成前校验配置，UI 顶部明确提示，不静默失败 |
| 用户中止生成 | AbortController 取消；已收 delta 保留不写库 |
| 数据库 | WAL 模式；`getDbPath()` 自动建目录；迁移幂等 |
| 删书 | 数据层 `deleteBook()` 级联删所有关联表；UI 危险操作弹确认 |
| 数据安全底线 | 导出下载（后端直接出文件流，不只返回路径）+ `generation_jobs` 可追溯 |

## 11. 测试与验收

### 11.1 测试策略
- **Vitest 单测**（`vitest.config.ts` 独立，不污染构建类型）：
  - provider 适配器流式解析（mock fetch）
  - `continuity.ts` 上下文拼装完整性
  - prompt 模板渲染
  - **迁移幂等性**：新库从 v0→最新不报 duplicate column
- **端到端冒烟脚本**：用 mock provider，创建书 → 生成大纲 → 确认 → 生成分章 → 确认 → 生成一章 → 校验 DB 落库正确。
- **静态检查**：`tsc --noEmit` 全量通过（避坑：未用导入 TS6133、`Record<string,unknown>` 索引需收窄 TS7053、新增字段后同步前端类型/默认值/后端映射避免 TS2741）。
- **手动浏览器验证**：`npm run dev` 起服务，真实走一遍主流程。

### 11.2 验收标准
- 本机能 `npm install && npm run dev` 一键启动。
- 配置好模型后，能从「一个点子」一路生成到**至少一章正文**并导出文件。
- 中间两道闸门可正常确认 / 修改 / 重新生成。
- `tsc --noEmit` 与 Vitest 全绿。

## 12. MVP 范围与迭代路线

**v0.1（本次交付，端到端最小闭环）**：第 2.1 节全部条目。

**后续迭代（不进 v0.1）**：一致性自检、章节版本历史、自动备份、更多模型适配器、批量并发生成、润色阶段多轮「去 AI 味」深度专项 pass（v0.1 仅含单次可选润色 pass）。

## 13. 实现期已知避坑（来自同类项目历史经验）

1. **AI 返回 JSON 解析失败导致前端不显示**：不要无限叠加正则修 JSON。采用双路径：A) prompt 强约束输出（单行、给示例、不得改键名）；B) 解析层用稳健容错解析（提取数组片段、逐章解析或宽松 JSON 库）。解析失败时把原始文本保存/回传，前端提示「AI 输出不可解析」，**不要静默生成默认大纲**。排查顺序：先看后端日志/接口返回体确认是否解析失败，再看前端渲染。
2. **前后端结构归一化**：后端响应层强制输出统一结构（如大纲 `{ outline: [{ chapterNumber, title, summary, keyPoints: [] }] }`），不要把 AI 原始字段（`chapter_number=4`、`chapter_number:5` 等）直接透传；前端只处理一种结构。
3. **新增/改字段必须三处同步**：前端 types 接口、创建默认对象/表单初始值、后端返回映射；可选字段用 `?:` 或给默认值（如 `''`），避免用户输入前就 TS2741 编译失败导致「界面出不来」。
4. **分批生成连续性**：多批生成时必须传「最近 N 章摘要/关键状态」，只传标题信息不足，会系统性放大跨章矛盾。
5. **原生模块陷阱**：Node 24 下不要用 `better-sqlite3`（无预编译 + node-gyp 镜像证书失败），用内置 `node:sqlite`。
6. **Vitest 配置**：独立 `vitest.config.ts`，不要把 test 字段写进 `vite.config.ts`（会触发 `tsc -b` 类型不兼容）。
7. **导出端点**：后端直接出文件流（FileResponse 等价），不只返回服务器路径。
8. **PowerShell 脚本**：避免用 `$PID`/`$pid` 等内置只读变量名，改用 `$procId`。

## 14. 已确认决策清单

- 形态：带 Web 界面的写作工作台（方案 B）
- 生成引擎：模型无关抽象层，前期接 OpenAI 兼容适配器（方案 C）
- 部署：单机个人工具，无登录，本地 SQLite 文件，一键启动（方案 A）
- 自动化程度：阶段闸门 + 逐章精细控制（方案 D）
- 流水线：6 阶段，不做分卷；闸门在大纲与分章计划之后
- 资产库：世界观、人物、风格指南、连续性事实（金手指归世界观、伏笔归连续性事实，自由分类）
- 技术栈：Next.js + React 19 + TS + Drizzle + node:sqlite + Tailwind/shadcn
- 项目位置：`c:\BC\project\Novel`
