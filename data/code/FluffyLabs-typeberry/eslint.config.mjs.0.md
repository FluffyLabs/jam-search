---
type: page
content_kind: code
url: 'https://github.com/FluffyLabs/typeberry/blob/main/eslint.config.mjs#L1-L35'
title: eslint.config.mjs
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 627f8c5b3ca478c48a54351b0fc2582038f4dc6c6d699c50e967b97377ede9af
language: javascript
---
`eslint.config.mjs` (lines 1–35)

```javascript
// @ts-check

import { defineConfig } from "eslint/config";
import { importX } from "eslint-plugin-import-x";
import tseslint from "typescript-eslint";

export default defineConfig(
  tseslint.configs.base,
  { plugins: { "import-x": importX } },
  {
    ignores: [".context/**", "dist/**", "docs/**", "packages/misc/builder/pkg.ts", "./web/docs/**"],
  },
  {
    files: ["**/*.ts"],
    languageOptions: {
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      "no-unused-expressions": ["error", { allowTaggedTemplates: true }],
      "import-x/no-extraneous-dependencies": "error",
      "@typescript-eslint/strict-boolean-expressions": [
        "error",
        {
          allowNullableObject: false,
          allowNullableNumber: false,
          allowString: false,
        },
      ],
      "import-x/no-relative-packages": "error",
    },
  },
);
```
