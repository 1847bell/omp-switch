# OMP Switch 与 OMP 配置文件之间的约定

这份文档写清楚 OMP Switch 读写 Oh My Pi（OMP）配置时遵守的规则：碰哪些文件、改哪些字段、不碰什么。当前同步基线为 OMP v19.3.0（commit `828ffec`）。固定源码哈希见 [omp-schema-baseline.json](../scripts/omp-schema-baseline.json)，schema watch 对后续字段漂移只发出人工审查信号。

## 1. 基本原则

OMP Switch 编辑的是用户自己的文件，不是它自己的。所以：

- 目标文件是当前 Profile 的 `models.yml`、`config.yml` 和主 `mcp.json`，路径会跟随 `PI_CONFIG_DIR`、`OMP_PROFILE`、`PI_PROFILE`、`PI_CODING_AGENT_DIR`。
- 只对 YAML 的相关节点做局部修改，注释和不认识的字段原样保留。写入前会展示逐行 diff。
- 写入前核对文件哈希，写入前留快照。发现文件被外部改动，就拒绝写入，请你重新载入。
- OMP 16–19 支持写入。未验证的大版本以只读模式打开。

## 2. 各个文件和字段怎么处理

| 位置 | OMP Switch 的做法 |
| --- | --- |
| `models.yml` 的 `providers` | 可编辑：供应商、模型列表、接口类型、上下文参数、`thinkingLevelMap`。不认识的字段保留。 |
| `config.yml` 的 `modelRoles` | 可编辑：内置角色（`default`、`smol`、`slow`、`vision`、`plan`、`commit`、`tiny`、`task`、`advisor`、`judge`）和自定义角色指向哪个模型，支持 `:level` 思考后缀。 |
| `config.yml` 的 `retry.fallbackChains` | 可编辑：按角色或 `provider/model` 设置备选链。`retry` 中的 usage-aware 字段会校验并原样保留，但当前不提供 UI 编辑。 |
| `config.yml` 的思考、压缩等设置 | 部分可编辑，在界面的设置抽屉里。 |
| `config.yml` 的 `compaction.modelThresholds` / `modelThresholdsEnabled` | 支持类型与校验。模型级阈值按精确 provider/model 或 `*` 结尾前缀匹配，支持正整数 token 数、(0, 100] 百分比，OMP 19 还支持 `f90000` 这样的固定 token 阈值。界面保留这些值。 |
| `config.yml` 的 `retry.waitForUsageReset` / `usageAwareFallback` / `usageReservePct` / `usageReservePolicy` | 支持类型与校验；配置可保留，当前 UI 只编辑 fallback chains。usage-aware fallback 是 OMP 自己的账号/配额路由，不表示 OMP Switch 管理 OAuth token。 |
| `config.yml` 的 `gc.stale`、`tools.artifactMaxBytes` | 会校验取值，但界面里还不能编辑；已有的值会原样保留。 |
| Profile 的主 `mcp.json` | 按 `mcpServers` 条目新增、编辑、重命名和删除；Key 与 Object 分开输入。校验、diff 确认、哈希保护和写前快照；仅局部替换目标条目，保留其他条目、根字段和未知字段。不迁移 `.mcp.json`，不修改项目或其他工具的配置。 |
| `agent.db`、OAuth 凭据 | 不读、不写、不改。 |
| API key | 不进入 `models.yml`。配置里只写一条取回 key 的命令。 |
| MCP 的 `env` / `headers` / `auth` / `oauth` | 作为原始配置保留，可能含有敏感值；不解析引用、不执行命令、不连接服务、不读取 `agent.db`。建议使用环境变量或命令引用而非明文密钥。 |

MCP 文件格式与 Profile 路径已对照 [OMP v18.8.7 MCP 文档](https://github.com/can1357/oh-my-pi/blob/v18.8.7/docs/mcp-config.md) 核实。默认目标为 `~/.omp/agent/mcp.json`，命名 Profile 为 `~/.omp/profiles/<name>/agent/mcp.json`。MCP 快照保存在应用数据目录的 `mcp-snapshots/mcp/<profile>/`，每个 Profile 最多保留 30 份；目前不接入 models/config 的快照恢复界面。

## 3. 预设和模型发现

- **覆盖内置供应商**：如果 `models.yml` 里写了 `openai`、`anthropic`、`deepseek` 这类内置供应商的名字，OMP Switch 把它当成你的显式覆盖，允许你改 `baseUrl`、请求头和模型列表。
- **预设带什么**：除了 `baseUrl` 和 `api`，部分预设模型还带 `contextWindow`、`maxTokens`、`reasoning` 和 `thinkingLevelMap`。这些数据参考了 CC Switch 的预设整理，可能落后于供应商的实际变化，写入前请看一眼 diff。
- **模型发现**：支持 `openai-models-list`、`ollama`、`lm-studio`、`llama.cpp`、`litellm`、`proxy`，以及 OMP 18.4 新增的 `apple-foundation-models`。`openai-models-list` 可以设 `injectV1: false`，避免多拼一个 `/v1`。
- **OMP v18.4–v18.8 字段**：`openrouter-decisions`、`typesafe` 接口、`apple-foundation-models` discovery、模型 `maxContextWindow` / `supportsTools` / `promptCache` 等已建模。v18.8 新增的 compaction thresholds 与 usage-aware retry 目前有类型/校验，但未全部暴露在 UI。
- **OMP 与 CC Switch 同步边界**：预设参考 CC Switch 后由 OMP schema 校验；CC Switch 的多 CLI 配置改写、云同步和 OAuth 账号轮换不复制到本项目。

## 4. 凭据和信任边界

- **Windows**：key 用 Electron `safeStorage` 加密（绑定当前用户的 DPAPI），OMP 通过一个独立的 C# 程序取回。
- **Linux**：每个 key 是系统 libsecret 钥匙串里的一个条目，OMP 通过 `secret-tool` 取回。没有 Secret Service 时退回 age 加密文件，这是降级，不如钥匙串，见 [security.md](security.md)。
- **不联网回传**：模型调用记录、快照、诊断日志和配置都留在本机，OMP Switch 不会把它们上传到任何地方。
- **项目里的 `.omp/`**：只当作只读的参考。
- **外部改动**：别的编辑器改了文件，OMP Switch 会弹出冲突提示，让你重新载入，不会合并也不会覆盖。
