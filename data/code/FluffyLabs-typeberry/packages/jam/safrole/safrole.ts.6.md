---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/safrole/safrole.ts#L652-L670
title: packages/jam/safrole/safrole.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 6
chunk_total: 7
content_sha: 16ed41599b2cb28ee262ec56a1a9951766a0f823ccd6550b62f9a9f8e180079c
language: typescript
---
`packages/jam/safrole/safrole.ts` (lines 652–670)

```typescript
  expected: ViewOf<T, D> | null,
  codec: Codec<T>,
): Result<OK, SafroleErrorCode> {
  if (actual === null || expected === null) {
    // if one of them is `null`, both need to be.
    if (actual !== expected) {
      return Result.error(error, () => `${SafroleErrorCode[error]} Expected: ${expected}, got: ${actual}`);
    }
    return Result.ok(OK);
  }

  // compare the literal encoding.
  const encoded = Encoder.encodeObject(codec, actual, chainSpec);
  if (!encoded.isEqualTo(expected.encoded())) {
    return Result.error(error, () => `${SafroleErrorCode[error]} Expected: ${expected.encoded()}, got: ${encoded}`);
  }

  return Result.ok(OK);
}
```
