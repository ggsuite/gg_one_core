<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Start a task once the tasks it needs are done

## Motivation

- `runInParallel` ran tasks at the same time, but always started them in
  their order. A task could not start before every task in front of it
  had started
- Many tasks need the result of only some earlier tasks. One slow task
  in front held back fast tasks behind it that did not need it at all
- A caller that wanted "task 3 waits for task 0" had to run the tasks in
  rounds, one round after the other, and waited for the slowest task of
  each round
- The kernel should let a caller say which tasks a task needs, and start
  every task as soon as that is done

## Strategy

- Add an optional `dependencies` parameter to `runInParallel`: one list
  per task naming the earlier tasks it needs
- Keep everything else as it was: the limit `maxParallel`, the results in
  task order, the log that reads like a loop, the error handling
- A task may need only tasks before it. So the order of the tasks is
  always one in which they could run one after the other, and there can
  be no cycles
- Without `dependencies` nothing changes for existing callers

## Check the dependencies up front

- `dependencies` must hold exactly one entry per task, otherwise
  `runInParallel` throws an `ArgumentError`
- Each entry may name only tasks with a smaller index. A task that needs
  itself, a later task or an index out of range is rejected with an
  `ArgumentError`
- Both checks run before any task starts, so a wrong call never leaves
  half of its work done

## Start tasks when they are ready

- The run now remembers which tasks have started, not only which have
  finished
- Each time a task finishes, the run walks over the tasks not started
  yet, in their order, and starts those whose needed tasks all finished
  without an error, up to `maxParallel`
- Example: task 0 is slow, task 1 is fast, task 2 needs task 1. Task 2
  starts as soon as task 1 is done, while task 0 is still running
- When more tasks are ready than slots are free, the earlier ones go
  first

## Logging and failures

- The log still follows the order of the tasks: what a later task logs
  is held back until all tasks before it are done, even if it finished
  first
- Once a task fails, no further task starts, whether its needed tasks are
  done or not
- A task that never starts no longer blocks the log: the run skips it,
  so the tasks that did run are still logged in order
- With `cancelOnError: true` all started tasks after the failed one are
  cancelled. These are no longer just a block of tasks right after it,
  since tasks start out of order. The run waits only for tasks before the
  failed one that actually started, not for tasks that never will

## Tests and docs

- New tests cover: starting as soon as the needed tasks are done, the
  `maxParallel` limit with tasks out of order, logging in task order,
  failing without starting further tasks, `cancelOnError` with tasks that
  never start, and both argument checks
- README and the doc comment of `runInParallel` describe the new
  parameter

## Open Points

- `dependencies` takes task indexes. A caller has to map its own items to
  indexes itself and keep them in an order in which every task comes
  after the tasks it needs
- A task whose needed task failed simply does not start; it gets no
  result and no error of its own. Only the error of the first failed task
  is reported
- Which tasks start first among the ready ones follows their index only,
  not how long they take. A critical-path order could finish sooner
