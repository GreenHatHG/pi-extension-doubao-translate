---
created_at: 2026-12-08
updated_at: 2026-12-08
topic: translate-tree-leaf-path-selection
status: resolved
affected_modules: [src/index.ts]
tags: [doubao, translate, tree, branch, sessionManager, buildContextEntries, lastTextOf, target-selection]
---

# Doubao Translate: /translate Targets Wrong Message After /tree Branch Jump

## 1. Context & Problem
After `/tree` navigation to an earlier point, manual `/translate` "did nothing" on screen even though the request succeeded. Root cause: the `/translate` handler scanned the WHOLE session file, not the visible root→leaf path. After a jump, abandoned-branch messages still sit at the file tail and win the backward scan. The jumped-to message was also invisible: it carried a real `bash` toolCall, so `lastTextOf()` disqualified it and the scan silently landed on the next assistant message further down the file.

## 2. Pitfalls & Failed Attempts (Gotchas - DO NOT REPEAT)
- **Attempt**: Assume transport failure when "translate does nothing".
  - **Failure Reason**: `/tmp/doubao-server.log` showed `✓` three times (594-char payloads at 15:06–15:07) — the translation SUCCEEDED, but on the wrong message (the abandoned-branch summary). The result was stored, yet never rendered because that message was not on screen. Check WHICH text was sent (char count in server log vs message length in session jsonl) before suspecting the transport.
- **Assumption**: `getEntries()` returns what the user sees.
  - **Failure Reason**: In pi, `getEntries()` returns ALL file entries and ignores the leaf pointer (`dist/core/session-manager.js` ~line 995). Only `buildContextEntries()` walks the root→leaf path — it is the same list `renderInitialMessages()` renders after navigation. It is on `ReadonlySessionManager`, so extension code CAN use it.
- **Assumption**: `/tree` navigation re-triggers translation of history.
  - **Failure Reason**: Navigation emits only `session_before_tree`/`session_tree` — NO per-message events. `message_end` never fires for re-rendered history, so the auto path cannot backfill it. Only translated-while-live messages have entries in the `translations` map.
- **Assumption**: The branch tip after a jump is always an assistant text message.
  - **Failure Reason**: Jumping to a user message sets leafId to its PARENT; jumping to an assistant message sets leafId to that message itself. The "latest assistant reply" lookup must tolerate both shapes.

## 3. Decision & Verified Solution
- **Chosen Approach**: Make target selection follow the visible leaf path, and let the manual path see tool-call messages. Two one-line semantic changes; auto path untouched.
- **Key Changes**: `src/index.ts` (verified by adversarial sub-agent against the real incident session, E2E with real handlers + stub doubao server; `tsc --noEmit` strict passes)
  - `/translate` + `/zh` backfill: `ctx.sessionManager.getEntries()` → `ctx.sessionManager.buildContextEntries()`.
  - `lastTextOf(message, allowToolCalls = false)`: new second param; toolCall-disqualification gate wrapped in `!allowToolCalls`. Manual `/translate` calls `lastTextOf(msg, true)`; auto `message_end` and `/zh` backfill keep the strict one-arg call.
  - `CONTROL_PLANE_TOOLS` (`watchdog_decide`) stays exempt in BOTH modes.
- **Minimal Code / Command Reference**:
  ```ts
  function lastTextOf(
    message: { content?: Array<{ type: string; text?: string; name?: string }> },
    allowToolCalls = false,
  ): string | undefined {
    if (!Array.isArray(message.content)) return undefined;
    if (!allowToolCalls && message.content.some((c) => c.type === "toolCall" && !CONTROL_PLANE_TOOLS.has(c.name ?? ""))) {
      return undefined;
    }
    // ... last non-empty text block
  }
  // /translate scan:
  const entries = ctx.sessionManager.buildContextEntries(); // visible path, not file tail
  const t = lastTextOf(msg, true);                          // manual: bypass toolCall guard
  ```

## 4. Hard Constraints for Future AI
- NEVER use `getEntries()` for "latest reply" selection in a branched session — it sees abandoned branches. ALWAYS use `buildContextEntries()` for anything the user can see on screen.
- NEVER gate the manual `/translate` path by message shape (toolCalls, length, CJK ratio) — manual means "translate what I'm looking at". Same principle as the force-gates doc (20261110): any gate on the manual path is wrong.
- ALWAYS keep the auto path (`message_end`) strict: real toolCalls still disqualify; only the manual path gets `allowToolCalls=true`.
- When "translate did nothing", FIRST compare server log payload char counts with candidate message lengths in the session jsonl — silent success on the wrong target looks identical to failure from the UI.
- Editing pi session state via `branch(id)` only moves the leaf pointer; it appends nothing and fires no message events.
