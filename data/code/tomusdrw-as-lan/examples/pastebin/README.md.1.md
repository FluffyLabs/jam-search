---
type: page
content_kind: code
url: >-
  https://github.com/tomusdrw/as-lan/blob/main/examples/pastebin/README.md#L75-L86
title: examples/pastebin/README.md
site: github.com/tomusdrw/as-lan
created_at: '2026-12-14T10:22:38+01:00'
last_modified: '2026-12-14T10:22:38+01:00'
chunk_index: 1
chunk_total: 2
content_sha: 313916ca0afa9067079706312f0a188370c468f951603805c63f253623ec985c
language: markdown
---
`examples/pastebin/README.md` (lines 75–86)

```markdown
   - To add rate-limiting, pair this with an `authorize:<coreIndex>` storage
     key tracking recent submission counts. Note: `is_authorized` runs
     pre-refine and has restricted SDK access (see
     `docs/src/sdk-api/authorize.md`).

## Limitations (v1)

- **No authentication**: anyone can submit. The service pays all storage
  costs.
- **No rate limit**: a flood can fill the recent-ring buffer in 32 slots.
- **First-writer-wins idempotency**: re-submitting the same hash silently
  preserves the original slot rather than refreshing the TTL.
```
