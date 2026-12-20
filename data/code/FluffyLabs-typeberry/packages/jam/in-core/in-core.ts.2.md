---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/in-core/in-core.ts#L208-L223
title: packages/jam/in-core/in-core.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 2
chunk_total: 3
content_sha: 2a08c517d2c46f31f7d55f101d65d42fa303d1b93f2d141e0f55a8ece63e27dc
language: typescript
---
`packages/jam/in-core/in-core.ts` (lines 208–223)

```typescript
          // exports per item and a limit for number of items
          exportsCount: tryAsU16(exportsCount),
        }),
        context,
        coreIndex,
        authorizerHash,
        authorizationGasUsed,
        authorizationOutput,
        segmentRootLookup,
        // safe to convert, since we know that number of work items is limited
        results: FixedSizeArray.new(results, tryAsU8(refineResults.length)),
      }),
      exports: asKnownSize(exports),
    };
  }
}
```
