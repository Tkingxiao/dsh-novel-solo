# dsh-novel-solo

A **single-author novel-writing plugin** for DeepSeek Harness: a **subagent concurrency setting** plus a **complete novel-creation preset** (persona). It is tuned for quantized small models, with a slim tool catalog and writing/review instructions. Supports the **dsh 0.2.2 series and later**, including **0.3.0-alpha.1**. Plugin version: **0.4.0**.

## Features

- **GUI setting**: a "Subagent count (1-12)" card on the plugin page (left rail → Plugins), with built-in zh/en i18n.
- **Full creation preset**: ships the `novel-solo` preset with a self-driven persona that follows a fixed pipeline — 叙事方法 (narrative method) → 核心世界观 (core worldview) → 名词索引 (noun index) → 大纲 (outline) → 章节目录 (chapter list) → 人物档案 (character files) → chapter-by-chapter writing → per-chapter review → final whole-book review & assembly.
- **Quantized-safe protocol**: plain CJK + common punctuation only, no JSON, no escapes, avoids fragile tokens; minimal tool calls, one at a time.
- **Review loop**: every chapter is reviewed (green/yellow/red) across 8 dimensions (setting / character / catalog / narrative / text rules / AI-cliché / plot logic / physical consistency); each report is written to a markdown file; when all chapters pass, a whole-book review runs and the book is assembled.
- **No AI clichés**: judges AI-flavor across six dimensions (sentence templates / stock vocabulary / emotion telling / structural sameness / diluted information / character distortion), distinguishing narrator-level repetition from character-level consistency; shared by writing and review.
- **Slimmed catalog**: hard-disables whole tool rows (shell / jobs / skills / goals / web) inside the preset to shrink the tool schema.
- **Versioned writing**: each chapter is `第N章-章节名字-vX.md`; full-chapter rewrites first copy to v(X+1) and never overwrite older drafts.

## Install

```sh
dsh plugin --profile web add "dsh-novel-solo"
dsh web
```

Then open the plugin page (**Plugins** in the left rail) and the dsh-novel-solo "Subagent count" card appears.

## Host compatibility

The compatibility floor is the **0.2.2 series**. The declared range `>=0.2.2-0 || >=0.2.3-0 || >=0.3.0-0` explicitly admits the known prerelease lines with ordinary npm semver, including the target `0.3.0-alpha.1`. Earlier host series are unsupported. The client accepts React 18 and 19. The preset arrives as a declarative `@deepseek-ai/dsh-agent-preset` row in the profile patch; the count lives in this plugin's volatile `Config`. Loadability is decided by `engines.dsh` alone.

The current verified host source baseline is **0.3.0-alpha.1** (`741a7ae1`). Host inventory, five-plugin config dumps, headless presets, combined Web checks, and plugin-local validation pass. The combined Web checks are not GUI or desktop-app tests. See the reusable [Host adaptation guide](docs/host-adaptation.md) for call chains, upgrade steps, current verification scope, and remaining limits. `template/agent.cordis.yml` is the source for the generated region in `cordis.patch.yml`; use `npm run sync:preset` after editing it.

## How the subagent count takes effect

DSH's `agent/request` waterfall edits request controls; the prepared provider/model/reasoning route stays fixed, and prompt/history changes belong to their own recorded interfaces. This plugin wires the count through a file:

1. Edit the number and choose **Save**. The card writes through `configForms` to the host profile patch, the source of truth. A refusal or transport error is shown and the card restores the host value.
2. On load and `loader/volatile-update`, the node half atomically mirrors the validated integer to `<dshHome>/.dsh-novel-solo-data/agent-count.json`. A startup write failure rejects plugin activation.
3. At preset activation, the persona's `!!js` uses `createRequire(baseUrl)` to resolve the installed package and reads its `template/persona.md`. It replaces `并发上限 N=<number>` with the mirrored number. Missing resources or corrupt mirrors reject activation rather than silently dropping the writing instructions.
4. `N=1` keeps writing with the main agent; `N>1` delegates writing. Reviews always use independent children, including at `N=1`. All children share the host's active capacity (default 8 in the target host); raising this plugin's count to 12 does not raise that host limit. Both delegation tools use `maxDepth: 1`.

> **Restart the host after saving** to rebuild a mounted preset's persona. The mirror refreshes live, but the existing preset revision retains the text captured at activation.

## Preset at a glance

The persona body lives in `template/persona.md`; `template/agent.cordis.yml` (mirrored into `cordis.patch.yml`) carries the tool rows around it. Content:

| Section | Content |
|---|---|
| Division of labor | concurrency anchor `N=1` (default), with N=1 / N>1 execution paths |
| Quantized-safe rules | top-priority constraints on output and tool calls |
| Six-doc standard structures | per-field templates for 叙事方法 / 核心世界观 / 名词索引 / 大纲 / 章节目录 / 人物档案 |
| Writing & review rules | chapter rules, AI-cliché lists, A–H review dimensions + green/yellow/red, md review reports, whole-book review & assembly |
| Tool usage standards | per-tool rules for read/write/edit/glob/grep/subagent, etc. |
| Project & discipline | the project dir is the `项目名` folder under the working directory; paths come from the runtime context's Current working directory or the `working_directory` tool — never from a template variable — one thing at a time |

## Tool slimming

The preset hard-disables these rows via `disabled: true`: `tool-bash`, `tool-jobs`, `skill-filesystem`, `tool-skill`, `tool-goal`, `plan-mode`, `subagent_codex`, `subagent_claude_code`, `workflow-ptc`, `tool-workflow`, `tool-ralph`, `tool-todo`, `tool-web`. It keeps `tool-fs` (read/write/edit, with `read_image` and the newer default `apply_patch` switched off), `tool-fs-search` (glob/grep), `str-replace-editor` (view/create/str_replace/insert), `tool-pwsh` (filesystem management only: rename/delete files & folders), and `subagent`/`subagent_fork`.

Other disabled rows are `tool-schedule`, `command-goal`, `tool-present`, and the `tools` entries of `plugin-manager` / `plugin-market`. The preset is a complete composition, so unlisted rows from the host's `standard` preset do not merge in. `agent-instructions` and `time-context` are omitted under `complete: true`. Required working-directory runtime context remains available. `tool-subagent-control` owns shared controls; in the target host it supplies `list_agents`, `wait_agent`, `send_message`, and `interrupt_agent`. No separate discovery subpath is loaded. The question tool is `ask_user_question`.

It also ships a **preset-scoped** vendored plugin (active only for sessions mounting the `novel-solo` preset):

- `template/plugins/llm-tool-choice-pin/index.mjs`, exported as `dsh-novel-solo/plugins` — pins `toolChoice` to `auto` for the `llama` provider so retained tools like `edit` stay callable (avoids per-request tool decisions under small models).

## File structure

```
lib/index.js        node half: atomic count mirror + volatile Config + settings page policy
lib/client.js       browser half: staged count + Save/error states, mounted on plugins.item via configForms
cordis.patch.yml    installed into the web profile: the plugin row plus the declarative novel-solo preset row
cordis.yml          development overlay: card only, no preset rows
template/           the novel-solo preset (agent.cordis.yml + persona.md + preset.yml + vendored plugin), shipped with the package
scripts/sync-preset-patch.mjs  copies template/agent.cordis.yml into the patch's generated block; `--check` verifies it and rejects a persona that references an unregistered `{{variable}}`
package.json        dsh.bundle / dsh.client metadata so the plugin is recognizable by the plugin market/manifest
docs/host-adaptation.md  reusable host-upgrade guide and current verification baseline
tests/              plugin entry regressions and optional target-source Settings integration
```

`npm run check` syntax-checks both halves and the LLM hook, checks patch/template consistency, and rejects unregistered persona variables (the target host registers `provider` / `model`). Development checks:

```sh
npm ci --ignore-scripts --legacy-peer-deps
npm run check
npm test
npm run test:host -- <read-only-host-source-directory>
npm pack --dry-run
```

`test:host` uses the target checkout's installed tsx hook and source modules. It exercises Settings persistence, invalid writes, instance identity, restart and persona resolution without modifying host source. It is not a GUI or real-model smoke test. The other entry regressions use installed Cordis plus a client hooks fixture. Production peers are supplied by the host; `--legacy-peer-deps` keeps the development install from pulling a second host graph.

## Environment variables

| Variable | Purpose | Default |
|---|---|---|
| `DSH_HOME` | dsh home directory | `~/.dsh` |

## Historical model test

The original plugin was tested end-to-end with a local model in the following environment. These measurements were not repeated for the current host adaptation:

- **Runtime**: llama.cpp (`llama-b10615-bin-win-cuda-13.3-x64`)
- **Model**: `Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-IQ4_XS.gguf`
- **Context**: `ctx=65536`, `reasoning on`
- **Hardware**: laptop RTX 4060 8GB + 32GB RAM + AMD 7840H CPU
- **Measured on a ~10k-char novel**: 22 token/s, 98% cache hit; 78.8k input / 36.9k output / 2.3M cache; 22 turns / 63 steps, 1h03m42s total

**Key server flags (llama-server)**:

```sh
llama-server.exe -m <model.gguf> --no-mmproj --load-mode none --n-cpu-moe 30 -c 65536 -ngl 999 -t 12 -b 1024 -ub 512 -ctk q8_0 -ctv q8_0 -fa on --fit off --no-warmup --poll 0 --temp 0.85 --top-k 20 --top-p 0.95 --min-p 0.05 --repeat-penalty 1.35 --presence-penalty 0.2 --frequency-penalty 0.2 --dry-multiplier 0.8 --dry-base 1.75 --jinja --reasoning on --reasoning-effort medium --reasoning-budget 2048 --reasoning-format deepseek --reasoning-preserve --cont-batching -np 1 --alias "qwen3.6-novel-nsfw-reason" --port 8090 --host 127.0.0.1 --ui --keep -1 --cache-ram 4096 --ctx-checkpoints 64
```

## References

This plugin's design is inspired by [sailoumili/novel-writer](https://github.com/sailoumili/novel-writer).

## License

Released under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).

The grant is the ordinary MIT one — use, copy, modify, merge, publish, distribute, sublicense and sell — with a single carve-out: no rights of any kind are granted to Anthropic, PBC, its affiliates, or the models, crawlers and automated systems they operate (including Claude and Claude Code), including crawling, training, fine-tuning, evaluation, distillation and synthetic-data generation. Every other party keeps the full MIT permissions under the same notice requirement and the same warranty disclaimer.
