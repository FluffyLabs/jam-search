---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/transition/accumulate/accumulate-queue.test.ts#L247-L287
title: packages/jam/transition/accumulate/accumulate-queue.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 3
chunk_total: 4
content_sha: a53d20013f0859aafeef2d13c2bdd73cd6a1978b71b2323e3dd74498a9108fa2
language: typescript
---
`packages/jam/transition/accumulate/accumulate-queue.test.ts` (lines 247–287)

```typescript
      ];
      const processedHashes: HashSet<WorkPackageHash> = HashSet.new();

      const result = pruneQueue(reportsToAccumulate, processedHashes);

      deepEqual(result, reportsToAccumulate);
    });

    it("should remove report when processed hash set contains it", () => {
      const workReportHash = createWorkReportHash(0);
      const reportsToAccumulate = [
        createNotAccumulatedWorkReport(workReportHash),
        createNotAccumulatedWorkReport(createWorkReportHash(1)),
      ];
      const processedHashes: HashSet<WorkPackageHash> = HashSet.from([workReportHash]);
      const expectedReportsToAccumulate = reportsToAccumulate.slice(1);

      const result = pruneQueue(reportsToAccumulate, processedHashes);

      deepEqual(result, expectedReportsToAccumulate);
    });

    it("should remove work package hash from dependencies when processed hash set contains it", () => {
      const dependencyHash = createWorkReportHash(0);
      const workReportHash = createWorkReportHash(1);
      const reportsToAccumulate = [
        createNotAccumulatedWorkReport(workReportHash, [dependencyHash]),
        createNotAccumulatedWorkReport(createWorkReportHash(2)),
      ];
      const processedHashes: HashSet<WorkPackageHash> = HashSet.from([dependencyHash]);
      const expectedReportsToAccumulate = [
        createNotAccumulatedWorkReport(workReportHash),
        ...reportsToAccumulate.slice(1),
      ];

      const result = pruneQueue(reportsToAccumulate, processedHashes);

      deepEqual(result, expectedReportsToAccumulate);
    });
  });
});
```
