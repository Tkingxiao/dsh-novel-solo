# dsh-novel-solo

DeepSeek Harness 的「单核写作」插件：一个 **子 agent 并发数量设置** + 一套**完整的小说创作预设**（persona）。面向量化小模型做工具瘦身与写作审核约束，适合本机小说创作。支持 **dsh 0.2.2 系列及以后**，包括 **0.3.0-alpha.1**。插件版本：**0.4.0**。

## 特性

- **GUI 设置**：在插件页（左侧栏「插件」）提供「子 agent 数量（1-12）」设置卡片，随插即用，支持中/英双语。
- **完整创作预设**：随插件附带 `novel-solo` 预设，内置自驱写作 persona——按固定流水线完成 叙事方法 → 核心世界观 → 名词索引 → 大纲 → 章节目录 → 人物档案 → 逐章写作 → 章节审核 → 全书终审与合订。
- **量化安全协议**：输出只用常用汉字/普通标点、禁 JSON、禁转义、少用易崩 token；非必要不调工具、一次只调一个。
- **审核闭环**：每章必审（绿黄红三色），A–H 八个维度（设定/人物性格/目录/叙事/正文规则/禁AI腔/剧情逻辑/物理一致性），审核报告落盘为 md；全书完成后统一终审并合订为单本书。
- **禁AI腔**：按六维度判定（句式模板/词汇套话/情绪直给/结构雷同/信息稀释/人物失真），区分叙述层重复与人设层一致，写作与审核共用。
- **工具瘦身**：预设内行级禁用 shell/jobs/skills/goals/web 等整行工具，压缩工具目录 schema。
- **版本化写作**：每章 `第N章-章节名字-vX.md`，整章重写先复制 v(X+1)、旧版永不覆盖。

## 安装

```sh
dsh plugin --profile web add "dsh-novel-solo"
dsh web
```

打开插件页（左侧栏「插件」）即可看到 dsh-novel-solo 的「子 agent 数量」卡片。

## 宿主版本兼容性

兼容下限为 **0.2.2 系列**。声明范围 `>=0.2.2-0 || >=0.2.3-0 || >=0.3.0-0` 在普通 npm semver 下显式接纳已知预发布系列，包括目标 `0.3.0-alpha.1`；更早宿主系列不再支持。客户端接纳 React 18 和 19。预设以 profile patch 的声明式 `@deepseek-ai/dsh-agent-preset` 行交付，数量存进本包 volatile `Config`；装载判定只看 `engines.dsh`。

当前验证的宿主源码基准为 **0.3.0-alpha.1**（`741a7ae1`）。宿主 inventory、五插件配置 dump、headless 预设、同 profile Web 检查及插件本地验证均通过；Web 检查不等于 GUI 或桌面应用测试。调用链、可复用升级步骤、验证范围和未覆盖项见[宿主适配手册](docs/host-adaptation.md)。`template/agent.cordis.yml` 是 `cordis.patch.yml` 生成区的来源；修改后执行 `npm run sync:preset`。

## 子 agent 数量如何影响行为

DSH 的 `agent/request` 瀑布用于改写请求控制参数，已准备的 provider/model/reasoning 路由保持固定，提示词与历史应走各自的记录接口。本插件用文件传递数量：

1. 修改数量并点击**保存**。卡片经 `configForms` 写入宿主 profile patch，这是事实源。宿主拒绝或传输错误会显示失败，并恢复宿主值。
2. 装载和 `loader/volatile-update` 时，node 半区将合法整数原子镜像到 `<dshHome>/.dsh-novel-solo-data/agent-count.json`；启动时写入失败会拒绝插件激活。
3. persona 行在预设激活时用 `!!js` 的 `createRequire(baseUrl)` 解析已安装包，读取其 `template/persona.md`，把 `并发上限 N=<数字>` 换成镜像值。缺失资源或损坏镜像会明确拒绝激活，不会悄悄丢掉写作规范。
4. `N=1` 时主代理写作，`N>1` 时委派写作；审核始终独立派发，包括 `N=1`。所有子代理共用宿主活动容量（目标宿主默认 8），本插件设置 12 不会提高宿主硬限制。两种委派工具都设置 `maxDepth: 1`。

> **保存后重启宿主**才能重建已挂载预设的 persona。镜像会实时更新，现有预设版本仍保留激活时捕获的文本。

## 预设内容速览

persona 正文在 `template/persona.md`；`template/agent.cordis.yml`（同步进 `cordis.patch.yml`）负责它周围的工具行。内容：

| 区块 | 内容 |
|---|---|
| 分工模式 | 并发上限锚点 `N=1`（默认），N=1 / N>1 两种执行路径 |
| 量化安全铁律 | 输出与工具调用的最优先级约束 |
| 六类文档标准结构 | 叙事方法 / 核心世界观 / 名词索引 / 大纲 / 章节目录 / 人物档案 逐字段模板 |
| 写作与审核规范 | 正文规则、禁AI腔清单、章节审核 A–H + 绿黄红、审核报告 md、全书终审与合订 |
| 工具使用标准 | read/write/edit/glob/grep/subagent 等逐工具铁律 |
| 项目与纪律 | 项目目录＝工作目录下的 `项目名` 文件夹；路径一律取运行时上下文给出的 Current working directory 或 `working_directory` 工具，不写模板变量、一次只做一件事等 |

## 工具瘦身

预设通过行级 `disabled: true` 硬禁用：`tool-bash`、`tool-jobs`、`skill-filesystem`、`tool-skill`、`tool-goal`、`plan-mode`、`subagent_codex`、`subagent_claude_code`、`workflow-ptc`、`tool-workflow`、`tool-ralph`、`tool-todo`、`tool-web`。保留 `tool-fs`（read/write/edit，关闭 `read_image` 和新版默认增加的 `apply_patch`）、`tool-fs-search`（glob/grep）、`str-replace-editor`（view/create/str_replace/insert）、`tool-pwsh`（仅文件系统管理：改名、删除文件与文件夹）、`subagent`/`subagent_fork`。

另外禁用 `tool-schedule`、`command-goal`、`tool-present`、`plugin-manager` / `plugin-market` 的 `tools`。预设提供完整组合，宿主 `standard` 中未列出的行不会自动混入。`complete: true` 下不挂载 `agent-instructions` 和 `time-context`，必需的工作目录运行时上下文仍保留。`tool-subagent-control` 提供共享控制；目标宿主包含 `list_agents`、`wait_agent`、`send_message`、`interrupt_agent`，不再装载独立发现子路径。提问工具实际名为 `ask_user_question`。

随包还携带一个 **preset 作用域**的 vendored 插件（仅对挂载 `novel-solo` 预设的会话生效）：

- `template/plugins/llm-tool-choice-pin/index.mjs`（出口名 `dsh-novel-solo/plugins`）— 把 `llama` provider 的 `toolChoice` 钉为 `auto`，让 `edit` 等保留工具可被调用（小模型下避免每次请求都做工具决策）。

## 文件结构

```
lib/index.js        node 半区：原子数量镜像 + volatile Config + 设置页策略
lib/client.js       浏览器半区：数量暂存、保存与错误状态，经 configForms 挂到 plugins.item
cordis.patch.yml    安装进 web profile 的层：插件行 + 声明式 novel-solo 预设行
cordis.yml          开发用 overlay：只插插件行、不带预设
template/           novel-solo 预设（agent.cordis.yml + persona.md + preset.yml + vendored 插件），随包分发
scripts/sync-preset-patch.mjs  把 template/agent.cordis.yml 同步进 patch 的生成区，`--check` 校验一致性，并拦下 persona 里宿主不认识的 `{{变量}}`
package.json        dsh.bundle / dsh.client 元数据，使插件可被插件市场/清单识别
docs/host-adaptation.md  可复用宿主升级手册与当前验证基准
tests/              插件入口回归与可选目标宿主源码 Settings 联调
```

`npm run check` 语法检查两半区及 LLM hook，校验 patch/模板同步，并拒绝 persona 中未注册的变量（目标宿主注册 `provider` / `model`）。开发验证命令：

```sh
npm ci --ignore-scripts --legacy-peer-deps
npm run check
npm test
npm run test:host -- <只读宿主源码目录>
npm pack --dry-run
```

`test:host` 使用目标仓已安装的 tsx hook 和源码模块，不修改宿主源码；它检查 Settings 持久化、非法写入、插件实例身份、重启及 persona 路径，不代替 GUI 或真实模型烟测。其余入口回归使用已安装 Cordis 及客户端 hooks 夹具。生产 peer 由宿主提供；开发安装加 `--legacy-peer-deps` 避免另行拉取完整宿主图。

## 环境变量

| 变量 | 作用 | 默认 |
|---|---|---|
| `DSH_HOME` | dsh 根目录 | `~/.dsh` |

## 历史模型测试

原插件曾在以下环境使用本地模型完成完整测试；这些性能数据没有在本次宿主适配时重新测量：

- **运行框架**：llama.cpp（`llama-b10615-bin-win-cuda-13.3-x64`）
- **测试模型**：`Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-IQ4_XS.gguf`
- **上下文**：`ctx=65536`，`reasoning on`
- **设备**：笔记本 RTX 4060 8G + 32G 内存 + AMD 7840H CPU
- **实测成绩（约 1 万字文本小说）**：22 token/s，缓存命中 98%；输入 78.8k / 输出 36.9k / 缓存 2.3M；22 轮 63 步，总耗时 1 小时 03 分 42 秒

**关键启动参数（llama-server）**：

```sh
llama-server.exe -m <model.gguf> --no-mmproj --load-mode none --n-cpu-moe 30 -c 65536 -ngl 999 -t 12 -b 1024 -ub 512 -ctk q8_0 -ctv q8_0 -fa on --fit off --no-warmup --poll 0 --temp 0.85 --top-k 20 --top-p 0.95 --min-p 0.05 --repeat-penalty 1.35 --presence-penalty 0.2 --frequency-penalty 0.2 --dry-multiplier 0.8 --dry-base 1.75 --jinja --reasoning on --reasoning-effort medium --reasoning-budget 2048 --reasoning-format deepseek --reasoning-preserve --cont-batching -np 1 --alias "qwen3.6-novel-nsfw-reason" --port 8090 --host 127.0.0.1 --ui --keep -1 --cache-ram 4096 --ctx-checkpoints 64
```

## 参考来源

本插件的设计参考自 [sailoumili/novel-writer](https://github.com/sailoumili/novel-writer)。

## 许可证

本项目采用 [MIT + NO CLAUDE 许可（MITNC-1.0）](LICENSE)。

授权条款即标准 MIT——可使用、复制、修改、合并、发布、分发、再许可与销售——只增加一条排除：不向 Anthropic, PBC 及其关联公司，以及它们运营的模型、爬虫与自动化系统（含 Claude、Claude Code）授予任何权利，包括抓取、训练、微调、评测、蒸馏与合成数据生成。其余各方仍在同样的声明保留与免责条款下享有完整的 MIT 许可权利。
