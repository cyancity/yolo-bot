# 员工预设：文员、营销、开发

## 结论

预设本身只是一组默认值：名称、职务、人设、工具权限、技能和开关。这三个预设真正缺的是能力，不是表单。先补三项能力，再上预设。

## 现状

- 办公权限的员工只能读写自己工作目录里的文本，shell 只允许 4 个 cmdlet。它读不了 docx/xlsx 的正文，也生成不了 Office 文件。
- 联网搜索 `web_search` 只开放给开发权限的员工和负责人，办公权限的营销员工搜不了。搜索走 DeepSeek 官方服务，需要配置 `DEEPSEEK_API_KEY`。
- 核心自带的 5 个技能都是协作类，没有 Office 技能，也没有营销技能。
- 外部 Agent 目前只有负责人能调，而且只支持 Kimi（`wb_run_kimi`）。本机的 kimi、omp、opencode 支持 ACP；codex 有 `exec --json`；claude、agy 有 `-p` 加 stream-json。

调研明细见 `tmp/lanes/preset-research-report.md`（不入库）。

## 方案

### 文员：办公权限加 Office 文档工具

- 新增工具 `wb_office`：
  - 读：提取 docx、xlsx、pptx 的正文和表格。
  - 写：Markdown 生成 docx，表格生成 xlsx。
  - 不加第三方依赖，用 Node 自带的 zlib 读写 OOXML。
  - pptx 只读。PDF 不在这次范围内。
- 新增自带技能 `office-documents`：说明什么时候读文件、怎么出表、交付用什么格式。

### 营销：办公权限加联网搜索开关加营销技能

- 员工新增「联网搜索」开关。开启后，办公权限的员工也能用 `web_search` 和 `web_fetch`。
- 搜索服务没配置时，开关下面直接给指引，做法和生图一样。
- 新增两个自带技能：
  - `marketing-research`：选题、竞品和受众调研，结论必须带来源。
  - `marketing-copywriting`：各平台的文案结构、标题和合规要求。

### 开发：两种

- 内置开发：开发权限，有完整 shell、文件读写和联网。人设要求先读代码、改动最小、跑测试、如实汇报。
- 外部 Agent：
  - 员工新增「外部 Agent」设置，可选 Kimi、Codex、Claude Code、OpenCode，按本机检测到的 CLI 列出。
  - 这名员工收到任务后，用 `wb_run_agent` 把任务交给对应的 CLI，在项目目录里执行，核对结果后回报。
  - `wb_run_agent` 由现有的 `wb_run_kimi` 通用化而来，做三类适配：ACP（kimi、opencode、omp）、`codex exec --json`、`claude -p` 加 stream-json。
  - 仍然要求频道绑定项目目录，仍然要经过完整权限审批。
- 这次不做：
  - 跨设备和云端运行。
  - 给外部 Agent 注入 MCP 记忆和协作工具。这两项留到后面。

### 预设入口

- 新建员工时，列出「文员」「营销」「作图」「开发」「外部 Agent」。点选后填好全部默认值。
- 预设依赖的能力还没就绪时，就地提示怎么补，做法和生图一样。
- 预设相关代码从 `workforce-image-provider.tsx` 移到单独的 `workforce-role-presets.tsx`。

## 分工

- Codex astra：外部 Agent 通用化。这是最大的一块。
- Codex astra：Office 文档工具。
- OMP Flash：联网搜索开关的后端；三个自带技能的初稿，由 lead 审。
- lead：全部界面、预设内容把关、端到端验收。

## 验收

每个预设新建一名员工后，在开发实例里真实私信或派一次任务，并截图：

- 文员：读一份 xlsx，再出一份 docx。
- 营销：联网搜索一次，给出带来源的文案。
- 内置开发：在项目目录里改一个小功能，并跑测试。
- 外部 Agent：用 Codex 或 Kimi 完成同一个小功能。

全仓跑 typecheck、test、build、lint。不新增测试，不放宽断言。
