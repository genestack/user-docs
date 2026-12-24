---
diataxis: explanation
tab: contribute
---

# Run lifecycle

A Harmonise run goes through a fixed set of states, from when you start it to when it is over. The run page shows the current one as its **Status**, with the times it was **Created**, **Ready** and **Finished**. This page explains each state so that you can tell what a run is doing and why it ended as it did. The Harmonise page's list of runs shows a status of its own, read from these states and the run's steps: see [Find a run again](start-and-finish-a-run.md#find-a-run-again).

For what a run is, see [About Harmonise](about-harmonise.md).

## States

| State | Meaning |
| --- | --- |
| `PENDING` | The run has started, and its processing environment is being set up, until its first Read starts. It cannot take steps yet. |
| `READY` | The run is waiting for your next step. |
| `RUNNING` | The run is taking a step, or has one queued to start. |
| `FINISHING` | The run was finished, by you or by ODM after its import. It completes the step in progress, then shuts down. |
| `FINISHED` | The run shut down after it was finished. Final. |
| `FAILED` | The run ended before it could shut down cleanly. Final. |

For a normal run the order is `PENDING` → `RUNNING` → `READY` → `RUNNING` → … → `FINISHING` → `FINISHED`.

```mermaid
stateDiagram-v2
    [*] --> PENDING: Start run
    PENDING --> RUNNING: the first Read starts
    READY --> RUNNING: a step starts
    RUNNING --> READY: no step left
    PENDING --> FINISHED: Cancel run
    PENDING --> FINISHING: Cancel run, environment ready
    READY --> FINISHING: Cancel run
    RUNNING --> FINISHING: Cancel run
    RUNNING --> FINISHING: import succeeded, ODM finishes the run
    FINISHING --> FINISHED: shut down
    PENDING --> FAILED
    READY --> FAILED
    RUNNING --> FAILED
    FINISHING --> FAILED
    FINISHED --> [*]
    FAILED --> [*]
```

## Starting: PENDING

A new run is `PENDING` while ODM sets up its processing environment and until the run has started its first Read. Steps are refused until then. While the run waits, its status says why, for example `Unschedulable` for a moment while its storage is set up, then `ContainerCreating` while the environment starts. A run that stays `PENDING` with a reason such as `ErrImagePull` or `Unschedulable` cannot start: finish it, and let your administrator know.

## Working: READY and RUNNING

The run is `RUNNING` while it takes a step, its first Read to start with, and `READY` while it waits for one. It takes the steps you ask for one at a time, in the order you asked for them. A check of your LLM key you ask for while another step is in progress waits for its turn. Each step is listed on the run page with its own status:

| Step status | Meaning |
| --- | --- |
| `PENDING` | The step waits for its turn. |
| `RUNNING` | The run is taking the step. |
| `SUCCEEDED` | The step completed. |
| `FAILED` | The step did not complete; the run page shows why. |
| `SKIPPED` | The step never ran, because the run was finished, or failed, before its turn. |

A step that fails does not end the run: the run goes on to the next step, or waits for one.

The stages of a run, Read, Transform and Import (the steps `extract`, `transform` and `export`), do not wait for their turn: the run takes one only when it is `READY`, with no step waiting or in progress, and starts it at once. One you ask for just as the run takes another step is refused: ask for it again. For the stages and their review, see [About Harmonise](about-harmonise.md#stages-attempts-and-review).

While the run's processing environment does not answer ODM, the run page shows the run as ODM last stored it, and a step, or **Cancel run**, is refused: ask for it again later.

Each run has storage of its own for the files it works on, of a size your administrator sets, and it is deleted once the run is over. The files you download from the run page, the input files of a Read attempt and the package files of a Transform attempt, are copies the run stored in ODM: they stay once the run is over. A step that runs out of that storage fails with an error that starts `No space left` and says how much the run has. If your steps need more, let your administrator know.

## Finishing: FINISHING and FINISHED

Finishing is the only way to end a run. The run page's **Cancel run** button finishes it, and ODM finishes a run itself once its import succeeded. When you finish a run, it becomes `FINISHING`: the step in progress runs to its end, the steps that have not started are `SKIPPED`, and the run shuts down, which the run page lists as its last step, `shutdown`. Once its processing environment has stopped and been removed, the run is `FINISHED`. Finishing a run again, or a run that is over, changes nothing.

A run you finish while its processing environment is still being set up has nothing to shut down: the run is `FINISHED` at once, with the reason `Finished before its Pod was ready`, and its processing environment is removed.

## Failure: FAILED

A run is `FAILED` when it ends before it can shut down cleanly:

- its processing environment stopped unexpectedly, or was gone;
- it reached its time limit;
- its shutdown failed;
- its processing environment reported something ODM does not accept.

A failed run keeps its record, with the steps it took and their results. Steps it had not started are `SKIPPED`.

## Time limit

A run is bounded in time, from when its processing environment starts: 7 days, unless your administrator set another limit. The limit covers the whole run, including a step that never ends: a run still open when it is reached is `FAILED`. Cancel a run you are done with before its import.

## Related

- [About Harmonise](about-harmonise.md), what a run is.
- [Start and finish a run](start-and-finish-a-run.md), the steps to start a run and to finish it.
- [Harmonisation API reference](../../odm-api/contribute/harmonise/harmonisation-api-reference.md), the same states as the API returns them.
