---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/.github/workflows/publish.yml#L200-L243
title: .github/workflows/publish.yml
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 2
chunk_total: 3
content_sha: b7d500588a0af6a748565a0703dc5a697c14110f9b307c501617d3dde7d0e4e3
language: yaml
---
`.github/workflows/publish.yml` (lines 200–243)

```yaml
          token: ${{ steps.cleanup-token.outputs.token }}
          use-regex: true
          keep-n-tagged: 10
          exclude-tags: '^latest$|^[0-9]+\.[0-9]+\.[0-9]+$'
          delete-untagged: true
          dry-run: true # KEEP true until the first real run is reviewed, then flip to false

  update-release-notes:
    if: github.event_name == 'release'
    runs-on: ubuntu-latest
    needs: [publish-npm, docker]
    permissions:
      contents: write

    steps:
      - uses: actions/checkout@v7

      - name: Compute release version (strip leading v)
        id: ver
        run: |
          RAW="${{ github.event.release.tag_name }}"
          echo "version=${RAW#v}" >> "$GITHUB_OUTPUT"

      - name: Update Release Notes
        uses: softprops/action-gh-release@v3
        with:
          body: |
            ## 🐳 Docker Images

            ```bash
            # GitHub Container Registry
            docker pull ghcr.io/${{ github.repository_owner }}/typeberry:${{ steps.ver.outputs.version }}
            ```

            ## 📦 NPM Packages

            ```bash
            npm install @typeberry/lib@${{ steps.ver.outputs.version }}
            npm install @typeberry/jam@${{ steps.ver.outputs.version }}
            ```

            ---
            ${{ github.event.release.body }}
          append_body: true
```
