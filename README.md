<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/opl-relay-logo-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/opl-relay-logo.png" />
    <img src="assets/branding/opl-relay-logo.png" alt="OPL Relay logo" width="132" />
  </picture>
</p>

<p align="center"><strong>English</strong> | <a href="./README.zh-CN.md">中文</a></p>

> [!IMPORTANT]
> **Archived (2026-12-03)**: `opl-relay` is archived and no longer actively maintained. Mail workflows, IMAP/Gmail operations, and Codex MCP mail integration have transitioned exclusively to **MailX** (`mailx-mcp`).

<h1 align="center">OPL Relay</h1>

<p align="center"><strong>A private, evidence-backed communication layer for Codex and One Person Lab</strong></p>
<p align="center">Mail evidence · Relationship context · Approved memory · Shared mail workbench</p>

OPL Relay is a standalone, evidence-backed mail-management layer for OpenClaw,
Codex, and OPL: continuous review, correspondence follow-up, and verified
operations. Mature mail tools perform supported retrieval and writes while Relay
preserves account, evidence, approval, and work-record boundaries without
turning a source checkout or plugin cache into personal storage. Every send
requires separate, fingerprint-bound approval.

Relay collaborates with OPL Persona through explicit, reviewed handoffs, uses the
Framework knowledge CLI for shared personal knowledge, and exposes one public
product, Package, Plugin, Skill, and CLI identity: `opl-relay`.

## What You Can Ask It To Do

- "Review the last three days of mail and tell me what needs a decision."
- "Find my previous exchanges with this person and draft a reply in the same relationship context."
- "Create the reply in Apple Mail. Let me review it there, and do not send it."
- "Show the evidence behind this relationship memory before I approve it."
- "Use the approved Persona proposal to create a mail draft, without sending."

## Core Capabilities

**Shared mail workbench**

Read mail, prepare Reply All with original recipients and quoted context, edit
prose, manage attachments, and review the full message in one view. Supporting
hosts render the bundled standard MCP App; ordinary MCP clients receive a
browser link to the same page. Local edits stay in your Profile until saved to
server Drafts; sending requires a separate confirmation against the verified
draft.

```bash
OPL_PROFILE_WORKSPACE=/path/to/profile opl-relay --json workbench open
```

`--account`, `--storage-ref`, `--draft-id`, and `--request-id` focus a specific
item (requires Python 3.11+ and Node.js 20+). OPL App exposes the same
workbench from Inbox and Drafts; generic MCP, Codex, and native DSH adapters
share the installed engine—see [host installation](docs/distribution.md#host-installation-adapters).
Framework and local consumers can also read Relay's synchronized cache via
`opl-relay --json connect`; see the [Connect Provider contract](docs/connect-provider.md).

**Evidence-first mail**

Relay syncs configured IMAP folders and Microsoft Graph mailboxes into a private
local SQLite store and addresses messages via stable `email-store://` references
so every draft traces back to raw evidence. Daily sync targets active mail,
while server search caches only requested historical matches; see
[backend setup](docs/local-profile.md#mature-mail-backend) and
[Microsoft account setup](docs/local-profile.md#hotmail-and-outlookcom).

**Approved relationship memory & read-only knowledge**

Relay tracks evidence-backed memory candidates and review history; approved
records enter drafting context only while their claims remain valid, and
promoted knowledge links to canonical IDs maintained by Persona and Framework.
Relay reads accepted knowledge through Framework's shared registry and discovers
unreviewed candidates with `sources discover`, leaving editable Markdown bodies
in your vault, Profile, or project directory—see
[knowledge sources](docs/local-profile.md#obsidian-and-markdown-sources) and
[currentness boundaries](docs/architecture.md#knowledge-and-memory-currentness).

**Review-gated drafting & Persona handoff**

Server Drafts are the default review route across desktop, phone, and Weixin,
with `opl-relay` also supporting Apple Mail review and approved Persona
`mail.draft_context` handoffs. Relay derives Reply All routes from raw evidence,
binds send approval to the current draft fingerprint, and never lets a Persona
approval authorize sending. See the
[Workflow & Drafting Guide](docs/workflows.md) for daily CLI commands, sync
budgets, controlled `mailbox move`, and Apple Mail safety rules.

## Quick Start & Installation

Install the published Package through OPL App Software Center or Framework CLI:

```bash
opl pack install ghcr.io/gaofeng21cn/one-person-lab-packages/opl-relay:latest-stable --json
opl pack inspect opl-relay --json
```

Start a new host session after installation so the host loads the updated
carrier snapshot. For OpenClaw, point its local skill at the installed
`opl-relay` binary and selected Profile Workspace—see the
[OpenClaw mail adapter](openclaw/SKILL.md).

Initialize a Profile and connect your first IMAP account (macOS, configured
[Himalaya 2.2.x backend](docs/local-profile.md#mature-mail-backend); passwords
are stored in macOS Keychain via interactive prompt, never in files or Git):

```bash
export OPL_PROFILE_WORKSPACE="$HOME/OPL/profiles/my-profile"
opl-relay --json setup init
opl-relay --json account add --id work --email you@example.com --host imap.example.com
opl-relay --json credential set --account work
opl-relay --json account check --account work --connect
```

Once connected, run `opl-relay --json sync --account work --mode incremental`,
`review prepare`, `search`, or `draft server-reply-all` following the
[Workflow & Drafting Guide](docs/workflows.md).

## How The Pieces Fit

| Surface | What it contains | Who manages it |
| --- | --- | --- |
| Git repository | Source code, tests, Skills, and Package descriptor | Git / maintainers |
| Codex Plugin snapshot | Installed communication instructions and carrier metadata | Codex |
| Relay engine | `opl-relay` CLI and local mail implementation | Embedded in native carrier; Relay keeps mail semantics |
| Profile Workspace | Mail databases, account refs, memory evidence, and Persona state | The user |
| Registered knowledge sources | One editable body per item in a vault, Profile, or project | User owns content; Framework owns grants and revisions |

`OPL_PROFILE_WORKSPACE` is the only runtime root (`<profile>/data/relay` is
preserved across updates and reinstalls):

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

## Safety Boundary

- User mail, account configs, SQLite files, raw EML, sync cursors, private
  policies, Obsidian paths, and credentials never belong in Git or a Plugin cache.
- Relay is read-first. Controlled exact-reference moves to an existing Archive,
  Trash, or Bill folder require explicit `--apply` and live verification;
  permanent delete and mark remain unavailable.
- A Persona proposal approval never authorizes mail sending.
- Draft review and fingerprint-bound send approval remain separate.

<details>
<summary>Distribution Status &amp; Local Development</summary>

Relay declares an `opl.package.v2` Capability Package (`opl-package.json`) whose
contracted channel is
`ghcr.io/gaofeng21cn/one-person-lab-packages/opl-relay:latest-stable`. Package
publication is read from the immutable GHCR digest, while installed state is
read from the configured native carrier; GitHub Releases are not used for Relay
distribution. See [Distribution](docs/distribution.md).

For local source development and verification (override link, CLI install, tests,
and MCP workbench build):

```bash
opl pack link . --json   # temporary local override; do not use for end-user install
make install-local       # optional local CLI shim from source checkout
python3 -m pip install -e . pytest
make test
make validate-package
cd workbench && npm ci && npm run build && npm test
```

CI validates Python tests, reproducible `workbench-dist/` builds, MCP/HTTP and
DSH contracts, and `opl.package.v2` structure.

</details>

## Documentation

- [Documentation index](docs/README.md)
- [Workflow & Drafting Guide](docs/workflows.md)
- [Distribution and update model](docs/distribution.md)
- [Architecture and workspace invariants](docs/architecture.md)
- [Profile Workspace](docs/local-profile.md)
- [Relay, Persona, and OPL App](docs/product-architecture.md)
- [Connect Provider contract](docs/connect-provider.md)

## License

[Apache License 2.0](LICENSE)
