# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/install-artifact-from-github.svg
[npm-url]: https://npmjs.org/package/install-artifact-from-github
[node-ci-img]: https://github.com/uhop/install-artifact-from-github/actions/workflows/test.yml/badge.svg
[node-ci-url]: https://github.com/uhop/install-artifact-from-github/actions/workflows/test.yml

# About

This is a no-dependency micro helper for developers of binary addons for Node. It is literally two small one-file utilities integrated with [GitHub releases](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-releases). The project solves two problems:

- [save-to-github-cache](Save-to-GitHub-cache) saves a binary artifact to a Github release according to the platform, architecture, and Node ABI (or N-API level). Designed to be used with [GitHub actions](https://github.com/features/actions).
- [install-from-cache](Install-from-cache) retrieves a previously saved artifact, tests if it works properly, and rebuilds a project from sources in the case of failure.

In general, it can save your users from a long recompilation and, in some cases, even save them from installing build tools.
By using GitHub facilities ([Releases](https://docs.github.com/en/github/administering-a-repository/about-releases)
and [Actions](https://github.com/features/actions)) the whole process of publishing and subsequent installations are secure,
transparent, painless, inexpensive, or even free for public repositories.

# NPM 12 and install scripts

Starting with npm 12 (July 2026), npm does not run dependency lifecycle scripts by default — and this helper runs as the consuming addon's `install` script. End users have to approve the addon once (`npm approve-scripts <addon>`); otherwise neither the prebuilt download nor the `node-gyp` fallback runs. See [NPM 12 and install scripts](NPM-12-and-install-scripts) for the full story.

# Search

🔍 **[Search the wiki](https://github.com/search?q=repo%3Auhop%2Finstall-artifact-from-github&type=wikis)** &mdash; full-text search over every page (titles and body text).

> The link opens GitHub's search with the box already filled in as `repo:uhop/install-artifact-from-github` and the **Wikis** tab selected. Type your terms _after_ the existing text — e.g. `repo:uhop/install-artifact-from-github DOWNLOAD_HOST`. **Keep the `repo:uhop/install-artifact-from-github` part** — it scopes the search to this wiki; deleting it searches all of GitHub instead. Search is case-insensitive; wrap multi-word phrases in quotes.

# Documentation

**Reference**

- [Install from cache](Install-from-cache) — the consumer-side utility: flags, environment variables, the asset URL format, npm parameters.
- [Save to GitHub cache](Save-to-GitHub-cache) — the CI-side utility: flags, compression formats, a GitHub Actions workflow example.

**Guides**

- [Using N-API](Using-N-API) — ship one binary per platform/arch instead of one per Node major.
- [Using a proxy](Using-a-proxy) — route downloads through corporate HTTP/HTTPS/SOCKS proxies.
- [Making a local mirror](Making-local-mirror) — serve artifacts from an internal host or the local filesystem.
- [Build artifacts locally](Build-artifacts-locally) — save artifacts manually for exotic configurations.
- [NPM 12 and install scripts](NPM-12-and-install-scripts) — the consumer-side approval flow required by npm 12.

**Project**

- [Release notes](Release-notes) — the full release history with dates.
- [Why???](Why%3F%3F%3F) — the motivation for this project.

# Supported Node versions

We support all currently active Node versions. As of writing (June 2026) these are 22, 24 (LTS) and 26 (current). The package declares `engines.node": ">=18"` since 1.5.0; older Node will refuse to install (or emit an `EBADENGINE` warning).
