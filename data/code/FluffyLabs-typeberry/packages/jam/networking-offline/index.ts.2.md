---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/index.ts#L204-L233
title: packages/jam/networking-offline/index.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 2
chunk_total: 3
content_sha: 1e33b5ce09d9e369d42e78a164528e5fa2c9888d098799f146c2d6d4a26455b7
language: typescript
---
`packages/jam/networking-offline/index.ts` (lines 204–233)

```typescript
  const offline = OfflineNetworking.start(internal, authorshipComms);
  let finishPromise: Promise<void> | null = null;

  return {
    network,
    offline,
    finish: () => {
      if (finishPromise === null) {
        let resolveFinish!: () => void;
        let rejectFinish!: (err: unknown) => void;
        finishPromise = new Promise<void>((resolve, reject) => {
          resolveFinish = resolve;
          rejectFinish = reject;
        });

        (async () => {
          try {
            await network.sendFinish();
            await offline.finished;
          } finally {
            network.destroy();
            authorshipComms.destroy();
            defaultAuthorshipComms?.destroy();
          }
        })().then(resolveFinish, rejectFinish);
      }
      return finishPromise;
    },
  };
}
```
