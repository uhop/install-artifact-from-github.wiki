# Dashboard

[![NPM version][npm-img]][npm-url] [![Known Vulnerabilities][snyk-img]][snyk-url]

[npm-img]:      https://img.shields.io/npm/v/install-artifact-from-github.svg
[npm-url]:      https://npmjs.org/package/install-artifact-from-github
[snyk-img]:     https://snyk.io/test/github/uhop/install-artifact-from-github/badge.svg?targetFile=package.json
[snyk-url]:     https://snyk.io/test/github/uhop/install-artifact-from-github?targetFile=package.json

# About

This is a no-dependency micro helper for developers of binary addons for Node. It is literally two small one-file utilities integrated with [GitHub releases](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-releases). The project solves two problems:

* [save-to-github-cache](./Save-to-GitHub-cache) saves a binary artifact to a Github release according to the platform, architecture, and Node ABI.
  * Designed to use with [GitHub actions](https://github.com/features/actions).
  * Can be used to [build and save locally](./Build-artifacts-locally).
* [install-from-cache](./Install-from-cache) retrieves a previously saved artifact, tests if it works properly, and rebuilds a project from sources in the case of failure.
  * Supports an optional [HTTP/HTTPS/SOCKS proxy](./Using-a-proxy) for corporate / enterprise environments.
  * Supports [N-API binaries](./Using-N-API) (single binary per platform/arch, no per-Node-major rebuilds).

In general, it can save your users from a long recompilation and, in some cases, even save them from installing build tools.
By using GitHub facilities ([Releases](https://docs.github.com/en/github/administering-a-repository/about-releases)
and [Actions](https://github.com/features/actions)) the whole process of publishing and subsequent installations are secure,
transparent, painless, inexpensive, or even free for public repositories.

The motivation for this project can be found in [Why???](./Why%3F%3F%3F)

# Supported Node versions

We support all currently active Node versions. As of writing (April 2026) these are 20, 22, 24 (LTS) and 25 (current). The package declares `engines.node": ">=18"` since 1.5.0; older Node will refuse to install (or emit an `EBADENGINE` warning).