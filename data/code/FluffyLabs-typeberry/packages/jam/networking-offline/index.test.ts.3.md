---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/index.test.ts#L276-L385
title: packages/jam/networking-offline/index.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 3
chunk_total: 5
content_sha: 8d97c043b53eeaa0980f253e121be392bac9d117cc7e9347eda9b23394a8d7a1
language: typescript
---
`packages/jam/networking-offline/index.test.ts` (lines 276–385)

```typescript
    const authorshipTx = createAuthorshipNetworkingComms(authorshipPort);
    const offline = OfflineNetworking.start(internal, authorshipRx);

    let doneCount = 0;
    offline.announcedHeaders.onceDone(() => {
      doneCount++;
    });

    await network.sendFinish();
    await offline.finished;

    let lateHeaders = 0;
    let lateTickets = 0;
    let lateReplacements = 0;
    offline.announcedHeaders.on(() => {
      lateHeaders++;
    });
    offline.announcedTickets.on(() => {
      lateTickets++;
    });
    offline.ticketPoolReplacements.on(() => {
      lateReplacements++;
    });
    offline.announcedHeaders.onceDone(() => {
      doneCount++;
    });

    const block = reencodeAsView(Block.Codec, emptyBlock(), tinyChainSpec);
    const header = WithHash.new(Bytes.zero(HASH_SIZE).asOpaque<HeaderHash>(), block.header.view());
    const tickets = TicketsMessage.create({ epochIndex: tryAsEpoch(6), tickets: [] });

    await network.sendFinish();
    await network.sendNewHeader(header);
    await authorshipTx.sendTickets(tickets);
    await authorshipTx.sendReplaceTicketPool(tickets);

    assert.strictEqual(doneCount, 1);
    assert.strictEqual(lateHeaders, 0);
    assert.strictEqual(lateTickets, 0);
    assert.strictEqual(lateReplacements, 0);

    network.destroy();
    authorshipRx.destroy();
    authorshipTx.destroy();
  });

  it("keeps @typeberry/networking-offline and @typeberry/crypto/browser.js browser-safe", () => {
    const thisDir = path.dirname(fileURLToPath(import.meta.url));
    const repoRoot = path.resolve(thisDir, "../../..");
    const nodeBuiltins = new Set([...builtinModules, ...builtinModules.map((m) => `node:${m}`)]);
    const forbiddenPackages = new Set(["@typeberry/native", "@noble/ed25519"]);

    const entryFiles = [
      path.join(repoRoot, "packages/jam/networking-offline/index.ts"),
      path.join(repoRoot, "packages/core/crypto/browser.ts"),
    ];

    const visited = new Set<string>();
    const violations: string[] = [];

    const extractRuntimeSpecifiers = (filePath: string): string[] => {
      const source = fs
        .readFileSync(filePath, "utf8")
        .replace(/\/\*[\s\S]*?\*\//g, "")
        .replace(/\/\/[^\n]*/g, "");
      const specifiers: string[] = [];
      const stmtRegex = /(?:^|\n)\s*(import|export)\s+([\s\S]*?)\s+from\s+["']([^"']+)["']/g;
      for (const match of source.matchAll(stmtRegex)) {
        const clause = match[2].trim();
        const spec = match[3];
        if (clause.startsWith("type ") || clause.startsWith("type{")) {
          continue;
        }
        if (clause.startsWith("{") && clause.endsWith("}")) {
          const items = clause
            .slice(1, -1)
            .split(",")
            .map((s) => s.trim())
            .filter((s) => s.length > 0);
          if (items.length > 0 && items.every((item) => item.startsWith("type "))) {
            continue;
          }
        }
        specifiers.push(spec);
      }
      const sideEffectRegex = /(?:^|\n)\s*import\s+["']([^"']+)["']/g;
      for (const match of source.matchAll(sideEffectRegex)) {
        specifiers.push(match[1]);
      }
      return specifiers;
    };

    const resolveWorkspaceFile = (fromFile: string, specifier: string): string | null => {
      if (specifier.startsWith(".")) {
        const base = path.resolve(path.dirname(fromFile), specifier);
        const candidates = [base.replace(/\.js$/, ".ts"), base, path.join(base, "index.ts")];
        for (const candidate of candidates) {
          if (fs.existsSync(candidate) && fs.statSync(candidate).isFile()) {
            return candidate;
          }
        }
        return null;
      }

      if (specifier.startsWith("@typeberry/")) {
        const parts = specifier.split("/");
        const pkgName = `${parts[0]}/${parts[1]}`;
        const subpath = parts.slice(2).join("/");
        const pkgDir = fs.realpathSync(path.join(repoRoot, "node_modules", pkgName));
        if (subpath.length === 0) {
```
