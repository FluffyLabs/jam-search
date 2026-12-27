---
type: page
content_kind: code
url: 'https://github.com/FluffyLabs/typeberry/blob/main/bin/lib/README.md#L103-L207'
title: bin/lib/README.md
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 1
chunk_total: 4
content_sha: 904da0b33a92a17869748d0c3f68b9309e200684c7d9f813bd0d2414479b8796
language: markdown
---
`bin/lib/README.md` (lines 103–207)

```markdown
import { createAuthorshipNetworkingComms, startOfflineNetworkingWorker } from "@typeberry/lib/networking-offline";
import { Block, emptyBlock, reencodeAsView, tryAsEpoch } from "@typeberry/lib/block";
import { Bytes } from "@typeberry/lib/bytes";
import { tinyChainSpec } from "@typeberry/lib/config";
import { HASH_SIZE, WithHash } from "@typeberry/lib/hash";
import { DirectPort } from "@typeberry/lib/workers-api";

type BlockView = import("@typeberry/lib/block").BlockView;
type HeaderHash = import("@typeberry/lib/block").HeaderHash;

// Start without authorship (submitted tickets default to rejected with `false`).
const standalone = startOfflineNetworkingWorker();
const rejectedWithoutAuthorship = await standalone.offline.submitTickets(tryAsEpoch(0), []);
await standalone.finish();

// Or connect a custom authorship peer port using `createAuthorshipNetworkingComms`.
const [networkingPort, authorshipPort] = DirectPort.pair();
const worker = startOfflineNetworkingWorker(networkingPort);
const authorship = createAuthorshipNetworkingComms(authorshipPort);
authorship.setOnReceivedTickets(async () => true);

// Connect blocks received through offline networking to the importer.
const importedBlocks: BlockView[] = [];
worker.network.setOnBlocks(async (blocks) => {
  importedBlocks.push(...blocks);
});

const block = reencodeAsView(Block.Codec, emptyBlock(), tinyChainSpec);
await worker.offline.submitBlock(block);

// Outgoing online-network announcements are observable programmatically.
let announcedHeader: unknown = null;
worker.offline.announcedHeaders.once((header) => {
  announcedHeader = header;
});
const header = WithHash.new(Bytes.zero(HASH_SIZE).asOpaque<HeaderHash>(), block.header.view());
await worker.network.sendNewHeader(header);

const acceptedWithAuthorship = await worker.offline.submitTickets(tryAsEpoch(0), []);

await worker.finish();
authorship.destroy();
```
<!-- /example-code:networking-offline -->

`submitBlock` and `submitBlocks` resolve once the standard networking protocol
has delivered the blocks; importer acceptance remains intentionally separate.
`submitTickets` returns the connected authorship module's validation decision.
The announcement events expose headers and ticket messages that online
networking would distribute to peers. Calling `finish()` is idempotent, and
submission methods reject after shutdown.

The concrete `@typeberry/node` package deliberately does not compose this
controller yet. A future node integration should expose an RPC or equivalent
control surface so external callers can submit offline network traffic.

## Examples

All examples below are extracted from actual test files in `examples/` directory, ensuring they compile and work correctly.

### Basic Import

<!-- example-code:basic-import -->
```typescript
import { Decoder } from "@typeberry/lib/codec";
import { InMemoryState } from "@typeberry/lib/state";
import { BytesBlob } from "@typeberry/lib/bytes";
import { Block, tryAsServiceId } from "@typeberry/lib/block";

// Import from @typeberry/lib using subpath imports
const config = await import("@typeberry/lib/config");

// create empty in-memory state representation
const state = InMemoryState.empty(config.tinyChainSpec);
assert.equal(state.entropy.length, 4);
assert.equal(state.getService(tryAsServiceId(0)), null);

// attempt to decode block from an empty blob
assert.throws(() => {
  Decoder.decodeObject(Block.Codec, BytesBlob.empty());
});
```
<!-- /example-code:basic-import -->

### Working with Numbers

<!-- example-code:numbers -->
```typescript
import { isU8, tryAsU32, tryAsU8 } from "@typeberry/lib/numbers";

// Create typed numbers
const smallNumber = tryAsU8(42);
const largeNumber = tryAsU32(1000000);

// Type checking
assert.ok(isU8(42));
assert.strictEqual(smallNumber, 42);
assert.strictEqual(largeNumber, 1000000);
```
<!-- /example-code:numbers -->

### Hashing with Blake2b

<!-- example-code:hash-blake2b -->
```typescript
```
