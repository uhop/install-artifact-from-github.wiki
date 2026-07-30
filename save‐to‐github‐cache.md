`save-to-github-cache` saves a binary artifact to a Github release according to the platform, architecture, and Node ABI.

_Note: this utility was moved from its own project and renamed from `save-to-github` to `save-to-github-cache` to avoid a name clash._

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
  }
}
```

Let's assume that our workflow is like that:

- Development with multiple commits, tests, rinse, repeat.
- When we are ready to release we tag using a [semantic versioning](https://semver.org/), e.g., `2.0.1`.
- Now is the good time to build and save artifacts.
- Then we publish our package on [npm](https://www.npmjs.com/), [GitHub Packages](https://github.com/features/packages),
  or any other repository of your choice.

Let's enable GitHub actions on the project to automate our builds on tagging.
Create a file (e.g., `build.yml`) in `.github/workflows` folder with the following content:

```yml
name: Node.js builds

on:
  push:
    tags:
      - v?[0-9]+.[0-9]+.[0-9]+.[0-9]+
      - v?[0-9]+.[0-9]+.[0-9]+
      - v?[0-9]+.[0-9]+

jobs:
  create-release:
    name: Create release
    runs-on: ubuntu-latest

    steps:
      - name: Create release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{secrets.GITHUB_TOKEN}}
        with:
          tag_name: ${{github.ref}}
          release_name: Release ${{github.ref}}
          draft: false
          prerelease: false

  build:
    name: Node.js ${{matrix.node-version}} on ${{matrix.os}}
    needs: create-release
    runs-on: ${{matrix.os}}

    strategy:
      matrix:
        os: [windows-latest, macOS-latest, ubuntu-latest]
        node-version: [10, 12, 14]

    steps:
      - uses: actions/checkout@v2
        with:
          submodules: true
      - name: Setup Node.js ${{matrix.node-version}}
        uses: actions/setup-node@v1
        with:
          node-version: ${{matrix.node-version}}
      - name: Get NPM cache directory
        id: npm-cache
        run: |
          echo "::set-output name=dir::$(npm config get cache)"
      - name: Cache node modules
        uses: actions/cache@v2
        with:
          path: ${{steps.npm-cache.outputs.dir}}
          key: ${{runner.os}}-node-${{hashFiles('**/package-lock.json')}}
          restore-keys: |
            ${{runner.os}}-node-
            ${{runner.os}}-
      - name: Install the package and run tests
        env:
          DEVELOPMENT_SKIP_GETTING_ASSET: true
        run: |
          npm ci
          npm run build --if-present
          npm test
      - name: Save to GitHub release
        env:
          GITHUB_TOKEN: ${{secrets.GITHUB_TOKEN}}
        run: npm run save-to-github
```

It will build and save 9 artifacts on all permutations of Windows/MacOS/Ubuntu for Node 10/12/14.

# Environment variables

The project doesn't use any user-settable environment variables, but
it is meant to be run using a GitHub action. It relies on
[GitHub action's environment variables](https://docs.github.com/en/actions/configuring-and-managing-workflows/using-environment-variables)
for security and information on a repository and a tag.

It is very likely that our package uses [install-from-cache](./install‐from‐cache) too. In this case, it makes sense to set `DEVELOPMENT_SKIP_GETTING_ASSET` to a non-empty value. This way during the build we are forcing an artifact to be built anew.

# Command-line parameters

- `--artifact path` &mdash; points to a location of the artifact. It is a required parameter.
- `--prefix prefix` &mdash; provides a prefix for the generated artifact name. Default: `''`.
- `--suffix suffix` &mdash; provides a suffix for the generated artifact name. Default: `''`.
- `--format format` &mdash; (_since 1.4.0_) provides a list of compression formats used to save an artifact.
  It can be a comma-separated string of `br` for `brotli`, `gz` for `gzip`, and/or `none` for no compression.
  Example: `br,gz,none`. Default: `br`.
- _(Since 1.6.0)_ `--napi level` &mdash; declare the N-API version this binary targets. When set, the URL slot that normally encodes the Node ABI is replaced with `napi-v${level}`, producing names like `${prefix}linux-x64-napi-v8${suffix}`. The matching `install-from-cache` invocation must pass the same `--napi` (or read it from the same env var). See [Using N-API](./Using-N-API).
- _(Since 1.6.0)_ `--napi-var ENVVAR` &mdash; provides the name of an environment variable whose value will specify the N-API level.
  Example: `--napi-var RE2_NAPI`.
  - Used only if `--napi` is not specified.
  - If it is not specified, `DOWNLOAD_NAPI` name is assumed.

Ultimately, the file name has the following format:

```
`${prefix}${platform}-${arch}-${abiSlot}${suffix}${compression}`
```

Where:

- `prefix` is a user-supplied value (see above).
- `platform` is [process.platform](https://nodejs.org/api/process.html#process_process_platform).
  - Because Linux has different implementations of the C standard library, a special case is made for
    [musl](https://musl.libc.org/) used by distributions like [Alpine](https://alpinelinux.org/).
    Such platforms have a code `linux-musl`.
- `arch` is [process.arch](https://nodejs.org/api/process.html#process_process_arch).
- `abiSlot` is either:
  - `napi-v${level}` if `--napi` (or the env var) declares an N-API level. _(Since 1.6.0)_
  - Otherwise [process.versions.modules](https://nodejs.org/api/process.html#process_process_versions) (the legacy Node ABI version).
- `suffix` is a user-supplied value (see above).
- `compression` can be `.br` (if available on the platform), `.gz`, or an empty string (_since 1.4.0_) if no compression was applied.

Example with default values (legacy ABI): `linux-x64-83.br`.
Example with `--napi 8`: `linux-x64-napi-v8.br`.

# Verifying what you uploaded

_(Since 1.7.0)_ once artifacts are on the release, [hash-github-cache](hash‐github‐cache) can record their SHA-256 into your addon's `package.json` so [install-from-cache](install‐from‐cache) verifies every download against them. See [Verifying artifacts](Verifying-artifacts).

# Example

The realistic complex example can be found in [uhop/node-re2](https://github.com/uhop/node-re2):

- [package.json](https://github.com/uhop/node-re2/blob/master/package.json) sets it up.
- [builds.yaml](https://github.com/uhop/node-re2/blob/master/.github/workflows/build.yml) implements a complex workflow.
