# Drafts

## New issue on moonrepo/moon

Title: [bug] Local runs can skip the dependency install after a pull or branch switch

Body:

**Describe the bug**

After a pull, a branch switch, or a manifest edit, a local `moon run` can skip the dependency install and run tasks against an old `node_modules`. I reproduced this on plain local runs. CI runs with dependencies already installed skip the install earlier, on a separate check.

| Clone | What changed since the last install | Result |
|---|---|---|
| Full | Uncommitted manifest edit | Installs |
| Full | Committed manifest edit, same root lockfile | Skipped |
| Shallow | Uncommitted manifest edit, same root lockfile | Skipped |
| Shallow | Committed manifest edit, same root lockfile | Skipped |
| Full | Switched to a branch with another lockfile, installed, switched back | Skipped |

There are two causes:

1. `install_dependencies.rs` only hashes manifests when `changed_files` contains one. On a plain local run that list only has uncommitted files, and on a shallow checkout without a base it's always empty.
2. The install is skipped if its fingerprint was ever stored, not only if it was the last one installed. After switching back, the old fingerprint is found, but `node_modules` is from the other branch.

The first is easy to hit with pnpm's `gitBranchLockfile: true`. New resolutions go to `pnpm-lock.<branch>.yaml`, which moon doesn't hash, and `pnpm-lock.yaml` stays the same.

**Steps to reproduce**

Set up a pnpm workspace:

1. Create packages `a` and `b`, and a root `package.json` that depends on `"b": "workspace:*"`. Add `node_modules` and `.moon/cache` to `.gitignore`.
2. In `.moon/workspace.yml`, set `projects: ["packages/*"]` and `vcs.defaultBranch: main`. In `.moon/toolchains.yml`, set `javascript.packageManager: pnpm`, `node: {}` and `pnpm: {}`.
3. In `packages/a/moon.yml`, set `language: javascript` and add a `noop` task that runs `node --version` with `options.cache: false`.
4. Run `pnpm install`, and commit everything, including `pnpm-lock.yaml`.

Committed manifest edit:

1. Clone the repository and run `moon run a:noop`. Moon installs dependencies.
2. Add `"b": "workspace:*"` to the dependencies of `a`, and commit only that file.
3. Run `moon run a:noop` again. `pnpm install` doesn't run, and `packages/a/node_modules/b` doesn't exist.

For the shallow case, clone with `git clone --depth 1 file://<path>` and skip the commit in step 2.

Switching back:

1. Clone the repository and run `moon run a:noop`.
2. On a new branch, add `"b": "workspace:*"` to the dependencies of `a`, update `pnpm-lock.yaml` with `pnpm install --lockfile-only`, and commit both files.
3. Run `moon run a:noop`. Moon installs, and `packages/a/node_modules/b` exists.
4. Switch back to `main` and run `moon run a:noop`. `pnpm install` doesn't run, and `packages/a/node_modules/b` is still there.

**Expected behavior**

Moon installs when the manifests or lockfiles differ from the last install in that root.

Would you be open to comparing against the last installed fingerprint per root, with the manifests always included? The fingerprints from before and after an install would both have to count as the last one, so that waiting processes still skip. To keep it cheap, moon could hash the manifest files first and only parse them when one changed.

**Environment**

2.5.6, 2.6.10 and 3.0.0-alpha.3, macOS arm64.
