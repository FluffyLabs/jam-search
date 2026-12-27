---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/crypto/README.md#L1-L14
title: packages/core/crypto/README.md
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 98257562d652340622310bda49d81f28a82cdc40d709dc2be6c76767275991c2
language: markdown
---
`packages/core/crypto/README.md` (lines 1–14)

```markdown
# Crypto entry points

`@typeberry/crypto` is the complete cryptographic implementation. It includes
native/WASM initialization and signing or verification operations.

`@typeberry/crypto/browser.js` is the dependency-light entry point for code
which only needs the encoded key/signature sizes and their opaque TypeScript
types. It has no runtime imports and does not expose cryptographic operations;
`ed25519.ts` and `bandersnatch.ts` re-export these constants and types from
`browser.ts` as the single source of truth.

Browser-facing codecs should import from `@typeberry/crypto/browser.js` rather
than the package root, so merely describing encoded data does not load native
implementations.
```
