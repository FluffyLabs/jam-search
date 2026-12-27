---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/utils/test.ts#L109-L246
title: packages/core/utils/test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 1
chunk_total: 3
content_sha: 6fec2fd19d4a6c316cfe1889342361e68b9357746b7c442e29c88aca14a444c6
language: typescript
---
`packages/core/utils/test.ts` (lines 109–246)

```typescript
        throw new Error(`Invalid array length: ${actual.length} !== ${expected.length} ${ctx.join(".")}`);
      }
    }, ctx);

    const len = Math.max(actual.length, expected.length);
    for (let i = 0; i < len; i++) {
      deepEqual(actual[i], expected[i], { context: ctx.concat([`[${i}]`]), errorsCollector: errors, ignore });
    }
    return errors.exitOrThrow();
  }

  // special casing for maps
  if (actual instanceof Map && expected instanceof Map) {
    const toArray = (input: Map<unknown, unknown>): Array<{ key: unknown; value: unknown }> => {
      return Array.from(input.entries())
        .map(([key, value]) => ({ key, value }))
        .sort((a, b) => {
          const aKey = `${a.key}`;
          const bKey = `${b.key}`;

          if (aKey < bKey) {
            return -1;
          }
          if (bKey < aKey) {
            return 1;
          }
          return 0;
        });
    };

    deepEqual(toArray(actual), toArray(expected), {
      context: ctx.concat(["[map]"]),
      errorsCollector: errors,
      ignore,
    });
    return errors.exitOrThrow();
  }

  if (typeof actual === "object" && typeof expected === "object") {
    const actualKeys = Object.keys(actual) as (keyof T)[];
    const expectedKeys = Object.keys(expected) as (keyof T)[];
    actualKeys.sort();
    expectedKeys.sort();

    const allKeys = getAllKeysSorted<T>(actualKeys, expectedKeys);
    for (const key of allKeys) {
      deepEqual(actual[key], expected[key], { context: ctx.concat([String(key)]), errorsCollector: errors, ignore });
    }

    deepEqual(actualKeys, expectedKeys, { context: ctx.concat(["[keys]"]), errorsCollector: errors, ignore });
    return errors.exitOrThrow();
  }

  errors.tryAndCatch(() => {
    // fallback
    strictEqual(actual, expected);
  }, ctx);

  return errors.exitOrThrow();
}

function strictEqual(actual: unknown, expected: unknown, message?: Error): void {
  if (!Object.is(actual, expected)) {
    throw message ?? new Error(`Expected ${inspect(actual)} to strictly equal ${inspect(expected)}`);
  }
}

function getAllKeysSorted<T>(a: (keyof T)[], b: (keyof T)[]): (keyof T)[] {
  const all = new Set(a.concat(b));
  return Array.from(all).sort();
}

/** Attempt to invoke assertions and catch any errors. */
export class ErrorsCollector {
  readonly errors: { context: string[]; e: unknown }[] = [];
  private nested = 0;

  /** We are going into a nested context, so calling `exitOrThrow` will not throw. */
  enter() {
    this.nested += 1;
  }

  /** Execute the closure and catch any errors that may occur. */
  tryAndCatch(cb: () => void, context: string[]) {
    try {
      cb();
    } catch (e) {
      this.errors.push({ context, e });
    }
  }

  /** Exit the previously entered nested context or throw collected errors if we are in top-level context. */
  exitOrThrow() {
    this.nested -= 1;

    // don't throw any errors if we are just collecting errors from a nested context.
    if (this.nested > 0) {
      return this;
    }

    if (this.errors.length === 0) {
      return this;
    }

    const addContext = (e: unknown, context: string[]) => {
      const preamble = `❌  DATA MISMATCH @ ${context.join(".")}\n`;
      if (e instanceof Error) {
        if (context.length > 0) {
          e.stack = `${preamble}${e.stack}`;
        }
        return e;
      }
      return new Error(`${preamble}${e}`);
    };

    if (this.errors.length === 1) {
      const { context, e } = this.errors[0];
      throw addContext(e, context);
    }

    const noOfErrors = this.errors.length;
    const stack = this.errors
      .map(({ context, e }) => addContext(e, context))
      .map((e, idx) => `===== ${idx + 1}/${noOfErrors} =====\n ${idx !== 0 ? trimStack(e.stack) : e.stack}`)
      .join("\n");

    const e = new Error();
    e.stack = stack;
    throw e;
  }
}

function trimStack(stack = "") {
  const firstAt = /([\s\S]+?)\s+at /;
  const res = stack.match(firstAt);
  if (res !== null) {
    return res[1];
  }
```
