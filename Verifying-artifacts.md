_(Since 1.7.0)_ [install-from-cache](install‐from‐cache) can verify that a downloaded binary is **byte-for-byte the one you published**, and rebuild from source if it is not. This closes the gap where a network-downloaded artifact is written and loaded with no integrity check. The feature is opt-in per addon, adds no dependency, and never weakens the fall-back-to-source guarantee.

# The problem it solves

A GitHub release asset is _mutable_: a maintainer (or anyone who compromises the account) can replace the binary attached to an already-published release without cutting a new version. Your addon's npm package, by contrast, is _immutable_: a published version can never change. So the trick is to record what the binary should be **inside the immutable npm package**, where an attacker who can swap the mutable release asset cannot also rewrite the expectation.

That record is a **hash bag**: an `artifactHashes` object in your addon's `package.json` mapping each platform slot to the SHA-256 of its binary.

```json
{
  "artifactHashes": {
    "linux-x64-137": "sha256:9e68bb76...",
    "darwin-arm64-137": "sha256:fe4fe40a..."
  }
}
```

At install time, `install-from-cache` downloads the binary, computes its SHA-256, and compares it to the bag entry for the running platform **before writing the file**. A swapped binary no longer matches the hash your immutable package recorded, so it is rejected and the install falls through to the `rebuild` script.

This needs no signing key, no transparency-log service, and no extra network request &mdash; the expectation ships with the package the user already downloaded from npm, and the check is a `node:crypto` SHA-256.

# Setting it up

The hashes are produced by [hash-github-cache](hash‐github‐cache), typically from a `prepublishOnly` hook so a plain `npm publish` stamps a fresh bag into the packed tarball:

```json
{
  "scripts": {
    "install": "install-from-cache --artifact build/Release/ABC.node",
    "save-to-github": "save-to-github-cache --artifact build/Release/ABC.node",
    "prepublishOnly": "hash-github-cache --write",
    "rebuild": "node-gyp rebuild"
  }
}
```

Your release order becomes: **tag &rarr; CI builds every platform &rarr; `save-to-github-cache` uploads the assets &rarr; `npm publish`** (which runs `hash-github-cache --write`, hashing the freshly-uploaded release and stamping the bag). Commit the stamped `package.json` afterward. See [Hash GitHub cache](hash‐github‐cache) for the utility's flags, the two-step alternative, and post-publish monitoring.

No change is needed on the `install-from-cache` side &mdash; verification switches on automatically for any addon whose `package.json` carries an `artifactHashes` bag.

# What gets checked, and what does not

- **Canonical GitHub source, hash matches** &rArr; the artifact is written and used.
- **Canonical GitHub source, hash mismatches, or the bag has no entry for this platform** &rArr; the artifact is rejected and the install builds from source. The check is _strict_: because a complete bag lists every binary you published, a downloaded binary that is **not** in the bag is treated as something that should not exist.
- **A custom mirror** (`--host` / `--host-var` / `DOWNLOAD_HOST`) **resolving away from your release location** &rArr; **not checked**. A curated mirror deliberately serves the deployer's _own_ build, whose bytes need not match your upstream hashes; the mirror is that deployer's trust root. See [Making a local mirror](Making-local-mirror).
- **A custom mirror resolving back onto your release location** &rArr; **checked**, exactly as if no override had been set. Setting `DOWNLOAD_HOST=https://github.com` to work around an environment that rewrites the host costs you nothing.
- **No `artifactHashes` in `package.json`** &rArr; nothing is checked; the installer behaves exactly as it did before (the feature is fully backward-compatible).

"Canonical GitHub source" means the download URL resolved to somewhere under `<host>/<owner>/<repo>/releases/download/` &mdash; your addon&rsquo;s own release location, taken from its `package.json`. The host comes from your `repository.url` when that is a full URL, so an addon hosted on a GitHub Enterprise instance is verified against its own instance; the `owner/repo` shorthand falls back to `https://github.com`. That is what you get when you set no mirror, and equally what a `--host` / `DOWNLOAD_HOST` mirror resolving back onto that prefix gets you, so such a mirror keeps its check. What switches the check off is the bytes coming from somewhere else &mdash; another host, or another path on `github.com` &mdash; not the override being present: the hashes attest to what the author published at that one location. The hash is computed over the **decompressed** binary, so a mirror that recompresses the same binary into a different wire format does not spuriously fail.

# The tag lags the bag

The release order above has a consequence worth knowing: **the version tag never carries its own release's hashes.** The bag is computed from assets that exist only after CI has built the tagged commit, and it is stamped at `npm publish` &mdash; so it reaches the immutable tarball, and reaches git only in the commit you make _afterward_, one commit past the tag. `package.json` at the tag holds whatever bag was there when you tagged: the previous release's, if nothing cleared it. (`hash-github-cache --check` at a tag can therefore never pass.)

That is not a hole in the verification model &mdash; the npm tarball is the artifact the hashes protect, and it is right; git was never the thing being verified. But it shapes two things:

- **A git install of a tag** (`npm install owner/addon#1.2.3`) downloads the release binary, fails the check against a bag that describes some other release, and **builds from source**. Fail-closed, as designed: slow but safe. The build works only when the repository itself holds all the sources. npm installs GitHub's source archive, which leaves out git submodules, so an addon that keeps its sources in submodules fails to build. Say in your README whether a git install works, so the `Integrity check failed` line does not read as tampering to the rare git installer. Under npm 12, a git install also needs the `--allow-git=root` option and an approval of the addon's install script.
- **Keep the tag honest.** In the commit that bumps the version, reset the bag to an empty object rather than leaving the previous release's hashes in place: `npm pkg set artifactHashes='{}' --json`. An empty bag makes no false claim &mdash; a downloaded binary is still rejected (no entry for its slot), and `--check` reports `missing:` rather than `mismatch:`. Do **not** delete the key: an _absent_ bag switches verification off entirely (the last rule above), so a git install of that tag would use an unverified download.

The only way for the tag itself to carry the right bag is to reverse the order &mdash; build, hash, _then_ commit and tag &mdash; which puts CI in charge of a commit on your default branch. Whether that is worth its moving parts depends on whether anyone installs your addon from git. The utilities are indifferent to the order: `hash-github-cache --from <dir>` hashes local artifacts, and `--from-release <tag>` hashes any release you name.

# Opting out of downloads entirely

The strongest choice a consumer can make is to not download at all &mdash; build from source, trusting only npm plus the local toolchain. Set the environment variable when installing:

```bash
DOWNLOAD_FORCE_BUILD=1 npm install <addon>
```

`DOWNLOAD_FORCE_BUILD` (or the `--force-build` flag, which an addon author can wire into the `install` script; the variable name is overridable with `--force-build-var`) skips the prebuilt download completely and runs the `rebuild` script. Nothing is fetched, so there is nothing to verify.

# What it does not defend against

Integrity verification proves a download matches what you published; it cannot defend against a compromise of the _publish_ itself. If your npm account is compromised and a **new** malicious version is published, that version carries its own (malicious) bag &mdash; but that is a new, immutable, opt-in release, not a silent swap of an old one. Protect the publish path with npm two-factor authentication.
