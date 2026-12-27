---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/node/main.ts#L348-L397
title: packages/jam/node/main.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 3
chunk_total: 4
content_sha: f0cdbfa402076580726174e7d40802f6c394c9c69ec9dcbfe43183cef9340d98
language: typescript
---
`packages/jam/node/main.ts` (lines 348–397)

```typescript
          ...baseConfig,
          blocksDb: params.rootDb.getBlocksDb(),
          statesDb: params.rootDb.getStatesDb(),
          workerParams: networkingConfig,
        }),
        params.authorshipPort,
      )
    : await spawnNetworkWorker(
        createPersistentWorkerConfig({
          ...baseConfig,
          workerParams: networkingConfig,
          ports: new Map([[AUTHORSHIP_NETWORK_PORT, params.authorshipPort]]),
        }),
      );

  // relay blocks from networking to importer
  network.setOnBlocks(async (newBlocks) => {
    for (const block of newBlocks) {
      await importer.sendImportBlock(block);
    }
  });

  // relay newly imported headers to trigger network announcements
  const onBestHeader = (header: WithHash<HeaderHash, HeaderView>) => {
    network.sendNewHeader(header).catch((e) => {
      logger.warn`Failed to relay best header to networking worker: ${e}`;
    });
  };
  bestHeader.on(onBestHeader);

  return {
    closeNetwork: async () => {
      bestHeader.off(onBestHeader);
      await finish();
    },
    networkApi: network,
    networkWorker: worker,
  };
};

function createPersistentWorkerConfig<T>(params: {
  nodeName: string;
  chainSpec: ChainSpec;
  workerParams: T;
  dbPath: string;
  blake2b: Blake2b;
  ports?: Map<string, ThreadPort>;
}): PersistentWorkerConfig<T> {
  return FjallWorkerConfig.new(params);
}
```
