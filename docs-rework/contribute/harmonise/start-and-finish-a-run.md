---
diataxis: how-to
tab: contribute
---

# How to start and finish a run

This guide explains how to start a Harmonise run, how to finish it, and how to find it again once it is over. For what a run is and the states it goes through, see [About Harmonise](about-harmonise.md) and [Run lifecycle](run-lifecycle.md).

## Prerequisites

- Membership of the **Curator** group.
- The **Study Creator** role, as the run's import creates the study in ODM as you. See [Assign and remove roles](../../admin/manage-users/assign-and-remove-roles.md).
- LLM credentials that ODM can use, saved on your Profile page. See [Save your LLM credentials](save-your-llm-credentials.md).
- The name of the S3 bucket that holds the study's files. ODM reads only the buckets your administrator has set it up for.

## Start a run

1. Click the three-line menu at the top left of the Dashboard and select **Harmonise**. The page lists every run you started, by dataset folder: see [Find a run again](#find-a-run-again).
2. Click **New run**. The **New run** dialog opens.
3. In **Bucket**, enter the name of the bucket, for example `bio-test-data`.
4. In **Dataset folder**, enter the path of the folder that holds the study's files, within the bucket, for example `harmonisation-demo/GSE266358`.
5. Click **Start run**. The new run's page opens.
6. Wait while the run is **Starting**: ODM is setting up its processing environment. Once that is ready, the run reads the folder by itself, as its first attempt, `extract-1`.

**Start run** stays disabled until you enter a bucket and a folder. If **New run** is disabled, point at it to see why. Either you do not have the **Study Creator** role: ask your administrator for it. Or you have no LLM credentials ODM can use: follow the link to your Profile page and save them.

When you click **Start run**, ODM first checks your LLM credentials with their provider. If they no longer work, for example because your key has expired, no run starts, and the dialog says why: see [Check your key](save-your-llm-credentials.md#check-your-key).

If this first Read fails, the run page says why, and its **Extract** form opens with the bucket and the folder filled in: correct them and click **Extract**.

Between its start and its finish, the run takes a study through its stages, Read, Transform and Import: see [How to harmonise a study](harmonise-a-study.md).

## Finish a run

ODM finishes a run itself once its import has succeeded. Finish any other run once you are done with it. An open run keeps its processing environment, and fails when it reaches its time limit (see [Run lifecycle](run-lifecycle.md#time-limit)).

1. Open the run: select **Harmonise** in the three-line menu and click the run in the list.
2. Click **Cancel run**, at the top of the run's page. Its status becomes **Cancelled**, while the step in progress runs to its end, then the run shuts down.
3. Wait until the page shows when the run finished.

**Cancel run** is the only way to end a run that is not imported, and a step in progress always runs to its end. The Harmonise page lists a run that you finished before it imported a study as **Cancelled**.

## Find a run again

The Harmonise page lists every run you started, those that are over included. Runs are never deleted: click any row to open the run's page, with the latest attempt of each stage and its review as they were.

The list groups runs by dataset folder, the bucket and folder you named when you started the run. Each group shows the folder's name, its location, such as `s3://<bucket>/harmonisation-demo/GSE266358`, and how many runs it has. The group with the newest run comes first, and runs are newest first within a group. A group shows its 6 newest runs: click **Show N more runs** for the others, and **Show fewer runs** to hide them again.

Each run shows the following:

| Column | What it shows |
| --- | --- |
| Run ID | The run's number, for example *Run 42*. |
| Study Description | The study the run harmonises, its title and its tags, the same as the bar on the run page: from Read, then from Transform once it has a result. A dash before Read names a study. |
| Stage | Three segments, one per stage: **Read**, **Transformed** and **Imported**. A label says where the run is: *Starting the Pod* at first, *Now: …* while it works, *Waiting at: …* while it waits for you, *Stopped at: …* once it ended without an import, and *Imported* once it imported a study. |
| Status | Where the run stands, in six statuses: see the table below. Point at a status to see why the run has it. |
| Decisions | *1 decision required* while the run waits for you, *All clear* otherwise, and a dash for a run that is **Failed** or **Cancelled**. |
| Author | Who started the run. |
| Started | When the run started. |

The list reads a run's status from its state and its steps:

| Status | Meaning |
| --- | --- |
| Starting | The run is `PENDING`. |
| Running | A step is in progress. |
| Waiting for human | The run is `READY` and waits for your next step: review the latest attempt, or try again after a failed attempt. |
| Imported | An import (an `export` step) succeeded: the study is in ODM. The run may still be open, or have failed after the import. |
| Failed | The run is `FAILED`, without an import. |
| Cancelled | You finished the run, which is `FINISHING` or `FINISHED`, without an import. |

For the states behind these statuses, see [Run lifecycle](run-lifecycle.md#states).

## Related

- [Run lifecycle](run-lifecycle.md), the states a run goes through and why a run fails.
- [How to harmonise a study](harmonise-a-study.md), what to do with a run once it is ready.
- [Save your LLM credentials](save-your-llm-credentials.md), the credentials a run needs to start.
- [How to run Harmonise via the API](../../odm-api/contribute/harmonise/how-to-run-harmonise-via-the-api.md), the same steps through the API.
