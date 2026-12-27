---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/bin/lib/scripts/build-lib.ts#L212-L329
title: bin/lib/scripts/build-lib.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 2
chunk_total: 5
content_sha: f2a73656f233e7193f5114f418e2a0e8b842802929f5807b8316c315c3a67dcb
language: typescript
---
`bin/lib/scripts/build-lib.ts` (lines 212–329)

```typescript
export function rewriteImportsContent(
  input: string,
  packageMap: Record<string, string>,
): { content: string; modified: boolean } {
  let content = input;
  let modified = false;

  const replaceSpecifiers = (regex: RegExp) => {
    content = content.replace(regex, (match, prefix, importPath, suffix) => {
      if (typeof importPath !== "string") {
        return match;
      }
      const rewritten = rewriteImportPath(importPath, packageMap);
      if (rewritten === null) {
        return match;
      }
      modified = true;
      return `${prefix}${rewritten}${suffix}`;
    });
  };

  // Match: import ... from "..."; and export ... from "...";
  replaceSpecifiers(/((?:import|export)\s+(?:[\s\S]*?)\s+from\s+["'])([^"']+)(["'])/g);
  // Match: import("...") in TypeScript type queries and dynamic imports
  replaceSpecifiers(/(\bimport\s*\(\s*["'])([^"']+)(["']\s*\))/g);

  return { content, modified };
}

function rewriteImports(filePath: string, packageMap: Record<string, string>): void {
  const input = fs.readFileSync(filePath, "utf-8");
  const { content, modified } = rewriteImportsContent(input, packageMap);

  if (modified) {
    fs.writeFileSync(filePath, content);
    console.log(`✓ Rewrote imports in ${path.relative(DIST_DIR, filePath)}`);
  }
}

/**
 * Recursively process all JS and DTS files in a directory
 *
 * Walks the directory tree and rewrites imports in all .js and .d.ts files.
 *
 * @param dir - Directory to process
 * @param packageMap - Map of package names to their workspace paths
 */
function processDirectory(dir: string, packageMap: Record<string, string>): void {
  const entries = fs.readdirSync(dir, { withFileTypes: true });

  for (const entry of entries) {
    const fullPath = path.join(dir, entry.name);

    if (entry.isDirectory()) {
      processDirectory(fullPath, packageMap);
    } else if (entry.isFile() && (entry.name.endsWith(".js") || entry.name.endsWith(".d.ts"))) {
      rewriteImports(fullPath, packageMap);
    }
  }
}

/**
 * Build the "imports" field for package.json
 *
 * Creates mappings from #<package-name>/* to the actual package locations in dist/lib/.
 * Each package gets two entries:
 * - Direct import: "#@typeberry/bytes" → "./packages/core/bytes/index.js"
 * - Subpath import: "#@typeberry/bytes/*" → "./packages/core/bytes/*"
 *
 * @param packageMap - Map of package names to their workspace paths
 * @returns The imports field object for package.json
 *
 * @example
 * {
 *   "#@typeberry/bytes": "./packages/core/bytes/index.js",
 *   "#@typeberry/bytes/*": "./packages/core/bytes/*",
 *   "#@typeberry/codec": "./packages/core/codec/index.js",
 *   "#@typeberry/codec/*": "./packages/core/codec/*"
 * }
 */
function buildImportsField(packageMap: Record<string, string>): Record<string, string> {
  const imports: Record<string, string> = {};

  for (const [packageName, packagePath] of Object.entries(packageMap)) {
    // Prepend # to package name
    const internalName = `#${packageName}`;

    // Direct import (e.g., import from "#@typeberry/bytes")
    imports[internalName] = `./${packagePath}/index.js`;

    // Subpath imports (e.g., import from "#@typeberry/bytes/something.js")
    imports[`${internalName}/*`] = `./${packagePath}/*`;
  }

  return imports;
}

/**
 * Create and fix the package.json at dist/lib
 *
 * Transforms the source package.json from bin/lib/ into a distribution-ready format:
 * - Updates entry points to use ./bin/lib/ prefix
 * - Adds TypeScript type declarations to exports
 * - Removes workspace dependencies
 * - Adds "imports" field to resolve #<package-name>/* references
 *
 * The resulting package.json uses the "exports" format with separate
 * type and default exports for each module, and an "imports" field for
 * internal package resolution.
 *
 * @param packageMap - Map of package names to their workspace paths
 *
 * @example
 * // Input exports (from bin/lib/package.json):
 * {
 *   "./bytes": "./exports/bytes.js"
 * }
 *
```
