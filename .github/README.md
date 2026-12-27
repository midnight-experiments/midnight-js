# midnight-js for UmbraDB

The official [midnight-js](https://github.com/midnightntwrk/midnight-js) 5.0.1 with one change: a finalized-transaction
record may leave out its transaction (`tx`). [UmbraDB](https://github.com/midnightntwrk/umbradb) keeps no transaction
bytes, so its provider has none to give. This repository holds the source and releases the two changed packages, nothing
else.

## Install

In `package.json`, with npm:

```json
"dependencies": {
  "@midnight-ntwrk/midnight-js-contracts": "https://github.com/midnight-experiments/midnight-js/releases/download/v5.0.1-umbradb.1/midnight-ntwrk-midnight-js-contracts-5.0.1-umbradb.1.tgz",
  "@midnight-ntwrk/midnight-js-types": "https://github.com/midnight-experiments/midnight-js/releases/download/v5.0.1-umbradb.1/midnight-ntwrk-midnight-js-types-5.0.1-umbradb.1.tgz"
}
```

- **List both.** The other midnight-js packages come from npm at 5.0.1, unchanged. They then share this copy of
  `midnight-js-types`, because npm reads its version, `5.0.1+umbradb.1`, as 5.0.1.
- **No code changes.** The package names and imports are the official ones.
- **To read a chain from UmbraDB**, add the
  [UmbraDB provider](https://github.com/midnight-experiments/umbra-midnight-js-dapp/blob/main/docs/provider.md).

## What differs from the official 5.0.1

| Package | Change |
|---|---|
| `midnight-js-types` | `tx` is optional in the v8 and v9 finalized-transaction records |
| `midnight-js-contracts` | Accepts a record without `tx`. A `tx` that is present is checked as before |

The first commit is the official source at tag `v5.0.1`, without its CI, docs and end-to-end projects. Every later commit
is a change of this repository.

## Release

1. Raise `version` in `packages/types/package.json` and `packages/contracts/package.json`, for example to
   `5.0.1+umbradb.2`, and the links above. Merge it into `main`.
2. Push the tag, with `-` in place of `+`:

   ```bash
   git tag v5.0.1-umbradb.2 && git push origin v5.0.1-umbradb.2
   ```

GitHub then tests, builds and publishes both files. Never replace a published file: projects check its hash.
