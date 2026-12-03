<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/opl-relay-logo-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/opl-relay-logo.png" />
    <img src="assets/branding/opl-relay-logo.png" alt="OPL Relay logo" width="132" />
  </picture>
</p>

<p align="center"><a href="./README.md">English</a> | <strong>中文</strong></p>

> [!IMPORTANT]
> **已归档（2026-12-03）**：`opl-relay` 已归档停用，不再继续维护。邮件工作台、服务器归档与 Codex MCP 邮件协同已全面切换至 **MailX**（`mailx-mcp`）。

<h1 align="center">OPL Relay</h1>

<p align="center"><strong>面向 Codex 和 One Person Lab 的私有通信层，以原始证据支撑每一次判断和起草</strong></p>
<p align="center">邮件证据 · 往来上下文 · 审核后记忆 · 共享邮件工作台</p>

OPL Relay 是数字分身可独立安装的共享邮件管理层，让 OpenClaw、Codex 与 OPL
接续同一份审阅进度、往来跟进与执行记录。成熟邮件工具承担支持的检索与写入，
Relay 严格隔离源码目录、插件缓存与个人数据，并以邮件原文为依据；任何发送都
需要基于当前草稿指纹的单独批准。

OPL Relay 通过明确的审核交接与 OPL Persona 协作，通过 Framework 知识 CLI 读取
个人共享知识；产品、Package、插件、Skill 与命令行统一使用 `opl-relay` 身份。

## 可以怎样使用

- “检查最近三天的邮件，告诉我哪些事情需要决定。”
- “找出我和这位专家过去的往来，结合双方关系起草一封回复。”
- “把回复建立成 Apple Mail 草稿，我在那里审核，先不要发送。”
- “先把这条关系记忆的原始依据给我看，确认后再纳入长期上下文。”
- “把 Persona 已批准的邮件提案交给 Relay 起草，但不要直接发送。”

## 核心能力

**共享邮件工作台**

在同一界面中阅读邮件、回复所有人、编辑正文、管理附件并核对完整邮件。支持标准
MCP App 的宿主可直接内嵌工作台，普通 MCP 宿主则获得同页浏览器链接；本地编辑
保存在私有 Profile，点击保存后才写入服务器草稿，发送仍需单独确认。

```bash
OPL_PROFILE_WORKSPACE=/path/to/profile opl-relay --json workbench open
```

可通过 `--account`、`--storage-ref`、`--draft-id` 与 `--request-id` 精确定位
（需要 Python 3.11+ 与 Node.js 20+）。OPL App 收件箱与草稿页同样提供该入口，
通用 MCP、Codex 与原生 DSH 接入见[安装适配](docs/distribution.md#host-installation-adapters)；
Framework 与本地应用可通过 `opl-relay --json connect` 共用缓存读取，详见
[Connect Provider 合同](docs/connect-provider.md)。

**以邮件原文为证据**

Relay 将已配置的 IMAP 文件夹与 Microsoft Graph 邮箱同步到本机 SQLite，并以稳定的
`email-store://` 引用追踪草稿依据。日常同步默认只覆盖活跃邮件，查询历史往来时
仅缓存命中原文；配置见[成熟邮件后端配置](docs/local-profile.md#mature-mail-backend)
与[微软邮箱配置](docs/local-profile.md#hotmail-and-outlookcom)。

**经审核的关系记忆与只读个人知识**

Relay 记录带原文证据的记忆候选与审核历史，仅将来源仍有效的获批记忆纳入当前
起草上下文，并通过统一知识 ID 由 Persona 与 Framework 完成长期晋升。Relay 通过
Framework 来源登记读取已接受知识，用 `sources discover` 发现待审候选，正文保留在
原有 Obsidian、Profile 或项目目录中；详见[个人知识来源](docs/local-profile.md#obsidian-and-markdown-sources)
与[时效边界](docs/architecture.md#knowledge-and-memory-currentness)。

**受审核门控的起草与 Persona 交接**

默认使用服务器 Drafts 支持桌面、手机与微信审核，同时支持 Apple Mail 桌面审核与
Persona 已批准的 `mail.draft_context` 交接。Relay 从原始邮件推导 Reply All 路由，
并将发送批准绑定到当前草稿指纹，Persona 提案批准绝不等于发送授权。完整命令行流程、
同步预算、受控移动及 Apple Mail 规范见[工作流与草稿规范](docs/workflows.md)。

## 快速开始与安装

日常用户推荐通过 OPL App 软件中心或 Framework CLI 从官方渠道安装：

```bash
opl pack install ghcr.io/gaofeng21cn/one-person-lab-packages/opl-relay:latest-stable --json
opl pack inspect opl-relay --json
```

安装后请新建宿主会话以加载最新载体快照。在 OpenClaw 中配置本机 Skill 指向已安装的
`opl-relay` 可执行文件与当前 Profile Workspace 即可，参见
[OpenClaw 邮件接入说明](openclaw/SKILL.md)。

首次接入 IMAP 邮箱（macOS + 已配置的[Himalaya 2.2.x 后端](docs/local-profile.md#mature-mail-backend)；
密码经独立提示写入 macOS 钥匙串，不进入配置、对话或 Git）：

```bash
export OPL_PROFILE_WORKSPACE="$HOME/OPL/profiles/my-profile"
opl-relay --json setup init
opl-relay --json account add --id work --email you@example.com --host imap.example.com
opl-relay --json credential set --account work
opl-relay --json account check --account work --connect
```

连通后即可按[工作流与草稿规范](docs/workflows.md)执行 `sync`、`review prepare`、
`search` 与 `draft server-reply-all`。

## 各层的分工

| 层次 | 保存什么 | 由谁管理 |
| --- | --- | --- |
| Git 仓库 | 源码、测试、Skill 与 Package 描述 | Git 与维护者 |
| Codex 插件快照 | 已安装的通信工作流与载体元数据 | Codex |
| Relay 引擎 | `opl-relay` 命令行工具与本机邮件实现 | 随原生 carrier 提供；Relay 持有邮件语义 |
| 数字分身工作空间 | 邮件数据库、账号引用、记忆证据与 Persona 状态 | 用户 |
| 已登记知识来源 | 位于资料库、Profile 或项目中的唯一可编辑正文 | 用户维护内容；Framework 管理授权与版本 |

`OPL_PROFILE_WORKSPACE` 是唯一的运行时根目录（重装或升级不会改动 `<profile>/data/relay`）：

```text
~/OPL/profiles/<profile>/
  profile/
  policies/
  context/
  templates/
  exports/
  data/
    relay/
    persona/
```

## 安全边界

- 用户邮件、账号配置、SQLite、原始 EML、同步游标、私人规则、Obsidian 路径和凭据
  都不能进入 Git 或插件缓存。
- Relay 默认只读；只有显式 `--apply` 且经实时核验后，才可按精确引用将邮件移动到已存在的
  Archive、Trash 或 Bill。永久删除和标记邮件仍不开放。
- Persona 的提案批准不等于授权发送邮件。
- 草稿审核和基于当前内容指纹的发送批准始终分开。

<details>
<summary>分发通道状态与本地开发</summary>

Relay 通过根目录 `opl-package.json` 声明 `opl.package.v2` 能力包，稳定通道为
`ghcr.io/gaofeng21cn/one-person-lab-packages/opl-relay:latest-stable`。发布状态以
公开不可变 GHCR digest 为准，本地安装状态以原生 carrier 回读为准，不使用 GitHub
Release 分发。完整模型见[分发与更新](docs/distribution.md)。

本地源码联调、CLI 安装与构建验证（仅限开发覆盖，不用于终端用户安装）：

```bash
opl pack link . --json   # 临时注册本地开发覆盖
make install-local       # 可选：安装本地源码 CLI 入口
python3 -m pip install -e . pytest
make test
make validate-package
cd workbench && npm ci && npm run build && npm test
```

GitHub CI 会校验源码测试、可复现的 `workbench-dist/` 构建、MCP/HTTP 与 DSH 合同，
以及 `opl.package.v2` 包结构。

</details>

## 文档

- [文档导览](docs/README.md)
- [工作流与草稿规范](docs/workflows.md)
- [分发与更新](docs/distribution.md)
- [整体架构与工作区不变量](docs/architecture.md)
- [数字分身工作空间](docs/local-profile.md)
- [Relay、Persona 与 OPL App](docs/product-architecture.md)
- [Connect Provider 合同](docs/connect-provider.md)

## 许可证

[Apache License 2.0](LICENSE)
