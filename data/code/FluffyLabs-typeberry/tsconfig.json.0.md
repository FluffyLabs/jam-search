---
type: page
content_kind: code
url: 'https://github.com/FluffyLabs/typeberry/blob/main/tsconfig.json#L1-L16'
title: tsconfig.json
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: a55dcad1695e780e143b90a7aa05b9f477dc6a5719cc504b48563add6b30dcea
language: json
---
`tsconfig.json` (lines 1–16)

```json
{
  "compilerOptions": {
    "rootDir": ".",
    "strict": true,
    "module": "NodeNext",
    "moduleResolution": "nodenext",
    "target": "es2023",
    "outDir": "dist/",
    "noEmit": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "resolveJsonModule": true
  },
  "extends": "@tsconfig/node26/tsconfig.json",
  "exclude": ["dist", "node_modules"]
}
```
