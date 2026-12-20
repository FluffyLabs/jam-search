---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/transition/disputes/disputes.ts#L98-L188
title: packages/jam/transition/disputes/disputes.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 1
chunk_total: 6
content_sha: 05d46baac35863ace01be6533fbffdb5997f546121f44288503acf2d0a402d86
language: typescript
---
`packages/jam/transition/disputes/disputes.ts` (lines 98–188)

```typescript
    // https://graypaper.fluffylabs.dev/#/579bd12/12c50112c601
    if (!isUniqueSortedBy(disputes.faults, "key")) {
      return Result.error(DisputesErrorCode.FaultsNotSortedUnique, () => "Faults are not uniquely sorted by key");
    }

    const faultsLength = disputes.faults.length;
    for (let i = 0; i < faultsLength; i++) {
      const { key, workReportHash, wasConsideredValid } = disputes.faults[i];
      // check if some offenders weren't reported earlier
      // https://graypaper.fluffylabs.dev/#/579bd12/12a20112a201
      const isInPunishSet = this.state.disputesRecords.asDictionaries().punishSet.has(key);

      if (isInPunishSet) {
        return Result.error(
          DisputesErrorCode.OffenderAlreadyReported,
          () => `Offender already reported: fault ${i}, key=${key}`,
        );
      }

      // check if the auditor key is correct
      // https://graypaper.fluffylabs.dev/#/85129da/12a20112a201?v=0.6.3
      if (!allValidatorKeys.has(key)) {
        return Result.error(DisputesErrorCode.BadAuditorKey, () => `Bad auditor key: fault ${i}, key=${key}`);
      }

      // verify if the fault will be included in new good/bad set
      // it may be not correct as in GP there is "iff" what means it should be rather
      // if (!wasConsideredValid || isInNewGoodSet || !isInNewBadSet) return DisputesErrorCode.FaultVerdictWrong;
      // but it does not pass the tests
      // https://graypaper.fluffylabs.dev/#/579bd12/128a01129601
      if (wasConsideredValid) {
        const { goodSet, badSet } = newItems.asDictionaries();
        const isInNewGoodSet = goodSet.has(workReportHash);
        const isInNewBadSet = badSet.has(workReportHash);

        if (isInNewGoodSet || !isInNewBadSet) {
          return Result.error(
            DisputesErrorCode.FaultVerdictWrong,
            () =>
              `Fault verdict wrong: fault ${i}, work report=${workReportHash}, inGood=${isInNewGoodSet}, inBad=${isInNewBadSet}`,
          );
        }
      }

      // verify fault signature. Verification was done earlier, here we only check the result.
      // https://graypaper.fluffylabs.dev/#/579bd12/12a90112a901
      const result = verificationResult.faults[i];
      if (!result.isValid) {
        return Result.error(DisputesErrorCode.BadSignature, () => `Invalid signature for fault: ${i}`);
      }
    }

    return Result.ok(null);
  }

  private verifyVerdicts(
    disputes: DisputesExtrinsic,
    verificationResult: VerificationOutput,
  ): Result<Ok, DisputesErrorCode> {
    // check if verdicts are correctly sorted
    // https://graypaper.fluffylabs.dev/#/579bd12/12c40112c401
    if (!isUniqueSortedBy(disputes.verdicts, "workReportHash")) {
      return Result.error(
        DisputesErrorCode.VerdictsNotSortedUnique,
        () => "Verdicts are not uniquely sorted by work report hash",
      );
    }

    // check if judgement are correctly sorted
    // https://graypaper.fluffylabs.dev/#/579bd12/123702123802
    if (disputes.verdicts.some((verdict) => !isUniqueSortedByIndex(verdict.votes))) {
      return Result.error(
        DisputesErrorCode.JudgementsNotSortedUnique,
        () => "Judgements are not uniquely sorted by index",
      );
    }

    const currentEpoch = Math.floor(this.state.timeslot / this.chainSpec.epochLength);
    let voteSignatureIndex = 0;
    for (const { votesEpoch, votes } of disputes.verdicts) {
      // https://graypaper.fluffylabs.dev/#/579bd12/12bb0012bc00
      if (votesEpoch !== currentEpoch && votesEpoch + 1 !== currentEpoch) {
        return Result.error(
          DisputesErrorCode.BadJudgementAge,
          () => `Bad judgement age: epoch=${votesEpoch}, current=${currentEpoch}`,
        );
      }

      const k = votesEpoch === currentEpoch ? this.state.currentValidatorData : this.state.previousValidatorData;

      // NOTE: before GP 0.8.0 the number of votes was guaranteed by the codec (fixed-length).
```
