# new: Balance `--job` partitions by dependency closure and task weight

Supersedes #2848, rebased onto v3 and reworked. Credit to
@yhdhaidong for the original closure and `ciWeight` idea; the `ciWeight` commit
carries a `Co-authored-by` trailer.

## Problem

`--job`/`--job-total` slice the affected targets into equal counts with
`div_ceil`. Then each job runs its slice plus every dependency of it. A job
that draws a few slow targets, or targets with large dependency trees, finishes
long after the others. Shared dependencies run again in every job whose slice
reaches them.

## Change

Three commits, each reviewable alone. The third is the one I'd most like your
opinion on and is easy to drop.

1. **Partition by closure and finish time** (`builder/shard.rs`,
   `assign_jobs`). Each candidate's cost is its closure: the target plus its
   dependencies that pass the CI check. Candidates are placed heaviest first on
   the job that keeps the slowest job's finish lowest. A closure member that a
   job already runs costs that job nothing, so targets that share dependencies
   end up together when that doesn't make the run finish later. Ties go to the
   job with less added work, then the fuller job, then the lower index. Every
   job computes the same placement, because candidates are placed in target
   order.
2. **`ciWeight` task option.** The relative cost of a task, default 1. A job's
   cost is the sum of the weights of the tasks it runs. A weight of 0 lets a
   cheap shared task, like a setup step, run in any number of jobs at no cost.
   Not part of the task hash.
3. **`--job-weights <file>` (`MOON_JOB_WEIGHTS`).** A JSON map of target, or
   `:task` for every project, to weight. Lookup order: the target entry, the
   `:task` entry, `ciWeight`, then 1. Keys that match no task are ignored, so a
   file generated from earlier runs survives renamed projects.

```json
{ "app:build": 120, ":test": 30 }
```

## Why a weights file

`ciWeight` covers a repo that can weigh a handful of task names. It doesn't
scale to weighing every target from recorded durations: that means writing
hundreds of `moon.yml` files and rewriting them as durations drift. In our
repo, `moon.yml` is also an input of image-build and e2e tasks, so each refresh
would invalidate those caches.

I considered three other places for the table:

- A `weights` block in the `--plan` file. `moon ci --plan` skips its
  all-tasks default when a plan is given (`ci.rs:22`), so a weights-only plan
  falls through to the target prompt. A `targets.jobs` plan also bypasses
  partitioning, and one `--plan` file can't hold both a weekly table and a
  per-run plan.
- A `.moon/workspace.yml` setting. More public surface, and still needs an
  override when the file comes from a CI artifact.
- `ciWeight` only. See the replay below: at 15 jobs, per-task-name weights
  give a slowest job 36% longer than a full table.

**Question:** are you happy with a CLI flag here, or would you rather the table
lived somewhere else (plan file, workspace config)? I'm glad to move it.

## Replay

I replayed the placement offline on our full CI graph (11,056 targets,
weights from recorded durations). A job's time is `max(sum / 4, longest task)`
for 4-way task concurrency.

| Placement | 4 jobs | 6 jobs | 15 jobs |
| --- | ---: | ---: | ---: |
| `div_ceil` slices (master) | 3671 s | 2607 s | 1374 s |
| This PR, all weights 1 | 2971 s | 2282 s | 1318 s |
| This PR, `:task` weights only | 3056 s | 2148 s | 1175 s |
| This PR, full `--job-weights` table | 2844 s | 1955 s | 862 s |

Slowest job, lower is better. With the full table, the slowest job is within
1 s of the mean at every job count. Work repeated across jobs stays close to
master: 5,519 task-seconds against 5,620 at 6 jobs. At 15 jobs it is 12% more
(10,342 against 9,230), for a slowest job 37% shorter. Pricing a job as `max(sum / 4, longest)` instead of the plain
sum was slightly worse at every count, so the PR keeps the sum.

The full table also beats the external scheduler we run today, which writes
`targets.jobs` plans: 1955 s against 1996 s at 6 jobs, and 862 s against 925 s
at 15.

## Tests

- `shard.rs` unit tests: weight balancing, shared dependencies placed together
  or repeated when that finishes sooner, empty jobs, determinism.
- Action graph: `partitions_by_ci_weight` (including a zero-weight setup task),
  `partitions_by_job_weights` (lookup order), and the existing partition tests.
- Config and task builder tests for `ciWeight`.
