# dsh-session-archive

[English](README.md) · [版本发布](https://github.com/ailawu0409/dsh-session-archive/releases) · [反馈问题](https://github.com/ailawu0409/dsh-session-archive/issues)

[![CI](https://github.com/ailawu0409/dsh-session-archive/actions/workflows/ci.yml/badge.svg)](https://github.com/ailawu0409/dsh-session-archive/actions/workflows/ci.yml) [![许可证：MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

一个社区维护的 DeepSeek Harness 插件，在设置中提供 **归档管理** 页面，支持手动与自动归档、恢复、搜索、项目分组以及带保护的永久删除。

> **非官方插件：** 本项目并非由 DeepSeek 发布或背书。DeepSeek Harness 的扩展接口可能随版本变化。

> **警告：** 永久删除会移除会话日志数据，插件无法撤销此操作。删除重要会话前请先备份。

## 功能

- 在 **设置 → 归档管理** 中打开插件页面，并在 **已归档的会话** 与 **未归档的会话** 之间切换。
- 归档或恢复单个会话、整个项目分组，或当前视图中的全部可归档会话。
- 按保留时长自动归档不活跃会话，或选择**从不**保持自动归档关闭。自动归档**默认关闭**，且只执行归档，不会删除会话数据。
- 自动扫描会跳过运行中、使用中、置顶、空白、子代理或其他有父会话、需要迁移及已归档的会话；仅处于关闭状态的持久化会话仍是正常候选。
- 支持按会话标题、id 或项目名称搜索，按项目筛选，按更新时间或创建时间排序，并折叠或展开项目分组。
- 通过确认对话框永久删除会话，移除前会校验会话 id 与会话日志。
- 在 DSH Profile 中保存设置和删除审计记录。插件不包含遥测，也不会发起网络请求。

## 环境要求

- DeepSeek Harness 桌面版 0.3.0-rc.3，支持 Profile 插件与设置扩展接口（已对照 0.3.0-rc.3 核对）。本插件使用的契约与 0.3.0-rc.2 相同；声明的 `engines.dsh` 范围本来已包含 rc.3，同时保留 0.2.2-rc.1、后续 0.2.2 版本以及整个 0.3.0 线。0.2.2 及以上版本会在设置导航中显示插件自己的图标；更早的版本保留默认图标且不会报错。
- 本地开发和测试需要 Node.js 22 或更高版本。CI 在 Node.js 22、24 和 26 上运行，项目没有第三方运行时依赖。DeepSeek Harness 0.3.0-rc.3 本身要求 Node.js `^24.22.3 || >=26.13.1`。
- 设置界面提供中英文文案；其他界面语言对本插件回退到英文。
- 只安装一份插件。旧开发版的包名为 `@local/session-archive`，安装前请先移除。

## 安装

先打开一次 DeepSeek Harness 桌面版，让其 `desktop` Profile 完成初始化，然后完全退出应用，再执行任何 `dsh plugin --profile desktop ...` 命令。该命令会管理 Profile，不能在应用仍使用 Profile 时运行。

```sh
dsh plugin --profile desktop add github:ailawu0409/dsh-session-archive
```

重启 DeepSeek Harness，然后打开 **设置 → 归档管理**。如果你使用 `desktop` 以外的 Profile，请将命令中的 `desktop` 统一替换为对应名称。如需安装指定版本，可使用对应标签，例如：

```sh
dsh plugin --profile desktop add github:ailawu0409/dsh-session-archive#v0.2.3
```

### 升级

先备份重要会话，完全退出 DeepSeek Harness，再次执行安装命令以获取目标版本，然后重启应用。升级前请查看[发布说明](https://github.com/ailawu0409/dsh-session-archive/releases)。如果仍安装着名为 `@local/session-archive` 的旧开发版，请先移除：

```sh
dsh plugin --profile desktop remove @local/session-archive
dsh plugin --profile desktop add github:ailawu0409/dsh-session-archive
```

不要让新旧包同时运行。升级不会主动清空已有的插件状态。

### 卸载

先关闭自动归档，完全退出 DeepSeek Harness，再移除插件并重启：

```sh
dsh plugin --profile desktop remove dsh-session-archive
```

卸载插件不会发起永久删除。设置和审计文件可能仍保留在 Profile 中；手动删除前请先备份。

## 使用

### 自动归档

自动归档**默认关闭**。设置中的自动归档选项提供**从不**、3、7、14 和 30 天，并会保留已存储的自定义值。选择**从不**会关闭自动归档；选择某个天数会按该保留时长启用。

插件只在 DeepSeek Harness 运行期间扫描。启用自动归档后（或启动时已启用），首次扫描约在一分钟内执行，之后默认每 60 分钟扫描一次。每次扫描最多归档 50 个会话。

会话必须具有安全的 id，且最后更新时间早于保留截止时间，才会成为候选。运行中、使用中、置顶、空白、子代理或其他有父会话、需要迁移及已归档的会话会被排除；仅处于关闭状态（未在应用中打开）的持久化会话仍是正常候选。扫描只归档会话，不会删除会话日志。扫描间隔属于高级设置，未在界面中开放；参见[高级设置](#高级设置)。

### 浏览、归档与恢复

通过 **会话范围** 选择器在 **已归档的会话** 与 **未归档的会话** 之间切换。已归档视图展示当前已归档的会话；未归档视图展示未归档的普通会话，排除子代理会话，以及除当前主会话以外的空白会话。搜索采用大小写不敏感的字面包含匹配，匹配会话标题、id 和项目名称；可以按项目筛选、按更新时间或创建时间排序，并展开或折叠项目分组。未关联项目的分组排在最后。

| 操作入口 | 已归档的会话 | 未归档的会话 |
| --- | --- | --- |
| 单个会话 | **取消归档** 和 **删除** | **归档**（运行中的会话不可用）和 **删除** |
| 项目分组菜单 | **全部取消归档** 和 **全部删除** | **全部归档**（跳过运行中的会话）和 **全部删除** |
| 页面按钮 | **全部删除** | **全部归档** |

页面级 **全部删除** 和 **全部归档** 作用于整个视图，而不只是当前搜索或项目筛选匹配的行。分组菜单只作用于该分组当前可见的行。置顶和使用中的会话不能删除；页面级 **全部删除** 只作用于视图中可删除的行，并排除被阻止的行。归档会跳过运行中的会话，并在结果摘要中说明。界面没有页面级的全部取消归档操作；全部取消归档位于每个项目分组的菜单中。

两个视图中的 **删除** 都是永久删除。如果只想让会话回到普通侧边栏，请使用 **取消归档**。

### 永久删除

永久删除可以从任一视图中的行级或分组级 **删除** 操作开始，也可以从 **已归档的会话** 视图的页面级 **全部删除** 按钮开始。执行前需要确认，**这里没有回收站或撤销功能。请提前导出或备份以后仍需要的内容。**

在移除任何内容之前，插件会校验会话 id 是否为安全的目录名、会话是否正在运行或已置顶，以及（存在日志目录时）是否只有一个目录匹配该 id、其日志头是否记录同一个会话。随后移除日志目录、清除归档标记，并从所属项目中解绑该会话。没有日志目录的会话仍会被清理并记为“已不存在”；日志已移除但清除归档标记或解绑项目失败时，会报告部分失败并写入审计日志。

删除成功后，会话会立即从两个列表中消失，关闭并重新打开设置后也不会重新出现。被拒绝的会话仍留在列表中，并显示原因（置顶、使用中、日志无法读取、身份不一致等）。删除会话会移除其会话日志目录，但不会删除会话工作目录中的文件。

### 高级设置

设置界面只开放自动归档选项（**从不**或保留时长）。选择**从不**会保存 `autoArchiveEnabled: false` 并保留上次的保留时长；选择某个时长会保存 `autoArchiveEnabled: true` 和该 `retentionDays`。修改其他持久化设置时，请完全退出 DeepSeek Harness，编辑 `<profile>/plugin-state/session-archive.json`，然后重新启动应用。插件在启动时读取该文件；应用运行期间所做的修改可能在设置保存时被覆盖。

| 字段 | 默认值 | 可用值 |
| --- | --- | --- |
| `autoArchiveEnabled` | `false` | 布尔值。 |
| `retentionDays` | `30` | 1–3650 天的整数。 |
| `scanIntervalMinutes` | `60` | 1–1440 分钟的整数。小于 5 的值按 5 分钟调度。 |
| `sessionLogRoot` | `null` | 指向现有 JSONL 会话日志根目录的路径字符串，或 `null`（使用 DSH 配置的位置和默认位置）。仅用于永久删除时定位日志。 |

文件中的 JSON 损坏时会回退到默认值，单个无效字段在加载时会被忽略。

### 故障排查

- **设置中没有“归档管理”：** 确认插件已安装并在当前 Profile 中启用，运行中的 DeepSeek Harness 版本在包的 `engines.dsh` 范围内（0.2.2-rc.1 及以上），然后移除旧的 `@local/session-archive` 构建并重启 DeepSeek Harness。专用导航图标从 DeepSeek Harness 0.2.2 开始提供；更早的版本使用默认图标。
- **页面提示“归档管理不可用”：** 插件未能连接到后台服务。刷新页面或重启 DeepSeek Harness，并确认 DeepSeek Harness 版本和 Profile 插件受支持。
- **自动归档没有运行：** 默认值为**从不**；应用必须正在运行；会话必须早于保留时长，且不能处于运行中、使用中、置顶、空白、有父会话、需要迁移或已归档状态。关闭的持久化会话是正常候选，每次扫描最多处理 50 个会话。
- **某个会话无法删除：** 置顶和使用中的会话会被拒绝。找不到日志根目录、多个日志目录匹配，或日志头属于其他会话时也会拒绝。只有确认 DSH JSONL 根目录正确时才设置 `sessionLogRoot`，并查看 `plugin-state/session-archive-audit.log` 中记录的结果。
- **删除后侧边栏中仍显示会话：** 关闭并重新打开设置，或刷新会话列表。如果仍然存在，请重启 DeepSeek Harness 并检查审计日志。

## 本地数据与隐私

插件不包含遥测、分析或网络请求。设置和删除审计记录保存在当前 DSH Profile 中：

- `plugin-state/session-archive.json`：持久化设置，包括自动归档选项（`autoArchiveEnabled` 与 `retentionDays`）、扫描间隔和可选的会话日志根目录覆盖。首次保存设置时创建该文件。
- `plugin-state/session-archive-audit.log`：每次删除结果写入一行 JSON；约 1 MiB 时轮转，并保留一个旧版本 `.1`。

每个 DSH Profile 都有自己的 `plugin-state` 目录。执行删除时，插件会检查可选的 `sessionLogRoot` 设置、DSH 的 JSONL 会话日志配置，以及默认位置（`$DSH_HOME/sessions`，否则为 `~/.dsh/sessions`），并且只搜索实际存在的目录。除非明确执行永久删除，会话日志仍保留在 DSH 的会话存储中。审计记录可能包含会话 ID 和本地日志路径，附到公开 Issue 前请先检查并脱敏。

## 开发与测试

需要 Node.js 22 或更高版本。项目没有第三方运行时依赖，运行测试前不需要安装依赖。

```sh
npm run check
npm test
npm pack --dry-run
```

开发时可用 `npm run test:host` 或 `npm run test:client` 进行局部测试；Host 测试使用临时 Profile、合成会话和模拟服务，Client 测试通过模拟浏览器模块加载器加载 `client.js`。不要对真实 DSH Profile 执行破坏性测试。

贡献、安全和版本信息请参见 [CONTRIBUTING.md](CONTRIBUTING.md)、[SECURITY.md](SECURITY.md) 和 [CHANGELOG.md](CHANGELOG.md)。编码代理请先阅读 [AGENTS.md](AGENTS.md)。

## 许可证

基于 [MIT 许可证](LICENSE)发布。
