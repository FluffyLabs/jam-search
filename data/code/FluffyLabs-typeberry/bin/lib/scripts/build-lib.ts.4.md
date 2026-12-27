---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/bin/lib/scripts/build-lib.ts#L435-L488
title: bin/lib/scripts/build-lib.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 4
chunk_total: 5
content_sha: aa45980a81de115fd9279bf2ce41d611f5319b099c931b2d4f4d015217254e0b
language: typescript
---
`bin/lib/scripts/build-lib.ts` (lines 435–488)

```typescript
  const npmignoreDest = path.join(DIST_DIR, ".npmignore");
  if (fs.existsSync(npmignoreSrc)) {
    fs.copyFileSync(npmignoreSrc, npmignoreDest);
    console.log(`✓ Copied ${path.relative(ROOT_DIR, npmignoreDest)}`);
  }
}

// ============================================================================
// Main Execution
// ============================================================================
//
// This script runs after TypeScript compilation (tsc) to post-process the
// output and create a distributable package.
//
// Prerequisites:
// - TypeScript must have already compiled the project to dist/lib/
// - The workspace must be properly configured in the root package.json
//
// Process:
// 1. Discover all workspace packages by reading package.json files
// 2. Rewrite all workspace package imports to #<package-name>/* in .js and .d.ts files
// 3. Create a distribution package.json with "imports" field for resolution
// 4. Copy README.md and .npmignore for npm publishing

function main(): void {
  console.log("Building package map from workspace configuration...");
  const packageMap = buildPackageMap();
  console.log(`Found ${Object.keys(packageMap).length} packages in workspace`);

  console.log("\nRewriting workspace imports to internal imports...");
  console.log(`Processing: ${DIST_DIR}`);

  if (!fs.existsSync(DIST_DIR)) {
    // biome-ignore lint/suspicious/noConsole: Build script requires console output
    console.error(`Error: Directory not found: ${DIST_DIR}`);
    // biome-ignore lint/suspicious/noConsole: Build script requires console output
    console.error("Please run TypeScript compilation (tsc) first.");
    process.exit(1);
  }

  processDirectory(DIST_DIR, packageMap);

  console.log("\nCreating distribution package.json with imports field...");
  createDistPackageJson(packageMap);

  console.log("\nCopying distribution files...");
  copyDistributionFiles();

  console.log("\n✓ Build complete!");
}

if (process.argv[1] !== undefined && path.resolve(process.argv[1]) === __filename) {
  main();
}
```
