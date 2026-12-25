# Drafts

## Reply on moonrepo/moon#2887

Thanks for the quick turnaround! I rebuilt at 46d275103 and reran my cases. The `cache: false` and `runInCI` ones now match a real run, and so do version ranges with the default setup.

The stale outputs fix still misses one case: when the dependency isn't cached. `dependencies_are_determined` only rejects the files on disk if the dependency was a hit (`cached.contains(..) && !outputs_reusable.contains(..)`). For a miss, it only checks that they exist. With the same example:

- Put `A` in `p/src.txt` and run `moon run p:consumes`.
- Put `C` in `p/src.txt` and run `moon query tasks --exclude-cached`.

The query keeps `writes` but excludes `consumes`, because it's hashed with the `out.txt` from `A`. `moon run p:consumes` then executes both. If I delete the outputs first, the query keeps both.

I think the `cached` check can go: with the `outputs` strategy, keep the dependent unless the dependency was `HydrateFrom::PreviousOutput`. Dependencies that a run leaves out (`runInCI`, another OS) are the exception, since nothing rewrites their files.

One more on version ranges: with `MOON_TOOLCHAIN_FORCE_GLOBALS` or `MOON_SKIP_SETUP_TOOLCHAIN` set, a run skips the toolchain setup and hashes the range as written, but the query always resolves it. With `node` at `~22.12` and either variable set to `true`, a task that `moon run` reports as cached is still kept.

And a small thing from reading the code: each task clones both sets while holding the lock, which could add up with thousands of tasks. Dependencies always finish in an earlier wave, so one snapshot per wave would do.

I can't approve PRs here, so this needs a review from @milesj. The CI workflows are also waiting for a maintainer to approve them.
