---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/bin/convert/main.ts#L261-L287
title: bin/convert/main.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 2
chunk_total: 3
content_sha: 63116da0c74e4910193de17a709293a653c90842bdd651dc5a45f245205a008e
language: typescript
---
`bin/convert/main.ts` (lines 261–287)

```typescript
  const spec = getChainSpec(flavor);

  let data: unknown;

  if (input.type === "blob") {
    if (decodeType.decode === undefined) {
      throw new Error(`${decodeType.name} does not support decoding from binary data.`);
    }
    const decoder = typeof decodeType.decode === "function" ? decodeType.decode(spec) : decodeType.decode;
    data = Decoder.decodeObject(decoder, input.data, spec);
  } else if (input.type === "json") {
    if (decodeType.json === undefined) {
      throw new Error(`${decodeType.name} does not support reading from JSON.`);
    }
    data = parseFromJson(input.data, decodeType.json(spec));
  } else {
    assertNever(input);
  }

  const { processed, type } = processOutput(spec, await blake2b, data, decodeType, process);

  return {
    processed,
    type,
    spec,
  };
}
```
