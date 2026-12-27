---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/index.test.ts#L382-L427
title: packages/jam/networking-offline/index.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 4
chunk_total: 5
content_sha: fb773b4612036ee4616e2123568ca1683c77552024dcf7f0c172a541e32a7f1e
language: typescript
---
`packages/jam/networking-offline/index.test.ts` (lines 382–427)

```typescript
        const pkgName = `${parts[0]}/${parts[1]}`;
        const subpath = parts.slice(2).join("/");
        const pkgDir = fs.realpathSync(path.join(repoRoot, "node_modules", pkgName));
        if (subpath.length === 0) {
          const pkgJson: unknown = JSON.parse(fs.readFileSync(path.join(pkgDir, "package.json"), "utf8"));
          const mainField: unknown =
            typeof pkgJson === "object" && pkgJson !== null ? Reflect.get(pkgJson, "main") : undefined;
          const mainFile = typeof mainField === "string" ? mainField : "index.ts";
          return path.join(pkgDir, mainFile);
        }
        const target = path.join(pkgDir, subpath.replace(/\.js$/, ".ts"));
        if (fs.existsSync(target) && fs.statSync(target).isFile()) {
          return target;
        }
      }

      return null;
    };

    const walk = (filePath: string) => {
      const canonical = fs.realpathSync(filePath);
      if (visited.has(canonical)) {
        return;
      }
      visited.add(canonical);

      for (const specifier of extractRuntimeSpecifiers(canonical)) {
        if (specifier.startsWith("node:") || nodeBuiltins.has(specifier) || forbiddenPackages.has(specifier)) {
          violations.push(`${path.relative(repoRoot, canonical)} -> ${specifier}`);
          continue;
        }
        const resolved = resolveWorkspaceFile(canonical, specifier);
        if (resolved !== null) {
          walk(resolved);
        }
      }
    };

    for (const entry of entryFiles) {
      walk(entry);
    }

    assert.ok(visited.size > 10, `Expected full runtime graph traversal, visited only ${visited.size} files`);
    assert.deepStrictEqual(violations, []);
  });
});
```
