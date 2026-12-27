---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/json-parser/types.ts#L1-L41
title: packages/core/json-parser/types.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: ab3fd2c875b613fc23b73c10338553f346767c621414224abf7d60343416e636
language: typescript
---
`packages/core/json-parser/types.ts` (lines 1–41)

```typescript
/** A type that can be read from a JSON-parsed object. */
export type FromJson<T> = T extends (infer U)[] | readonly (infer U)[]
  ? ["array", FromJson<U> | Parser<unknown, U[]>]
  : // parse a string from JSON into expected type
      | FromJsonWithParser<string, T>
      // parse a number from JSON into expected type
      | FromJsonWithParser<number, T>
      // manually parse a nested object
      | FromJsonWithParser<unknown, T>
      | FromJsonPrimitive<T>
      | FromJsonOptional<T>;

/** Parsing a JSON primitive value. */
export type FromJsonPrimitive<T> = T extends string
  ? "string"
  : T extends number
    ? "number"
    : T extends boolean
      ? "boolean"
      : T extends object
        ? ObjectFromJson<T>
        : T extends unknown
          ? "object"
          : never;

/** Conversion from some JSON type into the expected type. */
export type Parser<TFrom, TInto> = (inJson: TFrom, context?: string) => TInto;

/** Parsing a JSON value with given convesion. */
export type FromJsonWithParser<TFrom, TInto> = [FromJsonPrimitive<TFrom>, Parser<TFrom, TInto>];

/** A potentially optional JSON parameter (key/value undefined). */
export type FromJsonOptional<TInto> = ["optional", FromJson<TInto>];

/** A composite JSON object. */
export type ObjectFromJson<T> = {
  [K in keyof T]: FromJson<T[K]>;
};

/** Builder function that converts an object parsed from JSON into some expected type of object. */
export type Builder<TFrom, TInto> = (x: TFrom) => TInto;
```
