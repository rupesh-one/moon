### GitHub, new issue on moonrepo/moon
- title: `[feature] Speed up moon docker scaffold in large workspaces`
- body:

> In a large monorepo, `moon docker scaffold` takes about 15% of our image build job time (moon 2.5.6). In a CPU profile on v3.0.0-alpha.3 (macOS), about 89% of the samples in the file copy are regex compilation, and about half of those are the exclusion globs.
>
> The copy uses `glob::walk_files`. `**/` patterns share one walk, but every other pattern starts its own, and each walk compiles the full exclusion list again.
>
> `glob::walk_fast_with_options`, which moon uses for task inputs, compiles each set of globs once and reuses it. With it, the scaffold on master took 74% less wall time and 53% less CPU time for us. I'll open a PR.

### GitHub, pull request on moonrepo/moon
- title: `perf: Use the fast glob walk in docker scaffold.`
- base: `master`
- body:

> Fixes #<issue>.
>
> `moon docker scaffold` now copies files with `glob::walk_fast_with_options` instead of `glob::walk_files`, which started a walk for each non-`**/` pattern and compiled the exclusions each time.
>
> The fast walk applies exclusions relative to each glob's folder, so they're applied again from the root. `!/dir/**`, brace exclusions and `.git` behave as before. Symlinks are still not copied. New tests cover both.
>
> | `moon docker scaffold` in a large monorepo | Change |
> |---|---|
> | Wall time | -74% |
> | CPU time | -53% |
>
> Measured on master at c9320593c, in a Linux arm64 CI job with 2 CPUs requested, median of 5 runs. For our monorepo the configs and sources skeletons are identical by path and content.
>
> **Behavior changes:**
> - `lib/**/*` no longer copies `lib/node_modules` when no toolchain excludes it.
> - A glob that uses a file as a folder, like `file.txt/*`, is now an error, and `file.txt/**/*` now copies the file.

