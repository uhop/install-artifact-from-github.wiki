Starting with **npm 12** (released in July 2026), npm skips the install scripts of dependencies unless your project allows them. This page explains what changes, who is affected, and what to do about it, both as an end user installing a binary addon and as an addon author using this helper.

# What changes in npm 12

- `preinstall` / `install` / `postinstall` scripts of **dependencies** run only when the dependency is explicitly allowed.
- The implicit `node-gyp rebuild` for packages with a `binding.gyp` is skipped too, so the classic build-from-source flow is gated the same way as the prebuilt download.
- `prepare` scripts of git, file, and link dependencies are gated as well.

npm 11.16.0 (May 2026) introduced the same machinery in advisory mode: scripts still run, but an end-of-install summary names every package with unreviewed install scripts. npm 12 skips those scripts and prints a similar warning.

# Why it matters for this project

`install-from-cache` runs as the **consuming addon's `install` script**. Under npm 12 defaults, `npm install some-addon` without an approval succeeds with exit code 0 and a warning similar to the following:

```text
npm warn install-scripts 1 package had install scripts blocked because they are not covered by allowScripts:
npm warn install-scripts   some-addon@1.2.3 (install: install-from-cache --artifact build/Release/some-addon.node)
```

The package is installed **without its binary**: npm skipped both the prebuilt-artifact download and the `node-gyp` fallback. The problem shows up later, when loading the addon throws an error such as `Cannot find module './build/Release/some-addon.node'`. The `npm ci` command behaves the same way, so a CI job can pass its install step and fail in its tests.

This helper cannot bypass the gate. It is a consumer-side security decision, and it applies to every package that downloads or builds a binary in an install script.

# For end users: approving an addon

npm keeps approvals in the `allowScripts` field of your project's `package.json`. Commit that change, so that `npm ci` and your teammates' installs use it.

Allow the addon before you install it:

```bash
npm pkg set allowScripts.some-addon=true --json
npm install some-addon
```

The first command adds the following entry to your project's `package.json`. You can also add it by hand:

```json
{
  "allowScripts": {
    "some-addon": true
  }
}
```

This entry has no version, so it covers later versions of the addon too.

If the addon is already installed without its binary, approve it and run the skipped script:

```bash
npm approve-scripts some-addon   # record the approval
npm rebuild some-addon           # run the addon's install script now
```

The `npm rebuild` step is required: another `npm install` after the approval doesn't run the skipped script.

On npm 11.16 and later 11.x versions, `npm install some-addon` still runs the scripts and prints a warning. There, `npm approve-scripts some-addon` after the install removes the warning and prepares the project for npm 12.

Useful details:

- **`npm approve-scripts` pins the approval to the installed version**, such as `"some-addon@1.2.3": true`. After an update, npm skips the script again, and the addon has no binary until you repeat both commands. To approve all versions, use `npm approve-scripts --no-allow-scripts-pin some-addon`.
- `npm approve-scripts` accepts only installed packages. Before the first install it fails with `ENOMATCH`, so use `npm pkg set` there.
- `npm approve-scripts --allow-scripts-pending` is read-only: it lists the packages awaiting review.
- npm's warning suggests `npm install-scripts approve`, which is the same command under another name.
- `npm deny-scripts some-addon` records an explicit refusal. Later installs skip the addon's scripts and print no warning, and loading the addon fails.
- If your project turns on npm's [`strict-allow-scripts` setting](https://docs.npmjs.com/cli/v12/using-npm/config/#strict-allow-scripts), which is off by default, installing an unapproved addon fails with `ESTRICTALLOWSCRIPTS` before any package is installed. Allow the addon with `npm pkg set` first.

# For addon authors using this helper

- **Document the approval step** in your install instructions. Put `npm pkg set allowScripts.<your-package>=true --json` before your `npm install <your-package>` line. For users who installed first, add the recovery commands: `npm approve-scripts <your-package>`, then `npm rebuild <your-package>`. A user who doesn't know them gets a cryptic missing-`.node` error at runtime.
- Consider the failure mode in your loading code: if your addon prints a helpful message when its binary is missing ("run `npm approve-scripts <your-package>` and `npm rebuild <your-package>`"), users can fix the install from the message alone.
- There is nothing to change on the helper's side: the gate fires before any script of your package runs. Watch npm for package-side metadata that could smooth approval (pnpm's `onlyBuiltDependencies` is the precedent); none exists yet.

# Sources

- [GitHub changelog: Upcoming breaking changes for npm v12](https://github.blog/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/)
- [npm docs: npm approve-scripts](https://docs.npmjs.com/cli/v12/commands/npm-approve-scripts/)
