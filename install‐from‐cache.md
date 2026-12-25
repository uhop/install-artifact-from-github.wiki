`install-from-cache` retrieves a previously saved artifact, optionally verifies its integrity, tests if it works properly, and rebuilds a project from sources in the case of failure.

# How to use

In your `package.json` (pseudo-code with comments):

```js
{
  // your custom package.json stuff
  // ...
  "scripts": {
    // your scripts go here
    // ...

    // saves an artifact
    "save-to-github": "save-to-github-cache --artifact build/Release/ABC.node",

    // installs using pre-created artifacts
    "install": "install-from-cache --artifact build/Release/ABC.node",

    // used by "install" to test the artifact
    "verify-build": "node scripts/verify-build.js"

    // used by "install" to rebuild from sources
    "rebuild": "node-gyp rebuild"
  }
}
```

When a project, which uses `install-artifact-from-github`, is being installed, it does the following actions:

- Acquiring an artifact from the cache (an appropriate GitHub release).
  1. If the environment variable `DEVELOPMENT_SKIP_GETTING_ASSET` is set to a non-empty value &rArr; it builds from sources.
  2. If the file `.development` is present in the project folder &rArr; it builds from sources.
  3. _(Since 1.7.0)_ If a forced build is requested (`--force-build`, or `DOWNLOAD_FORCE_BUILD` / `--force-build-var`) &rArr; it builds from sources.
  4. It tries to download an appropriate artifact compressed by `brotli`, then `gzip`, then uncompressed.
  5. _(Since 1.7.0)_ If the artifact was downloaded and the addon pins an [`artifactHashes`](Verifying-artifacts) bag in its `package.json`, its SHA-256 is checked against the bag entry for this platform **before** it is written; a mismatch &mdash; or a slot the bag does not cover &mdash; &rArr; it builds from sources. Only the canonical GitHub source &mdash; the addon&rsquo;s own `<host>/<owner>/<repo>/releases/download/`, taken from its `package.json` &mdash; is checked; a mirror (`--host` / `DOWNLOAD_HOST`) resolving elsewhere is never checked, though one resolving back onto that prefix still is. See [Verifying artifacts](Verifying-artifacts).
  6. If it works &rArr; done. If all downloads (or the integrity check) failed &rArr; it builds from sources.
- In order to check that the downloaded artifact works:
  - It runs the `verify-build` script. You may provide the script `verify-build` to do the checking.
    - If it returns with 0 exit code, we are done. Otherwise &rArr; it builds from sources.
  - If there is no `verify-build`, it tries the `test` script.
    - If it returns with 0 exit code, we are done. Otherwise &rArr; it builds from sources.
  - If both scripts are missing &rArr; it builds from sources.
- If it was determined to build the artifact from sources, it runs the `rebuild` script, which should be provided.

The scripts are run with the package manager that runs the install itself. See [Package managers](#package-managers) below.

# Environment variables

- `DEVELOPMENT_SKIP_GETTING_ASSET` &mdash; if it is set to a non-empty value, it forces the build from sources.
  It is useful for development and testing.
- `DEVELOPMENT_SHOW_VERIFICATION_RESULTS` &mdash; if it is non-empty, it shows the verification output.
  Otherwise, the output is suppressed to avoid scaring unsuspecting users with possible errors.
  It is useful for development and testing.
- `DOWNLOAD_HOST` &mdash; if set, its value is used instead of the addon's own host (its `repository.url`, or `https://github.com` when that names none).
- _(Since 1.3.0)_ `DOWNLOAD_SKIP_PATH` &mdash; if set to a non-empty value, it allows to skip a project-specific part of path. See below for more details.
- _(Since 1.3.0)_ `DOWNLOAD_SKIP_VER` &mdash; if set to a non-empty value, it allows to skip a version-specific part of path. See below for more details.
- _(Since 1.5.0)_ `DOWNLOAD_AGENT` &mdash; path to a JS module whose default export is an `http.Agent` instance. Used as the `agent` option for every download. Useful for routing through corporate HTTP/HTTPS/SOCKS proxies. The variable name can be overridden with `--agent-var` (see below) for project-specific isolation. See [Using a proxy](./Using-a-proxy) for details and examples.
- _(Since 1.6.0)_ `DOWNLOAD_NAPI` &mdash; if set to an integer N-API level, the URL slot that normally encodes the Node ABI is replaced with `napi-v${level}`. Equivalent to `--napi`; the variable name can be overridden with `--napi-var`. See [Using N-API](./Using-N-API).
- _(Since 1.7.0)_ `DOWNLOAD_FORCE_BUILD` &mdash; if set to a non-empty value, the download is skipped entirely and the project is built from sources. A clearly-named alias for `DEVELOPMENT_SKIP_GETTING_ASSET`; equivalent to `--force-build`, and the variable name can be overridden with `--force-build-var`.

This script is meant to be run by a package manager as the addon's `install` script. It reads the addon's `package.json` file from the path in the `npm_package_json` environment variable, or, _since 1.8.2_, from the current directory when the variable is unset.

# Command-line parameters

- `--artifact path` &mdash; points to the location of the downloaded artifact. It is a required parameter.
- `--prefix prefix` &mdash; provides a prefix for the generated artifact name. Default: `''`.
- `--suffix suffix` &mdash; provides a suffix for the generated artifact name. Default: `''`.
- `--host host` &mdash; provides a prefix for the download host. It should not end with `/`.
  Example: `--host https://sample.com/repo`.
  - If specified and non-empty, its value sets the host with an optional path prefix.
  - The default: `https://github.com`.
- `--host-var ENVVAR` &mdash; provides the name of an environment variable, which value will specify the download host.
  Example: `--host-var RE2_DOWNLOAD_MIRROR`.
  - Used only if `--host` is not specified.
  - If it is not specified, `DOWNLOAD_HOST` name is assumed.
  - If the specified environment variable is empty, `https://github.com` will be used.
- `--skip-path` &mdash; if present, allows skipping a project-specific part of the path.
  - If present, a project-specific part of the path. See below for more details.
  - The default: don't skip.
- `--skip-path-var ENVVAR` &mdash; provides the name of an environment variable, which value will specify if a project-specific part of the path should be skipped.
  Example: `--skip-path-var RE2_SKIP_PATH`.
  - Used only if `--skip-path` is not specified.
  - If it is not specified, `DOWNLOAD_SKIP_PATH` name is assumed.
  - If the specified environment variable is non-empty, a project-specific part of the path should be skipped.
- `--skip-ver` &mdash; if present, allows skipping a version-specific part of the path.
  - If present, a version-specific part of the path. See below for more details.
  - The default: don't skip.
- `--skip-ver-var ENVVAR` &mdash; provides the name of an environment variable, which value will specify if a version-specific part of the path should be skipped.
  Example: `--skip-ver-var RE2_SKIP_VER`.
  - Used only if `--skip-ver` is not specified.
  - If it is not specified, `DOWNLOAD_SKIP_VER` name is assumed.
  - If the specified environment variable is non-empty, a version-specific part of the path should be skipped.
- _(Since 1.5.0)_ `--agent module-path` &mdash; path to a JS module whose default export is an `http.Agent` instance. Used as the `agent` option for every HTTP(S) download. Resolved relative to `process.cwd()`.
  - If specified and non-empty, its value wins over any `--agent-var` env var.
- _(Since 1.5.0)_ `--agent-var ENVVAR` &mdash; provides the name of an environment variable whose value will specify the agent module path.
  Example: `--agent-var RE2_DOWNLOAD_AGENT`.
  - Used only if `--agent` is not specified.
  - If it is not specified, `DOWNLOAD_AGENT` name is assumed.
  - If the specified environment variable is empty, no agent is used (default behavior).
  - See [Using a proxy](./Using-a-proxy) for end-to-end examples.
- _(Since 1.6.0)_ `--napi level` &mdash; declare the N-API version this addon's binary targets. When set, the URL slot that normally encodes the Node ABI (`process.versions.modules`) is replaced with `napi-v${level}`. Example: `--napi 8` produces asset names like `${prefix}linux-x64-napi-v8${suffix}`.
- _(Since 1.6.0)_ `--napi-var ENVVAR` &mdash; provides the name of an environment variable whose value will specify the N-API level.
  Example: `--napi-var RE2_NAPI`.
  - Used only if `--napi` is not specified.
  - If it is not specified, `DOWNLOAD_NAPI` name is assumed.
  - If the specified environment variable is empty, the legacy ABI slot is used.
  - See [Using N-API](./Using-N-API) for the full picture and runtime support matrix.
- _(Since 1.7.0)_ `--force-build` &mdash; skip the prebuilt download entirely and go straight to the `rebuild` script. Nothing is fetched or verified; trust collapses to npm plus your own toolchain. A clearly-named alias for the `DEVELOPMENT_SKIP_GETTING_ASSET` / `.development` short-circuit.
- _(Since 1.7.0)_ `--force-build-var ENVVAR` &mdash; provides the name of an environment variable whose non-empty value forces the source build.
  - Used only if `--force-build` is not specified.
  - If it is not specified, `DOWNLOAD_FORCE_BUILD` name is assumed.

Ultimately, the downloadable file name has the following format:

```
`${host}/${user}/${repo}/releases/download/${tag}/${prefix}${platform}-${arch}-${abiSlot}${suffix}${compression}`
```

The `abiSlot` is either `napi-v${level}` _(since 1.6.0, when `--napi`/`DOWNLOAD_NAPI` is set)_ or the legacy Node ABI from [`process.versions.modules`](https://nodejs.org/api/process.html#process_process_versions).

Where:

- `host` is a hostname with an optional path prefix. It defaults to the host in the addon's `repository.url`, or `https://github.com` when that is a shorthand. If your releases are served somewhere other than the host your `repository.url` names, set `--host` / `DOWNLOAD_HOST` to the release host &mdash; note that doing so makes it a mirror, so the integrity check is skipped unless the resulting URL lands back on your release location. See above `--host` and `--host-var` for more details.
- `user` is a repository user name. It is deduced from `package.json`.
- `repo` is a repository name. It is deduced from `package.json`.
- `tag` is a tag that triggered the build. It is deduced from `package.json`.
- `prefix` is a user-supplied value (see above).
- `platform` is based on [process.platform](https://nodejs.org/api/process.html#process_process_platform).
  - Because Linux has different implementations of the C standard library, a special case is made for
    [musl](https://musl.libc.org/) used by distributions like [Alpine](https://alpinelinux.org/).
    Such platforms have a code `linux-musl`.
- `arch` is based on [process.arch](https://nodejs.org/api/process.html#process_process_arch).
- `abi` is based on [process.versions.modules](https://nodejs.org/api/process.html#process_process_versions).
- `suffix` is a user-supplied value (see above).
- `compression` can be `.br`, `.gz` or an empty string (_since 1.4.0_) if no compression was applied.

_Since 1.3.1_: `platform`, `arch` and `abi` can be manually overridden for cross-platform builds. It allows specifying a different pre-compiled module to be fetched. In this case, no build verification is done. See "Recognized NPM parameters" below to learn how to override platform-specific parameters.

Example with default values: `https://github.com/uhop/node-re2/releases/download/1.15.2/linux-x64-83.br`.

If `--skip-path` is specified or `--skip-path-var` environment variable values is non-empty the following part of the path will be skipped:

```
`/${user}/${repo}/releases/download`
```

If `--skip-ver` is specified or `--skip-ver-var` environment variable values is non-empty the following part of the path will be skipped:

```
`/${tag}`
```

Both those variables are used mostly to organize local mirrors.

The former example with `DOWNLOAD_HOST=https://local.mirror`, `DOWNLOAD_SKIP_PATH=1`, `DOWNLOAD_SKIP_VER=1`: `https://local.mirror/linux-x64-83.br`.

## Recognized NPM parameters

Some parameters can be specified when using NPM like this:

```
npm install re2 --platform=linux
```

The full list of such parameters:

- _Since 1.3.1_: Parameters used to specify platform-specific values for cross-platform builds to specify manually what pre-compiled binary to fetch:
  - `--platform=XXX` &mdash; platform value such as `darwin`, `win32`, `linux`, `linux-musl`. The default is the current platform based on [process.platform](https://nodejs.org/api/process.html#processplatform).
  - `--platform-arch=XXX` &mdash; platform CPU architecture such as `x64`. The default is the current CPU architecture based on [process.arch](https://nodejs.org/api/process.html#processarch).
  - `--platform-abi=XXX` &mdash; platform ABI version such as `108`. The default is the ABI of the currently running Node based on [process.versions.modules](https://nodejs.org/api/process.html#processversions).

# Example

The realistic complex example can be found in [uhop/node-re2](https://github.com/uhop/node-re2):

- [package.json](https://github.com/uhop/node-re2/blob/master/package.json) sets it up.
- [builds.yaml](https://github.com/uhop/node-re2/blob/master/.github/workflows/build.yml) implements a complex workflow.

# Notes

## NPM 12

Starting with npm 12 (July 2026), npm does not run dependency lifecycle scripts by default. `install-from-cache` runs as the consuming package's `install` script, so end users must allow that package. Otherwise `npm install` succeeds with a warning, but neither the prebuilt download nor the `node-gyp` fallback runs, and the package has no binary. See [NPM 12 and install scripts](NPM-12-and-install-scripts) for the consumer flow and author guidance.

## What builds are available?

It can be checked on GitHub using a URL like this:

```
https://github.com/uhop/node-re2/releases/tag/TAG
```

Where `TAG` is a version name. Example: https://github.com/uhop/node-re2/releases/tag/1.17.6

## NPM 7

_Update on 11/12/2020:_ `npm 7` has changed completely what data it exposes through environment variables. Instead, it provides a path to `package.json`. Arguably it is a less messy alternative. Support for `npm 7` is implemented starting with version 1.15.9. Previous versions fail gracefully and build locally.

### Fixed in NPM 7

These notes are kept here for posterity:

- Unfortunately, NPM 7 introduced an error: `npm ci` does not build a binary extension. If you encountered this problem, please use `npm i` instead. The bug was filed with NPM: https://github.com/npm/cli/issues/2169

## Package managers

_(Since 1.8.1)_ `install-from-cache` runs the addon's `verify-build`, `test`, and `rebuild` scripts with the package manager that runs the install, not with `npm` by name. Every manager names its own executable in the `npm_execpath` environment variable of the scripts it runs &mdash; npm, pnpm, Yarn, and Bun all set it &mdash; so the scripts run under the same manager and version as the install itself. A `.js`, `.cjs`, or `.mjs` value runs under the current `node`; anything else runs as is. When the variable is unset, `npm` is used.

This matters under [Corepack](https://github.com/nodejs/corepack). In a project whose `package.json` declares `"packageManager": "pnpm@..."` (or Yarn), Corepack's `npm` shim refuses to run with `This project is configured to use pnpm`. A hardcoded `npm run verify-build` was refused there, so the helper discarded a valid artifact and fell back to the source build ([issue #30](https://github.com/uhop/install-artifact-from-github/issues/30)).

### Supported package managers

We develop and test this package with npm, and npm is the package manager we support. That means the npm bundled with a [maintained Node.js release](https://endoflife.date/nodejs), and later npm versions.

Other package managers work when they follow the npm standard for install scripts, which includes setting the `npm_package_json` environment variable. If you use one, you are on your own. If something doesn't work for you, submit an issue to that package manager.

We know that these package managers work, starting with the following versions:

- pnpm 10.10.0
- Yarn 4.0.0
- Bun 1.4.4

A listed version doesn't mean that every later release works. In each release line, only the last release counts, and only while its maintainers support that line. For the end-of-life dates, see [pnpm](https://endoflife.date/pnpm), [Yarn](https://endoflife.date/yarn), and [Bun](https://endoflife.date/bun) on endoflife.date.

Any other package manager is legacy. For example, npm 6, pnpm 9, and Yarn 1 are legacy. We make no promises about legacy package managers, including the [integrity check](./Verifying-artifacts).
