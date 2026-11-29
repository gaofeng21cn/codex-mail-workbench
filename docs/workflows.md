# OPL Relay Workflows & Drafting Guide

Owner: `opl-relay`
Purpose: `operational_workflows_and_drafting_runbook`
State: `active_current`
Machine boundary: Operational CLI workflows and drafting/diagnostics rules for `opl-relay`. Exact CLI schemas and execution results remain authoritative in `runtime/` and fresh `opl-relay --json` readback; internal storage invariants and protocol contracts live in [Architecture](architecture.md).

This guide holds the day-to-day CLI runbook for syncing mail, recording review progress, performing controlled mailbox moves, preparing Server Drafts, and operating Apple Mail safely.

## Sync, Search, & Context Retrieval

Routine mail inspection starts with account resolution, incremental sync, metadata or indexed search, exact-reference reads, and bounded context assembly:

```bash
opl-relay --json accounts
opl-relay --json sync --account work --mode incremental
opl-relay --json recent --account work --limit 20
opl-relay --json search "project or person" --account work
opl-relay --json read 'email-store://...'
opl-relay --json context build --person "Professor Example" --query "invitation"
```

### Sync budgets and query scopes

- **120-second IMAP budget:** Each sync run has a 120-second total IMAP budget by default. A partial run returns `timed_out` and `next_folders` so a later run can resume without losing progress; pass `--max-seconds` with a positive integer to allocate a larger batch budget deliberately.
- **Active vs. history scope:** Routine `recent` and `search` queries default to current Inbox and Sent mail (`active`). Add `--scope history` for a named historical correspondence search; Trash and Junk stay excluded.
- **Explicit folder selection:** Pass `--folder` to target a specific current folder by display name or slug.
- **Store upgrade backfill:** After upgrading an existing store, back it up and run `opl-relay --json index` once to populate the body index. Historical `email-store://` references remain readable after a message moves.

## Incremental Review & Snapshot Status

Use `review prepare` to synchronize active folders and retrieve the pending queue and open items in a single call, then record judgments and check remaining work:

```bash
opl-relay --json review prepare --account work
opl-relay --json review record --file reviews.json
opl-relay --json review status --account work
opl-relay --json status --account work
```

- `review record --file reviews.json` accepts a JSON array where each entry includes `storage_ref`, `action`, `status`, and `note` (plus optional `category` and `suggested_folder`).
- Review records live only in the private local store; they do not authorize sending or moving messages.
- `status --account work` reports timestamped IMAP snapshot counts (server vs. local) and any incomplete folders. See [Mail Membership, Search, And Review Progress](architecture.md#mail-membership-search-and-review-progress).

## Controlled Mailbox Movement

For an explicitly approved, reversible mailbox cleanup, always run the command without `--apply` first to perform a live preflight. Only exact current `email-store://` references may be moved to an existing Archive, Trash, Bill, or explicitly named folder (`--destination-folder`):

```bash
opl-relay --json mailbox move \
  --account work \
  --destination archive \
  --storage-ref 'email-store://...' \
  --apply
```

- **Live verification & receipts:** Relay re-fetches the source UID, verifies the source raw-message SHA-256 and `Message-ID`, verifies the target copy and source absence, and writes a local `mailbox-operation://` receipt.
- **Gmail archive:** Uses `UID MOVE` from Inbox to the advertised All Mail folder.
- **Unknown outcomes:** Unknown move results require a fresh readback (or `--reconcile` for Graph) before retrying—never retry blindly.
- **Strict boundaries:** Relay never creates folders, performs an unscoped `EXPUNGE`, permanently deletes mail, or marks messages.

## Server Drafts (Default Review & Send Route)

Server Drafts are the default review path for replies across desktop, phone, and Weixin requests.

### Prepare and inspect a reply

Prepare a Reply All draft from an exact source message:

```bash
opl-relay --json draft server-reply-all \
  --account work \
  --storage-ref 'email-store://...' \
  --request-id reply-unique-id \
  --body-file ./reply.txt \
  --signature-file ./signature.txt
```

1. Check the returned preview, then repeat the exact command with `--apply` to save only to server Drafts so the user can review and send in their mail client.
2. For new mail or a reply with explicitly chosen recipients, use `draft server-create` with `--to`, optional `--cc`, and `--subject`. Set the reply thread with `--in-reply-to` and optional `--references`, or pass `--thread-source` when the original message lives in the same account's Relay store. See [Server Drafts For Mobile Review](architecture.md#server-drafts-for-mobile-review).
3. After an interruption or uncertain save, inspect the existing request instead of minting a new ID:

```bash
opl-relay --json draft server-inspect --account work --request-id reply-unique-id
```

- **Preserved invariants:** Server drafts preserve Reply All recipients, thread headers, quoted history, and a single new signature in UTF-8 plain text/HTML.
- **No silent overwrites:** Relay never overwrites or edits existing drafts modified on a phone, and does not automatically reattach original files.

### Follow-up anchor resolution

For follow-up reminders, resolve the reply anchor once before drafting. `--latest-sent` selects a newer own Sent message only when actual thread identifiers match; subject equality alone is never sufficient:

```bash
opl-relay --json draft reply-context \
  --account work \
  --query 'Invitation to Deliver a Keynote Lecture' \
  --latest-sent \
  --sync
```

### Send approval, rewriting, and reconciliation

After the user approves the verified server draft, send it using the fingerprint returned by that readback:

```bash
opl-relay --json draft server-send \
  --account work \
  --request-id reply-unique-id \
  --approval 'sha256:...'
```

- **Delivery & readback:** For IMAP accounts, Relay submits the approved MIME once via configured Himalaya SMTP and verifies the same `Message-ID` and content in server Sent. Graph uses synchronized Apple Mail. Reconcile an unknown send result using `draft server-inspect` with the same request ID—never auto-retry sending.
- **Rewriting or polishing:** Prefer the Server Drafts route whenever a reply needs to be rewritten, polished, or regenerated. Reuse the same `request-id` for a revised preview; it does not depend on desktop rich-text selection, so partial replacement cannot leave duplicated paragraphs.
- **Leftover cleanup:** After the user sends a draft independently, run `opl-relay --json draft server-reconcile --account work` (preview first, then `--apply`) to remove Relay's own verified leftover draft. See [Server Drafts For Mobile Review](architecture.md#server-drafts-for-mobile-review).

## Apple Mail Draft Route & Desktop Diagnostics

Use the Apple Mail route when the user explicitly asks for Mail.app, when an existing draft has manual edits or attachments to preserve, or when the thread exists only in the desktop client.

### Create, inspect, and open

```bash
opl-relay --json draft create \
  --account work \
  --to 'Recipient <recipient@example.test>' \
  --subject 'Subject' \
  --body-file ./draft.txt

opl-relay --json draft inspect 'mail-draft://apple-mail/work/UUID'
opl-relay --json draft open 'mail-draft://apple-mail/work/UUID'
```

### Native Reply All rule

For an existing multi-recipient Apple Mail thread, **Reply All is the default**. Use Mail's native Reply All route instead of creating a new message or rebuilding recipients from a flattened summary:

```bash
opl-relay --json draft reply-all \
  --account work \
  --apple-mail-account 'Work' \
  --apple-mail-id 12345 \
  --mailbox-path 'INBOX/Conference' \
  --body-file ./reply.txt
```

- Pass the exact `account`, numeric message `id`, and `mailboxPath` returned by the Apple Mail local screen.
- Preserve the complete To/Cc route, quoted chain, and provider threading headers; do not remove existing participants unless the user explicitly requests a private reply or confidentiality clearly requires it.
- Relay rejects self-addresses, duplicates, Bcc, empty recipient sets, and ambiguous source tuples before registering the stable review draft. The saved draft is the review surface; provider-native Reply All is the routing authority.

### Rich-text editor safety & Computer Use rules

- **Default insertion point only:** For Codex-operated replies, use Computer Use to invoke Apple Mail's visible native Reply All and paste the reviewed response at Mail's default insertion point.
- **Never click near the signature boundary:** In Mail's rich-text editor, do not place the cursor by clicking near the first character of the signature or use coordinate-based insertion at the signature boundary; that can leave a stray character in the greeting, remove the first character of the signature, or introduce unwanted line breaks.
- **No partial rich-text selection rewrites:** Do not rely on rich-text selection to rewrite an existing draft—partial selection can leave duplicated or joined paragraphs. If the default insertion point is unavailable or wording needs to change, recreate the Reply All draft from the source message or switch to the Server Drafts route.
- **No substitute messages:** Relay handles source lookup and saved-draft readback; never substitute a same-subject outgoing message for native Reply All.

### Body inputs & post-save verification

- `--body-file` must contain **only** the new response, which is inserted above Apple Mail's configured signature. Do not duplicate the account signature or replace quoted content.
- After saving, reread the draft (`draft inspect`) and verify every item:
  1. Complete To/Cc route and subject.
  2. Intact first character of the greeting and expected paragraph breaks.
  3. Exactly one intact signature.
  4. `In-Reply-To` / `References` headers and at least one recognizable quoted-thread anchor.
  5. Any user-added attachments remain present and unchanged.
- If any item is missing, restart from the source message with native Reply All instead of repairing the thread from memory.

### Low-consequence testing & send gate

- **Controlled diagnostics only:** Run functional tests only on a dedicated low-consequence thread with controlled test recipients (test addresses or explicitly consenting people). Never use active editorial, conference, clinical, administrative, or collaboration threads as diagnostics.
- **Clean up after tests:** After each test, verify that Drafts, compose windows, and Sent contain no diagnostic artifact.
- **Separate fingerprint-bound send:** Sending is always a separate, explicit action (`draft send`). Inspect the current draft after review and use only the fingerprint returned by that readback. Any content change invalidates the earlier approval, and an unknown send result is never retried automatically.
