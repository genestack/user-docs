---
diataxis: explanation
tab: contribute
---

# About Harmonise

Harmonise prepares the raw files of a study for ODM with the help of a large language model (LLM). It reads the study's files from the S3 storage your ODM instance is set up with, and writes what it produces into ODM as you. You work with Harmonise in runs: you start a run, steer it, and finish it when you are done.

!!! note "Harmonise is in development"
    Harmonise is an early version and will change. It does not yet import expression data.

## Runs

A run is one working session of Harmonise. When you start a run, ODM starts a processing environment for it, separate from ODM itself, and the run waits for your instructions. It takes them one at a time, in the order you give them: an instruction you give while another is in progress waits for its turn. Each instruction is a step of the run, and the run page lists them with their results.

A run stays open until it is finished: ODM finishes it once its import succeeded, and you finish it with **Cancel run**. A step, once started, runs to its end, and finishing a run waits for it. The Harmonise page lists a run finished without an import as **Cancelled**; see [Find a run again](start-and-finish-a-run.md#find-a-run-again). For the states a run goes through, see [Run lifecycle](run-lifecycle.md).

Each run harmonises the study to one ODM metadata template, which you choose when you start the run: see [Start a run](start-and-finish-a-run.md#start-a-run). The run reads the template from ODM as it starts and keeps that copy to its end, so a change to the template in ODM applies to the runs started after.

Runs are numbered 1, 2, 3, … in the order they start, across your ODM instance, and named by their number, for example *Run 42*. A run is yours: only the Curator who started it sees it and steers it.

## Stages, attempts and review

A run takes a study through three stages, in order. The API names them by their steps, `extract`, `transform` and `export`:

1. **Read** (`extract`) stores the blocks of each file of a folder in the storage, such as a table or a sheet, then draws the study's entity schema: its entities, the study, the samples, the entities between them and the measurements, and the id links between them.
2. **Transform** (`transform`) writes, from the entity schema, a package of files for the run's template: `study.tsv`, `samples.tsv`, and, when the study needs them, libraries, preparations, and the measurements with their metadata.
3. **Import** (`export`) imports the package's `study.tsv` and `samples.tsv` into ODM, exactly as Transform wrote them, as the study and its samples.

Each time a stage runs, it makes an **attempt**, a step of the run named after its API step and number, such as `extract-1` or `transform-1`. When a Read or a Transform attempt succeeds, you review what it produced on the run page:

- **Read**: approve it, which starts Transform, or rerun it with your comments, as a new attempt. ODM keeps the comments with the attempt, but Read does not use them.
- **Transform**: approve it, which opens the Import stage, where **Import into ODM** starts the import. Transform takes no comments.

The attempt you can act on is the latest successful attempt of the stage the run is at. Once a later attempt of the same stage succeeds, the earlier ones are **superseded**: they are kept, with their reviews, but nothing more can be built on them. An attempt that fails supersedes nothing: the one before it is still the one you review.

The API records where the review of each attempt stands, `AWAITING`, `APPROVED` or `CHANGES_REQUESTED`: see [the step fields](../../odm-api/contribute/harmonise/harmonisation-api-reference.md#steps).

### No going back

A run moves forward only. Once a transformation has succeeded, the run takes no more Read attempts, and the run page offers no rerun of Transform: to get a different result, start a new run. A transformation that failed can be tried again. Once an import has succeeded, the run takes no more stages, and no second import: ODM finishes the run after the import.

Read and Transform call the LLM through the OpenAI API. Read reads most file formats without it, but xlsx, docx and PDF files and the entity schema need it, and Transform needs the entity schema. So with a provider that does not use the OpenAI API, Read draws no entity schema, and the run cannot go on to Transform. See [Save your LLM credentials](save-your-llm-credentials.md#which-provider-to-choose).

For the steps, see [How to harmonise a study](harmonise-a-study.md).

## A run works as you

When you start a run, ODM creates an API token for you, named `Harmonise-<run number>`, and the run calls ODM with it. Whatever a run reads or writes in ODM, it does with your permissions, and whatever it creates is yours, as if you had done it yourself: the study and samples an import brings into ODM are yours. The token is listed among your API tokens on your Profile page while the run is open, and ODM deletes it once the run is over.

## The LLM and your key

A run calls an LLM with your own API key, for a provider and a model you choose on your Profile page. The calls go from the run straight to the provider, so the provider bills them to your account with it. Which providers and models you can choose from is up to a user with the **Harmonisation Administrator** role; see [Manage LLM providers](../../admin/manage-users/manage-llm-providers.md).

You cannot start a run until you have saved credentials that ODM can use. A run takes your credentials as they are when it starts and keeps them to its end: credentials you save later apply to your next run. ODM never shows your key again once it is saved. See [Save your LLM credentials](save-your-llm-credentials.md).

## Runs are kept

A run is never deleted. ODM keeps its record for good: its status and times, the steps you asked for and their results, every attempt with what you reviewed and the comments you made, and who asked for what and when. It also keeps the files the run stored: a copy of each file a Read attempt read, and every file of the package a Transform attempt wrote, which you can download from the run page. Once a run is over and its processing environment is gone, its page reads as it did, and the Harmonise page still lists it.

The run's own technical log is not shown in ODM: it goes to the logs of the cluster ODM runs on, where your administrator can read it.

## Related

- [Run lifecycle](run-lifecycle.md), the states a run goes through.
- [How to harmonise a study](harmonise-a-study.md), the stages step by step.
- [Start and finish a run](start-and-finish-a-run.md), the steps to start a run and to finish it.
- [Save your LLM credentials](save-your-llm-credentials.md), the credentials every run needs.
- [About the Harmonisation API](../../odm-api/contribute/harmonise/about-the-harmonisation-api.md), the same operations through the API.
