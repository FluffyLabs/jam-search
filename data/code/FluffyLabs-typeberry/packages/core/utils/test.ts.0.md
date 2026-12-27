---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/utils/test.ts#L1-L114
title: packages/core/utils/test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 3
content_sha: 4a201ef90ba55075ff7145f59ceda17d7c6989fd0436124f1f036929ae154ddf
language: typescript
---
`packages/core/utils/test.ts` (lines 1–114)

```typescript
/**
 * Utilities for tests.
 */
import { inspect } from "./debug.js";
import type { Result } from "./result.js";

/**
 * If some object has this property set, it can override how it's being compared
 * using [`deepEqual`].
 * The value under that symbol should be a function to be invoked by `deepEqual`.
 * Returned values will then be further compared recursively.
 */
export const TEST_COMPARE_USING: unique symbol = Symbol("compare using");

function callCompareFunction(object: unknown) {
  if (object !== null && typeof object === "object" && TEST_COMPARE_USING in object) {
    if (typeof object[TEST_COMPARE_USING] !== "function") {
      throw new Error(`${String(TEST_COMPARE_USING)} of ${object} is not a function!`);
    }
    return object[TEST_COMPARE_USING]();
  }

  return object;
}

/** Equality comparison options. */
export type DeepEqualOptions = {
  /** Initial context, i.e. name of the variable we are comparing. */
  context?: string | string[];
  /** A list of ignored paths (for instance `result.details`). */
  ignore?: string[];
  /**
   * Optional shared errors collector.
   * It can be used to run multiple assertions instead of failing on the first one.
   */
  errorsCollector?: ErrorsCollector;
};

/** Deeply compare `actual` and `expected` values. */
export function deepEqual<T>(
  actual: T | undefined,
  expected: T | undefined,
  { context = [], errorsCollector, ignore = [] }: DeepEqualOptions = {},
) {
  const ctx = Array.isArray(context) ? context : [context];
  const errors = errorsCollector ?? new ErrorsCollector();

  // ignore a field if it's on ignore list.
  if (ignore.includes(ctx.join("."))) {
    return;
  }

  errors.enter();

  if (actual === null || expected === null || actual === undefined || expected === undefined) {
    errors.tryAndCatch(() => {
      const actualDisp = actual === null || actual === undefined ? actual : `${inspect(actual)}`;
      const expectedDisp = expected === null || expected === undefined ? expected : `${inspect(expected)}`;
      strictEqual(actualDisp, expectedDisp);
    }, ctx);
    return errors.exitOrThrow();
  }

  // special casing for customized comparison
  if (
    (typeof actual === "object" && TEST_COMPARE_USING in actual) ||
    (typeof expected === "object" && TEST_COMPARE_USING in expected)
  ) {
    deepEqual(callCompareFunction(actual), callCompareFunction(expected), {
      context: ctx,
      errorsCollector: errors,
      ignore,
    });
    return errors.exitOrThrow();
  }

  if (isResult(actual) && isResult(expected)) {
    if (actual.isOk && !expected.isOk) {
      errors.tryAndCatch(() => {
        throw new Error(`Got OK, expected ERROR: ${expected.error}: ${expected.details}`);
      }, ctx);
    }

    if (!actual.isOk && expected.isOk) {
      errors.tryAndCatch(() => {
        throw new Error(`Expected OK, Got ERROR: ${actual.error}: ${actual.details}`);
      }, ctx);
    }

    if (actual.isOk && expected.isOk) {
      deepEqual(actual.ok, expected.ok, { context: ctx.concat(["ok"]), errorsCollector: errors, ignore });
    }

    if (actual.isError && expected.isError) {
      deepEqual(actual.error, expected.error, { context: ctx.concat(["error"]), errorsCollector: errors, ignore });
      deepEqual(actual.details(), expected.details(), {
        context: ctx.concat(["details"]),
        errorsCollector: errors,
        // display details when error does not match
        ignore: actual.error === expected.error ? ignore : [],
      });
    }
    return errors.exitOrThrow();
  }

  if (Array.isArray(actual) && Array.isArray(expected)) {
    errors.tryAndCatch(() => {
      if (actual.length !== expected.length) {
        throw new Error(`Invalid array length: ${actual.length} !== ${expected.length} ${ctx.join(".")}`);
      }
    }, ctx);

    const len = Math.max(actual.length, expected.length);
    for (let i = 0; i < len; i++) {
```
