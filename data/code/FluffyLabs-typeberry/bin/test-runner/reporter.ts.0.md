---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/bin/test-runner/reporter.ts#L1-L78
title: bin/test-runner/reporter.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 8fd2b93c241b4795ae0d86fc212c495b01e4c25460d66131d2b903f75bcf82cc
language: typescript
---
`bin/test-runner/reporter.ts` (lines 1–78)

```typescript
import type { WriteStream } from "node:fs";
import { Transform, type TransformCallback } from "node:stream";

export class Reporter extends Transform {
  public headerPrinted = false;
  public currentTest = "";
  public testPassed = 0;
  public testFailed = 0;

  static new(suiteName: string) {
    return new Reporter(suiteName);
  }

  private constructor(public readonly suiteName: string) {
    super({
      writableObjectMode: true,
    });
  }

  override _transform(event: TestEvent, _encoding: BufferEncoding, callback: TransformCallback): void {
    switch (event.type) {
      case "test:start":
        this.currentTest = event.data.name;
        if (!this.headerPrinted) {
          callback(
            null,
            `
<details>
<summary>View all</summary>

|  Name  |  Status  | |
|--------|----------|-|
`,
          );
          this.headerPrinted = true;
        } else {
          callback(null);
        }
        break;
      case "test:pass":
        this.testPassed += 1;
        callback(null, `| ${this.currentTest} | ✅ | | \n`);
        break;
      case "test:fail": {
        this.testFailed += 1;
        let errorMsg = "";
        const failureCause = event.data.details.error?.cause;
        if (failureCause instanceof Error) {
          errorMsg = failureCause.message;
        }
        callback(null, `| ${this.currentTest} | ❌ | \`\`\`${errorMsg.replace(/\n/g, " ")}\`\`\`|\n`);
        break;
      }
      default:
        callback(null);
    }
  }

  finalize(fileStream: WriteStream) {
    const status = this.testFailed === 0 ? "OK ✅" : "❌";
    fileStream.write(
      `</details>

### ${this.suiteName} test vectors ${this.testPassed}/${this.testPassed + this.testFailed} ${status}
      `,
    );
  }
}

type TestEvent = {
  type: string;
  data: {
    name: string;
    details: {
      error?: Error;
    };
  };
};
```
