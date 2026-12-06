---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/.github/scripts/load-test-ref.sh#L1-L4
title: .github/scripts/load-test-ref.sh
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-05T16:08:01Z'
last_modified: '2026-12-05T16:08:01Z'
chunk_index: 0
chunk_total: 1
content_sha: b34001123d1cc9db0700e76e994c4c29c300d836639db455e820a107361cb932
language: bash
---
`.github/scripts/load-test-ref.sh` (lines 1–4)

```bash
#!/bin/sh
REF=a7d2f81a3e4e755ddf9a3b59598d98ce9f08ac22

echo "TEST_VECTORS_REF=$REF" >> "$GITHUB_ENV"
```
