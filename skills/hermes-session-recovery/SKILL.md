---
name: hermes-session-recovery
description: Safely diagnose and recover stuck Hermes sessions, durable input admissions, gateway queues, and session-store cleanup.
version: 1.0.0
author: OpenClaw Roman AI Bot
platforms: [linux, macos]
metadata:
  hermes:
    tags: [hermes, sqlite, sessions, gateway, queue, admissions, recovery, operations]
    category: operations
---

# Hermes Session Recovery

## When to use

Use when a Hermes conversation stops accepting input, a gateway restart leaves a session blocked, queued prompts do not drain, an admission is reported as `unknown`, session history appears missing, or the owner requests session archival/deletion/cleanup.

This skill is for diagnosis and controlled recovery. It is not permission to modify a live database, restart production services, or delete conversation history.

## Safety rules

1. **Read before write.** Start with status, logs, session metadata, and admission state. Do not begin with cleanup.
2. **Never edit SQLite rows directly.** Do not issue `DELETE`, `UPDATE`, `REPLACE`, manual status transitions, or foreign-key workarounds against Hermes tables. The gateway owns the session ledger; writes are fenced by runtime epoch and transactional invariants.
3. **Never replay an uncertain turn blindly.** A lost turn may already have performed external side effects. Check those effects before asking the user to resend it.
4. **Never delete a session with live or unknown work.** Resolve the exact admission through the supported gateway control path first.
5. **No bulk deletion by default.** A broad count is not an approval. Require an explicit target set, dry-run output, a verified backup, and owner approval before permanent deletion.
6. **Do not restart the gateway from inside a gateway session.** Ask the owner to perform any restart from an independent shell and verify the process afterward.
7. **Protect private data.** Do not paste full transcripts, tokens, user IDs, or raw database dumps into public issues. Redact logs before sharing.

## Procedure

### 1. Establish the installed version and correct profile

Run read-only checks first:

```bash
hermes --version
hermes gateway status
hermes sessions stats
hermes sessions list --all
```

Confirm which profile owns the affected conversation. The database is under the resolved Hermes home as `state.db`; named profiles have separate homes. Respect `HERMES_HOME` and the selected `--profile`. Never assume the default `~/.hermes/state.db` is the active database.

If a command is missing, inspect `hermes <command> --help` and the installed source. Do not copy commands from current upstream docs into an older fork without checking them.

### 2. Classify the failure before changing state

Determine which layer is actually blocked:

| Layer | What it represents | First check |
|---|---|---|
| `sessions` | Session identity, source, title, timestamps, archive state | `hermes sessions list --all`, `stats` |
| `messages` | Durable conversation transcript | Count/read rows for the exact session |
| `gateway_routing` | Platform/chat route to a session ID | Verify route points to the intended session |
| `session_admissions` | Durable per-session FIFO: queued, started, unknown, terminal | Inspect exact admission IDs and statuses |
| `worker_executions` / `worker_receipts` | Managed child/cron/kanban work and its receipts | Check for running or unknown workers |
| `delivery_obligations` | Replies the gateway still owes to a platform | Check whether execution finished but delivery is pending |
| CLI/gateway prompt queue | User-visible queued prompts | `/queue list` in the owning session |

Do not conflate a prompt's queue position with a durable `admission_id`. `/queue rm N` addresses a visible queue entry; `/discard <admission_id>` acknowledges a lost execution. They are not interchangeable.

Check the exact session ID, profile, source, title, message count, archive flags, timestamps, and compression/parent lineage. A title or platform chat ID alone may match multiple session incarnations.

### 3. Inspect SQLite without mutating it

Prefer a verified backup/snapshot for forensic inspection. For a live database, SQLite read-only URI mode prevents canonical data writes, but WAL readers may still touch coordination sidecars. Do not run repair, checkpoint, `VACUUM`, or write pragmas during diagnosis.

Resolve the correct profile database first. Then use a read-only connection:

```bash
DB="/absolute/path/to/the/selected/profile/state.db" python - <<'PY'
import os
import sqlite3

con = sqlite3.connect(f"file:/absolute/path/to/profile/state.db?mode=ro", uri=True)
con.row_factory = sqlite3.Row

tables = {
    row["name"] for row in con.execute(
        "SELECT name FROM sqlite_master WHERE type='table'"
    )
}
print("database:", db)
for name in (
    "sessions", "messages", "gateway_routing", "session_admissions",
    "worker_executions", "worker_receipts", "delivery_obligations",
    "async_delegations",
):
    if name in tables:
        columns = [r["name"] for r in con.execute(f'PRAGMA table_info("{name}")')]
        print(f"{name}: {columns}")
con.close()
PY
```

Only after confirming the installed schema, query the exact session and its admissions. Typical current-schema read:

```sql
SELECT admission_id, seq, status, outcome, owner_epoch, generation
FROM session_admissions
WHERE target_session_id = ?
ORDER BY seq;

SELECT id, role, content, timestamp
FROM messages
WHERE session_id = ?
ORDER BY id;
```

If a column or table is absent, stop and inspect that version's schema; do not guess. For counts across joined tables, use `COUNT(DISTINCT sessions.id)` or count each table separately. A join can multiply rows and produce impossible session totals.

### 4. Choose the least destructive recovery

**A. Ordinary queued prompt**

- Inspect `/queue list` in the owning session.
- If the installed command help confirms the queue operation, `/queue rm N` removes only the selected visible queue item.
- Re-list the queue and confirm the intended item is gone.
- Do not use queue positions to target durable admissions.

**B. Admission status is `unknown`**

This means the gateway lost ownership while a turn was started. The turn is not automatically replayed; later inputs wait behind it.

- Inspect the exact `admission_id`, session ID, generation, transcript tail, and any worker/delivery records.
- Check whether the original action may already have run (messages sent, files changed, jobs started, API calls made).
- Ask the owner to acknowledge the lost turn. In an interactive session use `/discard <admission_id>`.
- For a targeted CLI action, current Hermes versions support:

```bash
hermes sessions discard "<session-id>" --admission "<exact-admission-id>"
```

The command prompts before changing state. Use `--yes` only after the owner has explicitly approved that exact session and admission. **Never omit `--admission` in an automated recovery**: without it, the CLI selects every unknown admission on that session.

Discard is an acknowledgement, not a retry: it marks the lost turn as interrupted and unblocks the FIFO. The original input remains in the transcript. Check side effects before resending it.

**C. Admission status is `started`**

Treat it as potentially executing. Do not cancel it by editing SQLite or deleting its row. Check the gateway owner, worker state, and logs. Wait for normal settlement or use the supported owner control surface after verifying the installed implementation. Escalate if ownership cannot be established.

**D. Admission status is `queued`**

Cancel only through a supported gateway/owner operation that targets that exact admission. The persistence layer refuses cancellation of `started` and `unknown` admissions; a raw SQL update bypasses that protection. If the installed version exposes no supported cancellation command, report the blocker instead of inventing one.

**E. Session deletion is blocked**

The session delete path is expected to refuse while queued/running work exists or an unknown turn remains. Resolve the relevant work first; do not work around the guard. Once the session is ended, has no live/unknown admissions or workers, and the owner explicitly approves deletion, delete only the exact session:

```bash
hermes sessions delete "<exact-session-id>"
```

Then verify the session is absent and neighboring sessions are unchanged.

### 5. Archive, prune, and recovery are different operations

- `hermes sessions archive` is a soft-hide operation; it does not mean the transcript was deleted.
- `hermes sessions prune` permanently deletes ended sessions matching filters. Preview with `--dry-run`; inspect the exact matches and counts before any approved write. Do not assume a default age filter matches the owner's intent.
- `hermes sessions delete <id>` targets one session.
- `hermes sessions recover` is for offline, non-destructive reconstruction of a damaged database into a separate output database. Use `--inspect-only` first. It intentionally excludes runtime-ledger tables such as `runtime_epoch`, `session_admissions`, `worker_executions`, and `worker_receipts`; it is **not** a way to recover a live FIFO or preserve in-flight work.

For a destructive cleanup, stop before execution unless all of these are true:
- the owner explicitly approved permanent deletion;
- the exact session IDs and expected count were previewed;
- active sessions and unrelated sources are excluded by verified filters;
- a fresh, restorable backup exists;
- the preview was reviewed after the final filter change.

Never convert an archive flag into a deletion candidate without confirming what that flag means in the installed schema.

### 6. Back up before any write

Use the installed version's supported `hermes backup` or snapshot command and verify the resulting archive/snapshot exists and is readable. For database-only work, use SQLite's online backup mechanism or stop every process that can write to the profile before taking an offline copy. A plain copy of only `state.db` while WAL writers are active may omit committed WAL pages.

Keep the original backup unchanged. Work on a separate copy for experiments. Record the source path, timestamp, byte size, and backup path. Never overwrite the only backup with a repaired or pruned database.

### 7. Verify the result

After the supported operation, re-read state through the owning gateway and inspect the target database copy:

- the target admission has the expected terminal status/outcome;
- no unexpected `started` or `unknown` admissions/workers remain for that session;
- the queued successor progresses once, not twice;
- routing still points to the intended session;
- the transcript contains the expected interruption/result boundary;
- the gateway is healthy and no new `stale_epoch`, persistence, or delivery errors appear;
- `PRAGMA integrity_check` returns `ok` and `PRAGMA foreign_key_check` returns no rows on the verification copy.

Do not use a successful integrity check as proof that the logical session/queue state is correct; verify both.

## Escalation packet

If the supported recovery path is unclear or fails, stop after three materially different attempts and report:

- Hermes version and selected profile/home;
- gateway process status and relevant sanitized log excerpt;
- exact session ID and source;
- exact admission ID, status, generation, and owner epoch (if present);
- counts of queued/started/unknown admissions and worker states;
- commands attempted and exact exit codes/errors;
- backup location and verification result;
- what remains UNKNOWN.

Do not ask the owner to paste the whole database or unredacted logs.

## Pitfalls

- `sessions.json` may be a gateway routing mirror, not the canonical session/transcript database. The canonical store is the profile's `state.db`.
- Archived sessions can still contain full messages; archived is not synonymous with deleted.
- Compression creates parent/child session lineage. Inspect it before deleting one member of a thread.
- `unknown` is an uncertainty fence, not a synonym for queued or failed. Discard acknowledges that uncertainty; it does not prove the turn had no side effects.
- A successful `/reset` or new session does not repair a stale runtime epoch.
- `hermes sessions recover` intentionally omits runtime ledgers; use a full backup restore when those ledgers must be preserved.
- Current upstream docs and an installed fork can differ. Verify command help and source before mutation.

## Source map (verify paths against the installed version)

- `persistence/sqlite/authority/_admission_store.py` — durable FIFO transitions, queued cancellation, boot recovery, and unknown-turn resolution.
- `gateway/session_authority.py` — gateway-owned admission control, unknown resolution, and FIFO scheduling.
- `hermes_cli/sessions_discard.py` — targeted `hermes sessions discard` command and confirmation behavior.
- `hermes_cli/sessions_cmd.py` — session deletion guard and offline recovery command.
- `persistence/sqlite/conversation/_store/sessions.py` — transactional session deletion and related lineage handling.

## References

- [Session storage and SQLite architecture](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/developer-guide/session-storage.md)
- [Gateway session lifecycle](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/developer-guide/gateway-session-lifecycle.md)
- [Sessions guide: discard, archive, prune](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/sessions.md)
- [Slash commands: queue and discard](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/reference/slash-commands.md)
- [CLI sessions commands](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/reference/cli-commands.md)
