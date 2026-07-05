# @unslopai/client
![NPM Version](https://img.shields.io/npm/v/%40unslopai%2Fclient)
![npm bundle size](https://img.shields.io/bundlephobia/min/%40unslopai%2Fclient)



Official JavaScript/TypeScript client for the [Unslop API](https://unslopai.com/docs/api). Send a draft, get it back without the AI smell.

Zero dependencies. Works in Node 18+, edge runtimes, and the browser.

## Install

```sh
npm install @unslopai/client
```

## Use

You need an API key from [unslopai.com/app/api](https://unslopai.com/app/api) (Pro plan).

```ts
import { Unslop } from "@unslopai/client";

const unslop = new Unslop({ apiKey: process.env.UNSLOP_API_KEY });

const result = await unslop.rewrite("Your draft goes here.");
console.log(result.output);
console.log(result.usage); // { used, quota, periodEndsAt }
```

Markdown drafts survive with markup untouched when `preserveMarkdown` is on (or set it once in your account settings):

```ts
await unslop.rewrite(draft, { preserveMarkdown: true });
```

Check your quota without spending anything:

```ts
const usage = await unslop.usage();
// { tier: "PRO", used: 42, quota: 600, periodEndsAt: "...", perInputCharCap: 20000 }
```

## Errors

Every non-2xx response throws an `UnslopError` with the API's stable `code`:

```ts
import { Unslop, UnslopError } from "@unslopai/client";

try {
  await unslop.rewrite(draft);
} catch (e) {
  if (e instanceof UnslopError && e.code === "quota_exhausted") {
    console.log("Resets at", e.details.period_ends_at);
  }
}
```

| Status | `code` |
| ------ | ------------------ |
| 400 | `invalid_request` |
| 401 | `invalid_key` |
| 402 | `quota_exhausted` |
| 403 | `plan_required`, `banned` |
| 413 | `input_too_long` |
| 429 | `rate_limited` |
| 500 | `engine_failed` (not charged, retry) |

Full reference: [unslopai.com/docs/api](https://unslopai.com/docs/api).
