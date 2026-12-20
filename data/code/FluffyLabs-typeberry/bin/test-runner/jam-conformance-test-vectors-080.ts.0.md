---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/bin/test-runner/jam-conformance-test-vectors-080.ts#L1-L45
title: bin/test-runner/jam-conformance-test-vectors-080.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 0
chunk_total: 1
content_sha: 9521dccf6693c76e7eb871d78a4048afc7c77120649b5fc5b40cf85dca853c47
language: typescript
---
`bin/test-runner/jam-conformance-test-vectors-080.ts` (lines 1–45)

```typescript
import { logger, main, parseArgs } from "./common.js";
import { runners } from "./w3f/runners.js";

main(runners, "test-vectors/jam-conformance-test-vectors_080", {
  ...parseArgs(process.argv.slice(2)),
  patterns: [".json"],
  accepted: {
    ".json": ["traces", "codec", "stf"],
  },
  ignored: [
    "genesis.json",

    // TODO [MaSi]: GP 0.8.0 is not fully supported yet, remove the entries below one by one.
    "traces/",
    "stf/accumulate/",
    "stf/assurances/",
    "stf/history/",
    "stf/reports/",

    "stf/disputes/tiny/progress_invalidates_avail_assignments-1.json",
    "stf/disputes/tiny/progress_with_bad_verdict_without_culprits-1.json",
    "stf/disputes/tiny/progress_with_bad_verdict_without_culprits-2.json",
    "stf/disputes/full/progress_invalidates_avail_assignments-1.json",
    "stf/disputes/full/progress_with_bad_verdict_without_culprits-1.json",
    "stf/disputes/full/progress_with_bad_verdict_without_culprits-2.json",
    "stf/disputes/full/progress_with_verdicts_from_resized_previous_set-1.json",
    "stf/disputes/full/progress_with_verdicts_from_resized_previous_set-2.json",

    // variable-size validator sets
    "stf/safrole/full/enact-epoch-change-with-set-resize-1.json",
    "stf/safrole/full/enact-epoch-change-with-set-resize-2.json",
    "stf/safrole/full/enact-epoch-change-with-set-resize-3.json",
    "stf/safrole/full/enact-epoch-change-with-set-resize-4.json",

    "stf/statistics/tiny/stats_epoch_change_with_set_resize-1.json",
    "stf/statistics/tiny/stats_with_epoch_change-1.json",
    "stf/statistics/full/stats_epoch_change_with_set_resize-1.json",
    "stf/statistics/full/stats_with_epoch_change-1.json",
  ],
})
  .then((r) => logger.log`${r}`)
  .catch((e) => {
    logger.error`${e}`;
    process.exit(-1);
  });
```
