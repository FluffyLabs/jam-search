---
type: page
content_kind: code
url: 'https://github.com/tomusdrw/anan-as/blob/main/bin/src/json-parse.ts#L1-L22'
title: bin/src/json-parse.ts
site: github.com/tomusdrw/anan-as
created_at: '2026-12-07T08:00:22Z'
last_modified: '2026-12-07T08:00:22Z'
chunk_index: 0
chunk_total: 1
content_sha: 5daf36561ff84873c75329be9f3602839463001d051f043daa64a3c29548b483
language: typescript
---
`bin/src/json-parse.ts` (lines 1–22)

```typescript
/**
 * JSON parsing with exact BigInt support for large integer literals.
 *
 * `json-bigint-patch` 0.0.9 detects lossy numbers with a "shortest-string
 * round-trip" heuristic (`context.source != value.toString()`), which misidentifies
 * valid large integer literals (e.g. 9332165983064197000) as safe numbers and returns
 * a lossy float. This reviver re-converts the value once the patch's own conversion
 * has been applied, restoring exact BigInt values for integer literals that cannot
 * be represented as safe integers.
 */
export function parseJson<T = unknown>(text: string): T {
  return JSON.parse(text, (_key, value) => {
    if (typeof value === "number" && Number.isInteger(value) && !Number.isSafeInteger(value)) {
      try {
        return BigInt(value.toString());
      } catch {
        return value;
      }
    }
    return value;
  });
}
```
