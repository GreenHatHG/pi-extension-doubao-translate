---
created_at: 2026-12-13
updated_at: 2026-12-13
topic: translated-ordered-list-numbering
status: resolved
affected_modules: [src/index.ts, markdown-transformer]
tags: [markdown, ordered-list, translation, nested-list]
---

# Translated Ordered Lists Continue the Original Numbering

## 1. Context & Problem
The bilingual Markdown output merged an original ordered list with its translated ordered list. The renderer continued the original count, so translated items appeared as 2, 4, 6, and so on. Nested bullets in the original list triggered the bug.

## 2. Pitfalls & Failed Attempts (Gotchas - DO NOT REPEAT)
- **Attempt**: `keepListsApart` checked the last list marker at any indentation.
  - **Failure Reason**: A trailing nested `-` bullet replaced the parent `1.` marker. The delimiter check then saw different list types and returned the translated block unchanged. Markdown merged both ordered lists and continued the count.
- **Attempt**: Load `src/index.ts` directly with `node -e "require('./src/index.ts')"` for a regression test.
  - **Failure Reason**: The package uses `"type": "commonjs"`, but the source uses ES module imports. Node failed with `Cannot use import statement outside a module`. The repo's `jiti` dependency loaded the real extension instead.

## 3. Decision & Verified Solution
- **Chosen Approach**: Compare the translated list marker with the last original marker at the same indentation. Keep the existing delimiter switch from `1.` to `1)`; this starts a new Markdown list, while the TUI renders its own count from 1.
- **Key Changes**: Updated `keepListsApart` in `src/index.ts`. Nested bullets no longer hide the parent ordered-list marker. A full transformer regression with two ordered items and nested bullets passed. `npm exec --yes --package=typescript -- tsc --noEmit` also passed.
- **Minimal Code / Command Reference**:
  ```ts
  const indent = f[1].length;
  let p: RegExpMatchArray | null = null;
  for (const line of tail.split("\n")) {
    const hit = line.match(listMarker);
    if (hit && hit[1].length === indent) p = hit;
  }
  // Same-type lists still need different delimiters to stay separate.
  const next = ordered ? (fCh === "." ? ")" : ".") : fCh === "-" ? "*" : "-";
  ```

## 4. Hard Constraints for Future AI
- ALWAYS compare original and translated list markers at the same indentation.
- NEVER use a trailing nested bullet to decide the parent list type or delimiter.
- ALWAYS test adjacent original and translated ordered lists with nested bullets through the real Markdown transformer.
