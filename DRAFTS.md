# Drafts

## Comment on moonrepo/moon#2887

Thanks for picking this up, we'd use it to decide how many CI jobs to start. I built the branch at 8bda0cc41 and tried it on a small workspace. Three things came up:

1. **It can drop a task that still needs to run.** `outputs_are_present` checks that the dependency's outputs exist, but they can be from a different hash, since `is_cached` doesn't restore anything. To reproduce, in a git repo with a project `p`:

   ```yaml
   # p/moon.yml
   tasks:
     writes:
       command: cp src.txt out.txt
       inputs: ['src.txt']
       outputs: ['out.txt']
     consumes:
       command: cp out.txt final.txt
       inputs: []
       outputs: ['final.txt']
       deps:
         - target: '~:writes'
           cacheStrategy: outputs
   ```

   - Put `B` in `p/src.txt` and run `moon run p:writes`.
   - Put `A` in `p/src.txt` and run `moon run p:consumes`.
   - Put `B` back and run `moon query tasks --exclude-cached`.

   `out.txt` still has `A`, so `consumes` matches its old run and is excluded along with `writes`. But `moon run p:consumes` restores `writes` from the cache and then executes `consumes`. Only trusting the dependency's outputs when its `is_cached` returned `HydrateFrom::PreviousOutput` should fix it, since that's what a run checks before it reuses files on disk.

2. **Some dependencies get a different state than in a run.** This matters when the dependent uses the `hash` strategy, which is the default if the dependency has outputs.

   - `cache: false` is recorded as `Passthrough` here, but a run records `Passed(hash)`. The dependent is always kept, even when `moon run` reports it as cached.
   - `runInCI: skip` is the reverse. With `CI=true`, a run records `Passthrough`, but here the dependency is hashed. A dependent cached by an earlier CI run is kept. One cached by a local run, where the dependency did run, is excluded even though CI still executes it.

3. **Tasks are hashed and looked up one at a time.** With dependencies included, that's a long list in a large monorepo. I haven't measured it, but could tasks that don't depend on each other be checked concurrently?
