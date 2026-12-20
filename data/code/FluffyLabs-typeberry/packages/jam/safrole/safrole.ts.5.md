---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/safrole/safrole.ts#L544-L657
title: packages/jam/safrole/safrole.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 5
chunk_total: 7
content_sha: 63916815dfc5ae5cabc261a5f1ef1db039c0c5a227bc2ce899941d99db4524ce
language: typescript
---
`packages/jam/safrole/safrole.ts` (lines 544–657)

```typescript
  async blockAuthorshipTransition(
    input: Omit<Input, "epochMarker" | "ticketsMarker">,
  ): Promise<Result<Omit<OkResult, "stateUpdate"> & { sealingKeySeries: SafroleSealingKeys }, SafroleErrorCode>> {
    const validatorKeysResult = await this.getValidatorKeys(input.slot, input.punishSet);

    if (validatorKeysResult.isError) {
      return Result.error(validatorKeysResult.error, validatorKeysResult.details);
    }
    const { currentValidatorData } = validatorKeysResult.ok;
    const entropy = this.getEntropy(input.slot, input.entropy);
    const sealingKeySeries = this.getSlotKeySequence(input.slot, currentValidatorData, entropy[2]);

    const epochMark = this.getEpochMark(input.slot, validatorKeysResult.ok.nextValidatorData);
    const ticketsMark = this.getTicketsMarker(input.slot);
    return Result.ok({ epochMark, ticketsMark, sealingKeySeries });
  }

  async transition(input: Input): Promise<Result<OkResult, SafroleErrorCode>> {
    if (this.state.timeslot >= input.slot) {
      return Result.error(
        SafroleErrorCode.BadSlot,
        () => `Safrole: bad slot, state timeslot ${this.state.timeslot} >= input slot ${input.slot}`,
      );
    }

    if (!this.isExtrinsicLengthValid(input.slot, input.extrinsic)) {
      return Result.error(
        SafroleErrorCode.UnexpectedTicket,
        () => `Safrole: unexpected ticket, invalid extrinsic length ${input.extrinsic.length}`,
      );
    }

    const validatorKeysResult = await this.getValidatorKeys(input.slot, input.punishSet);

    if (validatorKeysResult.isError) {
      return Result.error(validatorKeysResult.error, validatorKeysResult.details);
    }

    const { nextValidatorData, currentValidatorData, previousValidatorData, epochRoot } = validatorKeysResult.ok;

    if (!this.areTicketAttemptsValid(input.extrinsic, this.getTicketsPerValidator(nextValidatorData))) {
      return Result.error(SafroleErrorCode.BadTicketAttempt, () => "Safrole: bad ticket attempt value in extrinsic");
    }

    const entropy = this.getEntropy(input.slot, input.entropy);
    const sealingKeySeries = this.getSlotKeySequence(input.slot, currentValidatorData, entropy[2]);
    const newTicketsAccumulatorResult = await this.getNewTicketAccumulator(
      input.slot,
      input.extrinsic,
      nextValidatorData,
      epochRoot,
      entropy[2],
    );

    if (newTicketsAccumulatorResult.isError) {
      return Result.error(newTicketsAccumulatorResult.error, newTicketsAccumulatorResult.details);
    }

    const stateUpdate = {
      nextValidatorData,
      currentValidatorData,
      previousValidatorData,
      epochRoot,
      timeslot: input.slot,
      entropy,
      sealingKeySeries,
      ticketsAccumulator: asKnownSize(newTicketsAccumulatorResult.ok),
    };

    const epochMarker = this.getEpochMark(input.slot, nextValidatorData);
    const epochMarkerRes = compareWithEncoding(
      this.chainSpec,
      SafroleErrorCode.EpochMarkerInvalid,
      epochMarker,
      input.epochMarker,
      EpochMarker.Codec,
    );

    if (epochMarkerRes.isError) {
      return epochMarkerRes;
    }

    const ticketsMarker = this.getTicketsMarker(input.slot);
    const ticketsMarkerRes = compareWithEncoding(
      this.chainSpec,
      SafroleErrorCode.TicketsMarkerInvalid,
      ticketsMarker,
      input.ticketsMarker,
      TicketsMarker.Codec,
    );
    if (ticketsMarkerRes.isError) {
      return ticketsMarkerRes;
    }

    const result = {
      epochMark: epochMarker,
      ticketsMark: ticketsMarker,
      stateUpdate,
    };

    return Result.ok(result);
  }
}

function compareWithEncoding<T, D extends DescriptorRecord<T>>(
  chainSpec: ChainSpec,
  error: SafroleErrorCode,
  actual: T | null,
  expected: ViewOf<T, D> | null,
  codec: Codec<T>,
): Result<OK, SafroleErrorCode> {
  if (actual === null || expected === null) {
    // if one of them is `null`, both need to be.
    if (actual !== expected) {
```
