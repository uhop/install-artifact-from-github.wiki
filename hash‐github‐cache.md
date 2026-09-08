`hash-github-cache` _(since 1.7.0)_ records the SHA-256 of each published binary artifact into your addon's `package.json`, so [install-from-cache](install‐from‐cache) can verify that a downloaded binary is exactly the one you published. It is the release-side companion to [save-to-github-cache](save‐to‐github‐cache) &mdash; it hashes the very assets that utility uploaded. See [Verifying artifacts](Verifying-artifacts) for the concept and the threat it addresses.

Like the other two utilities it has no dependencies (`node:crypto` does the hashing).

# How to use

Add a single `prepublishOnly` hook to your addon's `package.json`:

```json
{
  "scripts": {
    "prepublishOnly": "hash-github-cache --write"
  }
}
```

Now a plain `npm publish` &mdash; run after the release's binaries have been built and uploaded &mdash; hashes the release assets, stamps an `artifactHashes` map into `package.json`, and packs the updated file. Because the write happens on **every** publish, the bag can never go stale; if the release is missing or incomplete for the version being published, the command fails and aborts the publish rather than shipping a partial bag.

The stamped `package.json` is left in your working tree &mdash; commit it after the release. That commit lands one past the version tag, so the tag itself never carries its own bag; see [The tag lags the bag](Verifying-artifacts#the-tag-lags-the-bag) for what that means for git installs and for keeping the tag honest.

## An explicit alternative

If you would rather not have `package.json` machine-edited during `npm publish`, generate and publish in two steps and keep the hook as a guard:

```json
{
  "scripts": {
    "release": "hash-github-cache --write && npm publish",
    "prepublishOnly": "hash-github-cache --check"
  }
}
```

`npm run release` writes the bag, then publishes; `--check` fails a bare `npm publish` whose bag is stale, missing, or wrong.

## Monitoring after publish

The same `--check` mode doubles as a tamper monitor. Run it any time against the live release:

```bash
hash-github-cache --check --from-release 1.2.3
```

It re-hashes the release's assets and fails if any of them no longer matches the hash bag your published package recorded &mdash; i.e. if an asset was swapped after publish.

# What it produces

For each artifact it recovers the slot from the file name (`${prefix}${platform}-${arch}-${abiSlot}${suffix}`, minus any `.br` / `.gz`), decompresses it, and records `sha256:<hex>` of the resulting binary. One entry per slot &mdash; all compression formats of a slot decode to the same bytes. The result is written to `package.json` as:

```json
{
  "artifactHashes": {
    "darwin-arm64-137": "sha256:fe4fe40a...",
    "linux-x64-137": "sha256:9e68bb76..."
  }
}
```

# Command-line parameters

Exactly one of `--write` / `--check` is required.

- `--write` &mdash; compute the bag and write (or refresh) `artifactHashes` in `package.json`.
- `--check` &mdash; compute the bag and compare it to `package.json`. Exits non-zero with a per-slot diff (`missing:` / `mismatch:` / `stale:`) if it differs; useful as a publish guard, in CI, and as a post-publish monitor.
- `--from-release [tag]` &mdash; hash the assets attached to a GitHub release. This is the **default source**. The tag defaults to the `package.json` `version`; pass a value to override. The repository is read from the `package.json` `github` / `repository.url` field, or from `GITHUB_REPOSITORY`.
- `--from dir` &mdash; hash slot-named artifacts in a local directory instead of a release (for single-host builds or network-free CI).
- `--prefix prefix` / `--suffix suffix` &mdash; artifact name decoration. Must match the [install](install‐from‐cache) and [save](save‐to‐github‐cache) sides.
- `--package path` &mdash; the `package.json` to read and stamp. Default: `./package.json`.

# Environment variables

- `GITHUB_API_URL` &mdash; base URL of the GitHub REST API for `--from-release`. Any path it carries is preserved, so GitHub Enterprise's `https://your.instance/api/v3` works as-is (GitHub Actions sets this for you on every instance). When it is unset, the default follows the addon's own `repository.url`: `https://api.github.com` for `github.com`, `https://api.<subdomain>.ghe.com` for a GitHub Enterprise Cloud host with data residency (`<subdomain>.ghe.com`), and `<host>/api/v3` for any other host (GitHub Enterprise Server) &mdash; so a local `--from-release` run against an enterprise-hosted addon reaches the right API without configuration.
- `GITHUB_TOKEN` / `PERSONAL_TOKEN` &mdash; used to read a **private** repository's release. Public repositories need no token. Authorization is dropped when a download follows a redirect to the asset CDN, so a token is never sent to a third-party host.

# Example

A realistic setup lives in [uhop/node-re2](https://github.com/uhop/node-re2):

- [package.json](https://github.com/uhop/node-re2/blob/master/package.json) wires the `prepublishOnly` hook and carries the `artifactHashes` bag.
- [build.yml](https://github.com/uhop/node-re2/blob/master/.github/workflows/build.yml) builds and uploads the per-platform binaries the bag is computed from.
