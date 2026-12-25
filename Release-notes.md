The full release history of `install-artifact-from-github`. The [README](https://github.com/uhop/install-artifact-from-github#release-history) shows the recent releases only.

# 1.8.2 (2026-12-25)

**Fixed: the integrity check was skipped when `npm_package_json` was unset.** `install-from-cache` reads the addon's `package.json` from the path in that environment variable. Legacy package managers, such as npm 6, pnpm 9, and Yarn 1, leave it unset, so the script never read the `artifactHashes` bag and used the artifact unchecked. The script now falls back to `package.json` in the current directory, which is the addon's directory during an install, and checks the download as usual. That file takes precedence over the `npm_package_*` variables that those managers set. The [supported package managers](install‐from‐cache#supported-package-managers) set `npm_package_json`, so their installs work as before. Thx, [AmirWilayah](https://github.com/AmirWilayah) (ADGepuk Research).

**Fixed: prebuilt artifacts under pnpm 10.0.0.** That version sets neither `npm_package_json` nor the `npm_package_*` variables, so the script built the addon from source. It now downloads the artifact.

**Corrected: the npm 12 instructions.** When an addon is unapproved, npm 12 skips its install script: the install succeeds with a warning, and the binary is missing. The README, `llms.txt`, and `llms-full.txt` now say so and give the commands that install the binary. For more information, see [NPM 12 and install scripts](NPM-12-and-install-scripts).

Internal: updated dev dependencies and removed a duplicate `funding` key from `package.json`.

# 1.8.1 (2026-09-08)

**Fixed: `install-from-cache` under Corepack.** The addon's `verify-build`, `test`, and `rebuild` scripts were run as `npm run …`. In a project whose `package.json` declares another manager in `packageManager`, Corepack's `npm` shim refuses that with `This project is configured to use pnpm`, so a valid artifact was discarded and the install fell back to a source build. The scripts now run with the package manager that runs the install itself, read from `npm_execpath` (npm, pnpm, Yarn, and Bun all set it); `npm` is used only when the variable is unset, which keeps plain npm installs byte-for-byte as before. The `test` fallback is addressed as `run test`, since `bun test` is Bun's own test runner. See [install-from-cache](install‐from‐cache) &sect; Package managers. Thx, [rainecheck](https://github.com/rainecheck).

**Fixed: redirect handling in all three utilities.** A relative `Location` header crashed the request; it is now resolved against the URL that produced it, and a chain is capped at five hops. Credentials are scoped per origin: `save-to-github-cache` no longer forwards its token to whatever host a cross-origin redirect names, and `hash-github-cache` no longer drops it on a same-origin API redirect. Abandoned redirect bodies are drained, which is what had been holding sockets open &mdash; a 24-asset `hash-github-cache --from-release` run went from about 35 seconds to 4.

**GitHub Enterprise: the API base follows the addon's host.** When `GITHUB_API_URL` is unset, `hash-github-cache --from-release` derives the REST base from the addon's own `repository.url`: `https://api.github.com` for `github.com`, `https://api.<subdomain>.ghe.com` for an Enterprise Cloud host with data residency, and `<host>/api/v3` for an Enterprise Server host. A configured `GITHUB_API_URL` keeps any path it carries (`/api/v3`) in both `hash-github-cache` and `save-to-github-cache`, where joining it as a URL base used to drop the path.

**Private releases: authenticated asset downloads.** With `GITHUB_TOKEN` / `PERSONAL_TOKEN` set, `hash-github-cache --from-release` fetches each asset through the API asset URL with `Accept: application/octet-stream`, the documented route for private assets; without a token it stays on `browser_download_url`, which is not rate-limited. The token is dropped at the redirect to the asset CDN.

**A failed source build reports one line.** When the last-resort `rebuild` script fails, `install-from-cache` prints `The rebuild has failed: exit code N.` and exits with that code, instead of dying under an unhandled-rejection stack trace. The non-zero exit is unchanged, so an `install` script that chains `|| node-gyp rebuild` on it behaves as before.

# 1.8.0 (2026-08-18)

**Fixed: downloads misdirected under GitHub Enterprise Actions.** `install-from-cache` had been treating `GITHUB_SERVER_URL` as a default download host. GitHub Actions sets that variable to the instance _running the workflow_, not to the host of a dependency's artifacts, so on GitHub Enterprise Cloud with data residency every public addon's download was aimed at the enterprise domain and fell through to a source build. Workflows cannot override reserved `GITHUB_*` variables, so there was no fix from the consumer side. The variable is no longer consulted. Thx, [Jack Myers](https://github.com/JackMyers001).

**The release host now comes from the addon's own `repository.url`.** When that field is a full URL, its host names where the addon publishes &mdash; so an addon hosted on a GitHub Enterprise instance downloads _and_ verifies against its own instance, which the old hardcoded `github.com` parse could not do at all. The `owner/repo` and `github:owner/repo` shorthands, and anything unparseable, still fall back to `https://github.com`. As a side effect `git+ssh://git@host/owner/repo.git` now parses, where the userinfo previously defeated the parser.

**Integrity verification follows the URL, not the override.** A mirror was previously exempt from the `artifactHashes` check merely because `--host` / `DOWNLOAD_HOST` had been set. The gate is now the resolved URL: anything under the addon's own `<host>/<owner>/<repo>/releases/download/` is checked, and anything elsewhere &mdash; another host, or another path on the same host &mdash; is not. So a mirror pointed back at the release location to work around a rewritten host keeps its integrity check instead of silently losing it. See [Verifying artifacts](Verifying-artifacts).

# 1.7.0 (2026-07-07)

**Optional artifact integrity verification.** A new [hash-github-cache](hash‐github‐cache) utility records the SHA-256 of each published binary into the addon's `package.json` as an `artifactHashes` bag; [install-from-cache](install‐from‐cache) then verifies every download from the canonical GitHub source against that bag before writing it, and rebuilds from source on a mismatch. Because the bag ships in the immutable npm package, it defends against a post-publish swap of a mutable release asset &mdash; with no signing key, no extra network call, and no dependency. Opt-in per addon and source-scoped (mirrors are not checked). See [Verifying artifacts](Verifying-artifacts).

Also added `--force-build` / `--force-build-var` / `DOWNLOAD_FORCE_BUILD` to `install-from-cache`: a clearly-named way to skip the prebuilt download entirely and build from sources.

# 1.6.0 (2026-04-26)

**N-API support.** Both utilities accept `--napi level` / `--napi-var ENVVAR` (default: `DOWNLOAD_NAPI`): when an N-API level is declared, the URL slot that normally encodes the Node ABI (`process.versions.modules`) becomes `napi-v${level}`, collapsing the per-Node-major build matrix to one binary per platform/arch. See [Using N-API](Using-N-API).

# 1.5.0 (2026-04-26)

**Optional proxy support** for corporate / enterprise environments: `--agent` / `--agent-var` / `DOWNLOAD_AGENT` point at a module whose default export is an `http.Agent` &mdash; you bring your own proxy package, the helper stays zero-dependency. See [Using a proxy](Using-a-proxy).

The package was converted to ESM, and the minimum supported Node is now 18 (`engines.node: ">=18"`).

# Earlier releases

- **1.4.0** (2025-05-12) &mdash; added support for uncompressed artifacts and selective compression format (`--format`).
- **1.3.5** (2023-11-15) &mdash; propagated the previous timeout fix to the saving utility.
- **1.3.4** (2023-11-15) &mdash; minor fixes + a timeout fix: use a new default agent for GET. Thx, [Laura Hausmann](https://github.com/zotanmew).
- **1.3.3** (2023-05-25) &mdash; minor refactor, added support for a personal token.
- **1.3.2** (2022-12-19) &mdash; added support for the 204 response and error logging.
- **1.3.1** (2022-06-12) &mdash; added a way to specify a custom build, thx [Grisha Pushkov](https://github.com/reepush) + a test.
- **1.3.0** (2021-12-26) &mdash; enhanced support for custom mirrors.
- **1.2.0** (2020-11-13) &mdash; support for NPM >= 7.
- **1.1.3** (2020-10-16) &mdash; technical release: updated docs.
- **1.1.2** (2020-10-16) &mdash; technical release: updated docs.
- **1.1.1** (2020-10-11) &mdash; numerous bugfixes to please the GitHub REST API.
- **1.1.0** (2020-10-11) &mdash; moved `save-to-github` here from a separate project, reduced 3rd-party dependencies.
- **1.0.2** (2020-07-15) &mdash; fixed a `yarn`-specific bug.
- **1.0.1** (2020-07-15) &mdash; fixed a bug in the environment variable parameter.
- **1.0.0** (2020-07-14) &mdash; initial release (extracted from [node-re2](https://github.com/uhop/node-re2)).
