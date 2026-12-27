---
type: page
content_kind: code
url: 'https://github.com/FluffyLabs/typeberry/blob/main/bin/lib/README.md#L349-L386'
title: bin/lib/README.md
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 3
chunk_total: 4
content_sha: ca9f75443064920a531db54e86dfe883ac0d59d20931039c63ebc2c5d331017a
language: markdown
---
`bin/lib/README.md` (lines 349–386)

```markdown
const programHex = "0x0000210408010409010503000277ff07070c528a08980852a905f3528704080409111300499352d500";
const program = BytesBlob.parseBlob(programHex);

const pvm = Interpreter.new();
pvm.resetGeneric(program.raw, 0, tryAsGas(1000));
pvm.runProgram();

// Access register values after execution
const reg0 = pvm.registers.getU64(0);

// Registers contain BigInt values
assert.strictEqual(typeof reg0, "bigint");
```
<!-- /example-code:pvm-registers -->

### PVM Interpreter - Gas Tracking

<!-- example-code:pvm-gas -->
```typescript
import { Interpreter } from "@typeberry/lib/pvm-interpreter";
import { tryAsGas } from "@typeberry/lib/pvm-interface";
import { BytesBlob } from "@typeberry/lib/bytes";

const programHex = "0x0000210408010409010503000277ff07070c528a08980852a905f3528704080409111300499352d500";
const program = BytesBlob.parseBlob(programHex);

const initialGas = tryAsGas(1000);
const pvm = new Interpreter();
pvm.resetGeneric(program.raw, 0, initialGas);
pvm.runProgram();

// Check remaining gas after execution
const remainingGas = pvm.gas.get();

// Gas should have been consumed
assert.ok(remainingGas < initialGas);
```
<!-- /example-code:pvm-gas -->
```
