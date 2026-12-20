---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/transition/accumulate/accumulate-queue.test.ts#L91-L170
title: packages/jam/transition/accumulate/accumulate-queue.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 1
chunk_total: 4
content_sha: 13e12023a9dd5353922cd781401ccfa5691e33f22df1b010339d080058fe2de1
language: typescript
---
`packages/jam/transition/accumulate/accumulate-queue.test.ts` (lines 91–170)

```typescript
      return queue;
    };

    const createEmptyAccumulationQueue = (): NotYetAccumulatedReport[][] => {
      const queue = new Array(tinyChainSpec.epochLength);
      queue.fill([]);
      return queue;
    };

    const createAccumulateQueue = (
      recentlyAccumulated: HashSet<WorkPackageHash>[] = createEmptyRecentlyAccumulated(),
      accumulationQueue: NotYetAccumulatedReport[][] = createEmptyAccumulationQueue(),
    ) =>
      new AccumulateQueue(
        tinyChainSpec,
        InMemoryState.partial(tinyChainSpec, {
          privilegedServices: PrivilegedServices.create({
            manager: tryAsServiceId(0),
            assigners: tryAsPerCore(new Array(tinyChainSpec.coresCount).fill(tryAsServiceId(0)), tinyChainSpec),
            delegator: tryAsServiceId(0),
            registrar: tryAsServiceId(0),
            autoAccumulateServices: new Map(),
          }),
          recentlyAccumulated: tryAsPerEpochBlock(recentlyAccumulated, tinyChainSpec),
          accumulationQueue: tryAsPerEpochBlock(accumulationQueue, tinyChainSpec),
          timeslot: tryAsTimeSlot(1),
        }),
      );

    describe("getWorkReportsToAccumulateImmediately", () => {
      it("should return reports without prerequisites", () => {
        const accumulationQueue = createAccumulateQueue();
        const reportsWithoutPrerequisitesAndSegments = [createWorkReport(createWorkReportHash(0))];
        const reportsWithPrerequisites = [createWorkReport(createWorkReportHash(1), [createWorkReportHash(2)])];
        const reports = [...reportsWithPrerequisites, ...reportsWithoutPrerequisitesAndSegments];

        const result = accumulationQueue.getWorkReportsToAccumulateImmediately(reports);

        deepEqual(result, reportsWithoutPrerequisitesAndSegments);
      });

      it("should return reports without segments", () => {
        const accumulationQueue = createAccumulateQueue();
        const reportsWithoutPrerequisitesAndSegments = [createWorkReport(createWorkReportHash(0))];
        const reportsWithSegments = [createWorkReport(createWorkReportHash(1), undefined, [createWorkPackageInfo(3)])];
        const reports = [...reportsWithoutPrerequisitesAndSegments, ...reportsWithSegments];

        const result = accumulationQueue.getWorkReportsToAccumulateImmediately(reports);

        deepEqual(result, reportsWithoutPrerequisitesAndSegments);
      });
    });

    describe("getWorkReportsToAccumulateLater", () => {
      it("should return report with prerequisites", () => {
        const accumulationQueue = createAccumulateQueue();
        const reportsWithoutPrerequisitesAndSegments = [createWorkReport(createWorkReportHash(0))];
        const prerequisites = [createWorkReportHash(2)];
        const reportsWithPrerequisites = [createWorkReport(createWorkReportHash(1), prerequisites)];
        const reports = [...reportsWithPrerequisites, ...reportsWithoutPrerequisitesAndSegments];
        const expectedReports = reportsWithPrerequisites.map((report) =>
          NotYetAccumulatedReport.create({ report, dependencies: asKnownSize(prerequisites) }),
        );

        const result = accumulationQueue.getWorkReportsToAccumulateLater(reports);

        deepEqual(result, expectedReports);
      });

      it("should return report with segments", () => {
        const accumulationQueue = createAccumulateQueue();
        const segments = [createWorkPackageInfo(3)];
        const segmentHashes = segments.map((segment) => segment.workPackageHash);
        const reportsWithoutPrerequisitesAndSegments = [createWorkReport(createWorkReportHash(0))];
        const reportsWithSegments = [createWorkReport(createWorkReportHash(1), undefined, segments)];
        const reports = [...reportsWithoutPrerequisitesAndSegments, ...reportsWithSegments];
        const expectedResult = reportsWithSegments.map((report) =>
          NotYetAccumulatedReport.create({ report, dependencies: asKnownSize(segmentHashes) }),
        );

```
