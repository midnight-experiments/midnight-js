# midnight-js for UmbraDB

The official [midnight-js](https://github.com/midnightntwrk/midnight-js) 6.0.0 with one change: a finalized-transaction
record may leave out its transaction (`tx`). [UmbraDB](https://github.com/midnightntwrk/umbradb) keeps no transaction
bytes, so its provider has none to give. This repository holds the source and releases the two changed packages, nothing
else.

It follows the midnight-js version of Midnight's
[support matrix](https://docs.midnight.network/relnotes/support-matrix). That is 6.0.0, for contracts compiled with
Compact 0.37.0.

## Install

In `package.json`, with npm:

```json
"dependencies": {
  "@midnightntwrk/midnight-js-contracts": "https://github.com/midnight-experiments/midnight-js/releases/download/v6.0.0-umbradb.1/midnightntwrk-midnight-js-contracts-6.0.0-umbradb.1.tgz",
  "@midnightntwrk/midnight-js-types": "https://github.com/midnight-experiments/midnight-js/releases/download/v6.0.0-umbradb.1/midnightntwrk-midnight-js-types-6.0.0-umbradb.1.tgz"
}
```

- **List both.** The other midnight-js packages come from npm at 6.0.0, unchanged. They then share these copies, because
  npm reads the version `6.0.0+umbradb.1` as 6.0.0.
- **No code changes.** The package names and imports are the official ones.
- **To read a chain from UmbraDB**, add the
  [UmbraDB provider](https://github.com/midnight-experiments/umbra-midnight-js-dapp/blob/main/docs/provider.md). That
  example is on 5.0.1: change the scope of its midnight-js imports from `@midnight-ntwrk` to `@midnightntwrk`.
- **Still on midnight-js 5.0.1?** Use
  [release v5.0.1-umbradb.1](https://github.com/midnight-experiments/midnight-js/releases/tag/v5.0.1-umbradb.1).

## What differs from the official 6.0.0

| Package | Change |
|---|---|
| `midnight-js-types` | `tx` is optional in the v8 and v9 finalized-transaction records |
| `midnight-js-contracts` | Accepts a record without `tx`. A `tx` that is present is checked as before |

The source of each version is one commit, `chore: import midnight-js <version>`: all files of the official tag, without
its `.github` and without the proving keys that it keeps in Git LFS. The commits after it are the changes of this
repository.

## Move to the next version

When the support matrix lists another midnight-js:

1. **Source:** replace all files with those of the new official tag, except `.github` and the files that are Git LFS
   pointers (`git grep -l git-lfs.github.com/spec <tag>`). Compare with `git diff --stat <tag>`: only those may differ.
2. **`tx`:** carry over the commit `feat: let a finalized-transaction record leave out its transaction`.
3. **Release files:** set `version` in both packages to `<version>+umbradb.1`, and the version in this file.

If the official packages accept a record without `tx` by then, use them. This repository is no longer needed.

## Release

1. Raise `version` in `packages/types/package.json` and `packages/contracts/package.json`, for example to
   `6.0.0+umbradb.2`, and the links above. Merge it into `main`.
2. Push the tag, with `-` in place of `+`:

   ```bash
   git tag v6.0.0-umbradb.2 && git push origin v6.0.0-umbradb.2
   ```

GitHub then tests, builds and publishes both files. Never replace a published file: projects check its hash.
