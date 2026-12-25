# Drafts

## Comment on moonrepo/moon#2887

Thanks for picking this up, we'd use it to decide how many CI jobs to start. I built the branch at 8bda0cc41 and tried it on a small workspace. Three things came up:

1. **It can drop a task that still needs to run.** `outputs_are_present` checks that the dependency's outputs exist, but they can be from a different hash, since `is_cached` doesn't restore anything.

   ```yaml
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

   - Put `B` in `src.txt` and run `writes`.
   - Put `A` in `src.txt` and run `consumes`.
   - Put `B` back and run `moon query tasks --exclude-cached`.

   `out.txt` still has `A`, so `consumes` matches its old run and both tasks are excluded. `moon run` then restores `writes` from the cache and executes `consumes`. Only trusting the outputs when `is_cached` returns `HydrateFrom::PreviousOutput` should fix it, since that's what a run checks before it reuses files on disk.

2. **Some cached tasks are never excluded.** A dependency with `cache: false` is recorded as `Passthrough` here, but a run records `Passed(hash)`. The dependent then gets a different hash, so the query keeps it even when `moon run` reports it as cached. From reading the code, `runInCI` has the opposite problem: `moon ci` records a dependency it turns off as `Passthrough`, but here it's hashed. I haven't run that one.

3. **Tasks are hashed and looked up one at a time.** With dependencies included, that's a long list in a large monorepo. Could tasks that don't depend on each other be checked concurrently?
