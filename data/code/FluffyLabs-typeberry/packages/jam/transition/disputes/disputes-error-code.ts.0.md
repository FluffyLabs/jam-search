---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/transition/disputes/disputes-error-code.ts#L1-L19
title: packages/jam/transition/disputes/disputes-error-code.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 0
chunk_total: 1
content_sha: 8b4c702d4e15861e592819777f527f9e0b8f6fc76d047df59b7d8149f4fcae85
language: typescript
---
`packages/jam/transition/disputes/disputes-error-code.ts` (lines 1–19)

```typescript
export enum DisputesErrorCode {
  AlreadyJudged = "already_judged",
  BadVoteSplit = "bad_vote_split",
  VerdictsNotSortedUnique = "verdicts_not_sorted_unique",
  JudgementsNotSortedUnique = "judgements_not_sorted_unique",
  CulpritsNotSortedUnique = "culprits_not_sorted_unique",
  FaultsNotSortedUnique = "faults_not_sorted_unique",
  NotEnoughCulprits = "not_enough_culprits",
  NotEnoughFaults = "not_enough_faults",
  CulpritsVerdictNotBad = "culprits_verdict_not_bad",
  FaultVerdictWrong = "fault_verdict_wrong",
  OffenderAlreadyReported = "offender_already_reported",
  BadJudgementAge = "bad_judgement_age",
  BadValidatorIndex = "bad_validator_index",
  BadSignature = "bad_signature",
  BadGuarantorKey = "bad_guarantor_key",
  BadAuditorKey = "bad_auditor_key",
  BadVotesCount = "bad_votes_count",
}
```
