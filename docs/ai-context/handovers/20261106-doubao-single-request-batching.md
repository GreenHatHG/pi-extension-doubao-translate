---
created_at: 2026-11-06
updated_at: 2026-12-07
topic: doubao-single-request-batching
status: resolved
affected_modules: [src/index.ts]
tags: [doubao, translate, batching, marker-split, bilingual-interleave, ai-channel, length-guard]
---

# Doubao Translate: One Request Per Reply (Numbered Marker Batching)

## 1. Context & Problem
The doubao server is a plain HTTP API (`POST /translate`, no system-prompt control). The old `translateText()` fired one request per prose chunk, so a reply with 3 code fences = up to 4 requests. Too many requests risks getting the account blocked. Goal: one request per assistant reply, code fences never translated.

## 2. Pitfalls & Failed Attempts (Gotchas - DO NOT REPEAT)
- **Attempt**: `Promise.all` per prose chunk (original design).
  - **Failure Reason**: N requests per reply; rate-limit/block risk.
- **Attempt**: Ask the model to preserve a `@@SPLIT@@` marker.
  - **Failure Reason**: Doubao server is a fixed API with no prompt injection point. Nothing tells it to keep the marker. Rejected by user.
- **Attempt**: Retry a chunk individually when its marker is missing.
  - **Failure Reason**: Defeats the batching goal; retry storms increase block risk. Rule: never retry. (SUPERSEDED 2026-11-06: doubao does drop 【1】 in practice; a bounded per-segment retry replaced the inline-notice-only path — see Section 3.)
- **Attempt**: One segment per code-fence gap only.
  - **Failure Reason**: A reply with no code fences became ONE giant segment, so its translation rendered as a single block under the whole reply instead of per-paragraph双语.
- **Assumption**: The `【n】` markers survive translation verbatim because they are CJK punctuation.
  - **Failure Reason**: WRONG (2026-11-30). Doubao normalizes the fullwidth `【n】` to ASCII `[n]` (sometimes `〔n〕`) in its reply. The splitter matched only `【(\d+)】`, found zero markers, `splitTranslation()` returned `null`, and the extension reported a bogus `翻译不可用：unknown` even though the server logged a successful `✓`. Reproduced 6/6 runs against `POST /translate`.
- **Attempt**: Batch every reply on the doubao machine channel (`translate_service:"0"`).
  - **Failure Reason**: Marker batches come back word-by-word literal ("mechanic"→"机械师", "ordering"→"订购"). Measured 2026-12-07: quality is flat across body sizes (0.2KB–3.7KB) but degrades the moment the request holds any marker segment (N≥2); the machine channel cannot reproduce AI-channel phrasing at any size, for any whitespace variant of the input.
- **Attempt**: Treat the long-reply quality loss as a length problem and hunt a length threshold.
  - **Failure Reason**: No length threshold exists in the tested range. The cliff is markers-vs-no-markers, plus the AI channel's slowdown near 9000 chars. The user's "short=good" memory was the AI channel (app 划词 / the old API default); the extension ran the machine channel since the 2026-11-20 switch.

- **Attempt**: Merge per-batch results with `cellTrans.set(k, v)` for each batch.
  - **Failure Reason**: One table's cells can span multiple batches; replacing the whole cell map drops earlier batches' cells, so `rebuildTable` renders those rows in the original language. Merge the inner `row:col` maps instead (verified by adversarial test, 2026-12-07).

## 3. Decision & Verified Solution
- **Chosen Approach**: Merge all translatable prose chunks into ONE request body with numbered CJK markers `【1】...【2】...`. Split the reply back on the markers. Single-chunk replies skip markers entirely (plain prose). (2026-11-30) The splitter must accept every bracket style doubao emits — it normalizes the fullwidth `【n】` to ASCII `[n]`, so matching only `【n】` finds zero markers.
- **Key Changes**: `src/index.ts` — replaced per-chunk `Promise.all` with `buildRequest()` + `splitTranslation()`. Code fences still extracted by `splitCode()` and spliced back untouched.
- **Bilingual interleave (2026-11-06)**: `splitCode()` now also splits prose into paragraphs (`/\n\s*\n/`); each paragraph is its own marker segment. `reassemble()` emits each English paragraph followed by its Chinese. Headings/short paras (< MIN_LENGTH) stay untranslated. User wanted paragraph-level对照, not a full-reply translation block.
- **Per-segment retry (2026-11-06)**: doubao sometimes drops or merges 【1】. Slots that come back as the missing notice are retried individually (no markers, parallel via semaphore, `fillMissing()`); the inline notice shows only if that retry also fails.
- **Failure display rule (user decision)**: A segment whose marker is missing keeps its slot but shows `*(translation unavailable: segment N missing from response)*` — italic + parens, same style as the server-unreachable notice, so error text can't be mistaken for translation prose. If the reply has NO markers at all, drop the whole translation and show original (returns `null`).
- **AI channel switch (2026-12-07)**: every request sends `service:"1"` (AI 翻译通道). doubao_hook `/translate` gained an optional `service` field (default `"0"` = machine, unchanged for other callers); the plugin always passes `"1"`. The AI channel preserves `【n】` markers (fullwidth) and translates technical prose far better; the machine channel is NEVER used.
- **Length guard (2026-12-07)**: the AI channel slows down near 9000 chars (~205s recorded). `AI_CHANNEL_MAX_CHARS = 9000` in `src/index.ts`, measured on the FINAL request body (post code-fence extraction + markers). Over-cap bodies split into cap-sized batches of ≤9000 chars, sent concurrently (`chunkUnits` → `translateBatch` ×N, merged by partIdx; a typical over-cap reply needs two requests). A single unit ≥9000 has no safe split → skip with failure notice `oversized segment > 9000 chars (cannot split)`. Client HTTP timeout raised 120s → 300s to match the server budget. Verified live: a 10.7KB reply → 2 requests (8736+2178 chars, both AI通道, 32s); an 11KB single-paragraph reply → 0 requests + failure notice.
- **Minimal Code / Command Reference**:
  ```ts
  const MARKER_RE = /[【〔\[](\d+)[】〕\]]/g; // accept 【n】, [n], 〔n〕 — doubao normalizes fullwidth to ASCII
  // build: idxs.map((partIdx, i) => `【${i + 1}】${parts[partIdx]}`).join("\n\n")
  // split: walk MARKER_RE, slice between markers into a Map<number,string>;
  //        missing segments -> missingNotice(n); empty Map -> null (no retry)
  ```

## 4. Hard Constraints for Future AI
- NEVER use the machine channel — every request sends `service:"1"` (AI channel); never omit `service` and never send `"0"`.
- ALWAYS keep every request body under 9000 chars: one request normally; over-cap bodies split into as many cap-sized batches as needed (typically two); plus bounded per-segment retries for dropped markers. Splitting is the guard, not a rejection.
- ALWAYS measure the 9000-char cap on the final request body (after code-fence extraction and `【n】` assembly), never the raw reply text.
- ALWAYS split prose into paragraphs, not just at code fences, or bilingual对照 degrades to a full-reply block.
- ALWAYS keep `splitCode()` and `reassemble()` paragraph-splitting regexes identical (`/\n\s*\n/`), or part indexes desync and translations land under the wrong paragraph.
- ALWAYS make `MARKER_RE` accept every bracket style doubao emits (`【n】`, `[n]`, `〔n〕`). Matching only `【n】` finds zero markers after normalization and silently reports `unknown`.
- ALWAYS use `*(...)*` italic-paren style for any inline error text so it can't be confused with translation prose.
- ALWAYS keep fenced code blocks out of the request body; splice them back byte-identical (keep surrounding whitespace — trimming it breaks the markdown fence).
- ALWAYS keep every request body under `AI_CHANNEL_MAX_CHARS` (9000): over-cap bodies split into two requests; a single unit over the cap skips with a failure notice.
- User misconception to correct if it resurfaces: "it's already one request" is FALSE for replies with code fences — old code was one request per chunk.
