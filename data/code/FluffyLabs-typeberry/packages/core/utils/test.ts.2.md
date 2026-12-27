---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/utils/test.ts#L235-L259
title: packages/core/utils/test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 2
chunk_total: 3
content_sha: fda7c90efdfa7f9144fe2bd843070c8b59dfc577162d371f1beb4a77631f6bf1
language: typescript
---
`packages/core/utils/test.ts` (lines 235–259)

```typescript
    const e = new Error();
    e.stack = stack;
    throw e;
  }
}

function trimStack(stack = "") {
  const firstAt = /([\s\S]+?)\s+at /;
  const res = stack.match(firstAt);
  if (res !== null) {
    return res[1];
  }
  return stack;
}

function isResult(x: unknown): x is Result<unknown, unknown> {
  return (
    x !== null &&
    typeof x === "object" &&
    "isOk" in x &&
    "isError" in x &&
    typeof x.isOk === "boolean" &&
    typeof x.isError === "boolean"
  );
}
```
