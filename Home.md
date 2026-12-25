# install-artifact-from-github

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/install-artifact-from-github.svg
[npm-url]: https://npmjs.org/package/install-artifact-from-github
[node-ci-img]: https://github.com/uhop/install-artifact-from-github/actions/workflows/test.yml/badge.svg
[node-ci-url]: https://github.com/uhop/install-artifact-from-github/actions/workflows/test.yml

# About

A no-dependency micro helper for developers of binary addons for Node &mdash; three small one-file utilities integrated with [GitHub releases](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-releases):

- [save-to-github-cache](save‐to‐github‐cache) &mdash; uploads a built binary artifact to a GitHub release from CI, named by platform, architecture, and Node ABI (or N-API level).
- [install-from-cache](install‐from‐cache) &mdash; downloads the matching artifact on the user's machine at install time, optionally verifies its integrity, and falls back to building from sources on any failure.
- [hash-github-cache](hash‐github‐cache) &mdash; _(since 1.7.0)_ records the SHA-256 of each published artifact into the addon's `package.json` so downloads can be verified against it.

The motivation for this project: [Why???](Why%3F%3F%3F)

# NPM 12 and install scripts

Starting with npm 12 (July 2026), npm does not run dependency lifecycle scripts by default &mdash; and this helper runs as the consuming addon's `install` script. End users have to allow the addon. Otherwise `npm install` succeeds with a warning, but neither the prebuilt download nor the `node-gyp` fallback runs, and the addon has no binary. See [NPM 12 and install scripts](NPM-12-and-install-scripts) for the commands.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/install-artifact-from-github)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Finstall-artifact-from-github&type=wikis).

# Start here

New to the project? Read in this order, then dip into the reference pages below:

1. [save-to-github-cache](save‐to‐github‐cache) &mdash; set up CI to build and publish artifacts on every release tag.
2. [install-from-cache](install‐from‐cache) &mdash; what happens on the user's machine, and every knob the installer takes.
3. [NPM 12 and install scripts](NPM-12-and-install-scripts) &mdash; the approval step your users need since npm 12.

# Documentation

**Reference**

- [install-from-cache](install‐from‐cache) &mdash; the consumer-side utility: flags, environment variables, the asset URL format, npm parameters.
- [save-to-github-cache](save‐to‐github‐cache) &mdash; the CI-side utility: flags, compression formats, a GitHub Actions workflow example.
- [hash-github-cache](hash‐github‐cache) &mdash; the release-side utility: generate and check the integrity hash bag.

**Guides**

- [Verifying artifacts](Verifying-artifacts) &mdash; pin per-release SHA-256 hashes so downloads are checked against what you published.
- [Using N-API](Using-N-API) &mdash; ship one binary per platform/arch instead of one per Node major.
- [Using a proxy](Using-a-proxy) &mdash; route downloads through corporate HTTP/HTTPS/SOCKS proxies.
- [Making a local mirror](Making-local-mirror) &mdash; serve artifacts from an internal host or the local filesystem.
- [Build artifacts locally](Build-artifacts-locally) &mdash; save artifacts manually for exotic configurations.
- [NPM 12 and install scripts](NPM-12-and-install-scripts) &mdash; the consumer-side approval flow required by npm 12.

**Project**

- [Release notes](Release-notes) &mdash; the full release history with dates.
- [Why???](Why%3F%3F%3F) &mdash; the motivation for this project.

# Supported Node versions

We support all currently active Node versions. As of writing (June 2026) these are 22, 24 (LTS) and 26 (current). The package declares `engines.node": ">=18"` since 1.5.0; older Node will refuse to install (or emit an `EBADENGINE` warning).
