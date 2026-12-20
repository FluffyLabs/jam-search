---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/safrole/safrole.test.ts#L467-L595
title: packages/jam/safrole/safrole.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 5
chunk_total: 9
content_sha: 1e265ae291073cee7a331ec289e654fab90960589f64cf0c0cbd4f17dc9864cd
language: typescript
---
`packages/jam/safrole/safrole.test.ts` (lines 467–595)

```typescript
        attempt: tryAsTicketAttempt(0),
        id: Bytes.fill(HASH_SIZE, 3),
      }),
      Ticket.create({
        attempt: tryAsTicketAttempt(0),
        id: Bytes.fill(HASH_SIZE, 10),
      }),
      Ticket.create({
        attempt: tryAsTicketAttempt(0),
        id: Bytes.fill(HASH_SIZE, 4),
      }),
      Ticket.create({
        attempt: tryAsTicketAttempt(0),
        id: Bytes.fill(HASH_SIZE, 9),
      }),
      Ticket.create({
        attempt: tryAsTicketAttempt(0),
        id: Bytes.fill(HASH_SIZE, 5),
      }),
      Ticket.create({
        attempt: tryAsTicketAttempt(0),
        id: Bytes.fill(HASH_SIZE, 8),
      }),
      Ticket.create({
        attempt: tryAsTicketAttempt(0),
        id: Bytes.fill(HASH_SIZE, 6),
      }),
      Ticket.create({
        attempt: tryAsTicketAttempt(0),
        id: Bytes.fill(HASH_SIZE, 7),
      }),
    ]);

    const input: Input = {
      slot: timeslot,
      entropy,
      extrinsic,
      punishSet,
      epochMarker: null,
      ticketsMarker: reencodeAsView(TicketsMarker.Codec, TicketsMarker.create({ tickets }), tinyChainSpec),
    };

    const result = await safrole.transition(input);
    assert.ok(result.isOk, "Expected transition to pass successfully");

    deepEqual(
      result.ok.ticketsMark,
      TicketsMarker.create({
        tickets: asKnownSize([
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 1),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 12),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 2),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 11),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 3),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 10),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 4),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 9),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 5),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 8),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 6),
          }),
          Ticket.create({
            attempt: tryAsTicketAttempt(0),
            id: Bytes.fill(HASH_SIZE, 7),
          }),
        ]),
      }),
    );
  });

  it("should return correct result for empty data", async () => {
    const punishSet = SortedSet.fromArray<Ed25519Key>(hashComparator);
    const state: SafroleState = {
      timeslot: tryAsTimeSlot(1),
      entropy: FixedSizeArray.new(
        [
          Bytes.zero(HASH_SIZE).asOpaque(),
          Bytes.zero(HASH_SIZE).asOpaque(),
          Bytes.zero(HASH_SIZE).asOpaque(),
          Bytes.zero(HASH_SIZE).asOpaque(),
        ],
        4,
      ),
      previousValidatorData: validators,
      currentValidatorData: validators,
      designatedValidatorData: validators,
      nextValidatorData: validators,
      ticketsAccumulator: asKnownSize([]),
      sealingKeySeries: fakeSealingKeys,
      epochRoot: Bytes.zero(BANDERSNATCH_RING_ROOT_BYTES).asOpaque(),
    };
    const safrole = new Safrole(tinyChainSpec, blake2b, state, bwasm);
    const timeslot = tryAsTimeSlot(2);
    const entropy: EntropyHash = Bytes.zero(HASH_SIZE).asOpaque();
    const extrinsic: TicketsExtrinsic = asKnownSize([
      {
        attempt: tryAsTicketAttempt(0),
```
