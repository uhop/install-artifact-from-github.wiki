# Dashboard

[![NPM version][npm-img]][npm-url]

[![Known Vulnerabilities][snyk-img]][snyk-url]
[![Dependencies][deps-img]][deps-url]
[![devDependencies][dev-deps-img]][dev-deps-url]

[npm-img]:      https://img.shields.io/npm/v/install-artifact-from-github.svg
[npm-url]:      https://npmjs.org/package/install-artifact-from-github
[deps-img]:     https://img.shields.io/david/uhop/install-artifact-from-github.svg
[deps-url]:     https://david-dm.org/uhop/install-artifact-from-github
[dev-deps-img]: https://img.shields.io/david/dev/uhop/install-artifact-from-github.svg
[dev-deps-url]: https://david-dm.org/uhop/install-artifact-from-github?type=dev
[snyk-img]:     https://snyk.io/test/github/uhop/install-artifact-from-github/badge.svg?targetFile=package.json
[snyk-url]:     https://snyk.io/test/github/uhop/install-artifact-from-github?targetFile=package.json

# About

This is a no-dependency micro helper for developers of binary addons for Node. It is literally two small one-file utilities integrated with [GitHub releases](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/about-releases). The project solves two problems:

* [save-to-github-cache](./Saving) saves a binary artifact to a Github release according to the platform, architecture, and Node ABI.
  * Designed to use with [GitHub actions](https://github.com/features/actions).
* [install-from-cache](./Installing) retrieves a previously saved artifact, tests if it works properly, and rebuilds a project from sources in the case of failure.

In general, it can save your users from a long recompilation and, in some cases, even save them from installing build tools.
By using GitHub facilities ([Releases](https://docs.github.com/en/github/administering-a-repository/about-releases)
and [Actions](https://github.com/features/actions)) the whole process of publishing and subsequent installations are secure,
transparent, painless, inexpensive, or even free for public repositories.

The motivation for this project can be found in [Why???](./Why%3F%3F%3F)