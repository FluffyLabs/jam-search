---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/.github/workflows/release-bump-version.yml#L112-L120
title: .github/workflows/release-bump-version.yml
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 1
chunk_total: 2
content_sha: 3fea80052fc356d539762f30978b4d1677fcc8e8f365d2ce26d184d8d4c6ea38
language: yaml
---
`.github/workflows/release-bump-version.yml` (lines 112–120)

```yaml
          tag_name: v${{ steps.version.outputs.version }}
          name: Release v${{ steps.version.outputs.version }}
          body: |
            🐲 DRAFT RELEASE, please auto-generate release notes on github.

            ---
            ⚠️ **This is a draft release. It should be published after the version bump PR is merged.**
          draft: true
          prerelease: false
```
