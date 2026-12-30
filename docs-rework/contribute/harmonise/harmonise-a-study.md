---
diataxis: how-to
tab: contribute
---

# How to harmonise a study

This guide explains how to take a study through a Harmonise run in three stages: **Read** its files, **Transform** them into a package of files for a template, and **Import** that package into ODM. You review the result of Read and of Transform before the next stage starts. For what stages, attempts and reviews are, see [About Harmonise](about-harmonise.md#stages-attempts-and-review).

## Prerequisites

- Membership of the **Curator** group.
- The **Study Creator** role, which Import needs to create the study in ODM. See [Assign and remove roles](../../admin/manage-users/assign-and-remove-roles.md).
- LLM credentials for a provider that uses the OpenAI API, saved on your Profile page. Transform needs one, and so does the entity schema that Read draws: with another provider, Read draws no entity schema, and the run cannot go on to Transform. See [Save your LLM credentials](save-your-llm-credentials.md#which-provider-to-choose).
- The study's raw files in a folder of the S3 storage your ODM instance is set up with.
- A run started on the study's folder. See [Start and finish a run](start-and-finish-a-run.md#start-a-run).

The run takes one stage at a time: while an attempt is in progress, the run takes no other until it ends. Each attempt can take from seconds to several minutes, as the run calls the LLM many times.

## The run page

The run page shows the three stages as cards, **Step 1 Read**, **Step 2 Transform** and **Step 3 Import**. Each card says where its stage is, for example **Running**, **Needs you**, **Done** or **Failed**, and what its latest attempt produced. The card that needs you holds the buttons, and the number of errors left to decide, or **Ready to approve** when there are none.

Above the cards, a bar shows the study the run harmonises, its title and its tags. Once Read has drawn an entity schema with a title, the bar shows that title, the study's accession, and the kind of data of each measurement. Once Transform has a result, the bar shows the study Transform made instead, with tags for the assay, the species, the samples' diseases and the source. Before either, the bar reads *Study: known after Read*.

Under the cards, the **Review** panel lists the **Findings** of the stage the run is at, errors first. Beside it, three supporting views show the data:

| View | What it shows |
| --- | --- |
| **Source data** | The files of the folder, the blocks Read found in each, such as a table or a sheet, and the first lines of each file and block. A **Matrix** block has labelled rows as well as labelled columns: its first column, the row labels, is shaded like its header row. |
| **Entity schema** | A diagram of the study's entities, the study, its samples, the entities between them and the measurements, and the id links between them. |
| **Harmonised data** | The package Transform wrote, with the first rows of each file and its row and column counts. A file of one row, such as `study.tsv`, shows as a record, a line per field with its value. Each file has a tab, except a measurement whose `data_<name>.tsv` and `metadata_<name>.tsv` are both in the package: they share one tab, with the metadata first, under a toggle, **Metadata** and its file name, that starts open, and the data table below it. **Hide columns empty in the preview** hides the columns of a table that have no values in those rows; on a record, **Hide fields empty in the preview** hides its empty fields. Available once Transform has a result. |

**Entity schema** is available once Read has drawn one. When Read could not draw it, the view is disabled and says why.

## Read the files

When you start a run with **New run**, you name the study's bucket and folder, and the run reads the folder by itself once its processing environment is ready. See [Start a run](start-and-finish-a-run.md#start-a-run).

Read stores the blocks of every file, then draws the study's entity schema from them.

1. Wait for the attempt, `extract-1`. If it failed, the **Extract** form opens with the bucket and the folder filled in: correct them, then click **Extract**.
2. Once the attempt has succeeded, the **Read** card shows how many files the folder has, and how many were read, failed, or have no reader for their format.

If every file failed, the attempt fails and the run page shows why. Start the extraction again, or, if you corrected files in the bucket, start a new run.

### Download the input files

Before Read reads the files, the run stores a copy of every file of the folder in ODM. If it cannot store one, the attempt fails, and its error names the file, for example *Failed to store the input file raw/samples.csv in ODM's storage: …*.

While the **Read** card is picked, and before any stage has a result, the run page lists the stored files below the **Review** panel and its supporting views: an **Input files** list for each Read attempt that stored files, newest first, headed by the attempt, such as `extract-1`, with its number of files and their total size. Each row has the file's path in the folder, its size and a **Download** link, and the file downloads under the last part of its path, for example `samples.csv`. Click the **Read** card to pick it.

- An attempt that failed, is still running, or was superseded keeps its list, marked **failed**, **running** or **superseded**. So you can download the files of a first Read that failed.
- The run stores a folder once: a rerun of Read on the same folder lists the same files.

## Review what Read found

Read's **Findings** are:

- each file that could not be read, as an error;
- why Read could not draw the entity schema, as an error;
- each issue of the entity schema: a warning when the run measured it on the ids, for example a link whose ids do not all match, or a note when the LLM raised it.

Check the files in **Source data** and the entities and their links in **Entity schema**, then do one of the following:

- **What Read found is right.** Click **Approve as it is** on the **Read** card. This starts Transform, to the template `public_studies`; see [Transform](#transform). After that, Read can no longer be rerun. **Approve as it is** is disabled while Read has no entity schema, as Transform needs one.
- **Something is wrong.** Write a comment on a finding, or click **Comment** on a file or a block in **Source data**. **My comments** lists your comments on files and blocks; a comment on a finding stays with the finding. Then click **Rerun with N changes**, which replaces **Approve as it is** once you have a comment. The run reads the copy of the folder it made before, as a new attempt, `extract-2`: to read files changed in the bucket since, start a new run.

!!! note
    ODM keeps your comments with the new attempt, but Read does not use them: it reads the files and draws the entity schema again without them.

## Transform

Transform writes the package for the template from the entity schema, in three parts: the study, the samples and the measurements. A part that fails is reported, and the others still write their files, but the measurements need the samples. The package has these files:

| File | What it holds |
| --- | --- |
| `study.tsv` | The study. |
| `samples.tsv` | The samples. |
| `libraries.tsv`, `preparations.tsv` | The libraries and preparations, when Transform decides the study needs them. |
| `data_<name>.tsv` | A measurement, as one matrix with a column per sample: for each kind of data, the measurement Transform ranks highest. |
| `metadata_<name>.tsv` | The metadata of that measurement, such as how it was processed. |

1. Wait until the attempt, `transform-1`, has succeeded. The **Transform** card shows the package's files, with the rows of the study, samples, libraries and preparations, and how many data and metadata files there are.
2. Read Transform's **Findings**: each part that failed, as an error; each measurement that the package leaves out, with why, as a warning; each issue Transform left open, as a note; and each column of the source data that the package leaves out, with why, as a note. Check the files in **Harmonised data**.
3. Click **Approve as it is** on the **Transform** card. This opens the Import stage; nothing is sent to the run yet.

Transform takes no comments. Once it has succeeded, the run takes no more Read attempts, and the run page offers no rerun of Transform: to get a different result, finish the run and start a new one.

If Transform failed, the run page shows why, and the **Transform** card offers **Try again**, which runs Transform again on the same Read attempt.

Your approval is kept on the page only: if you reload the page before you import, the run is back at Transform, and you approve it again.

### Download the package files

Once Transform has its result, with errors or not, the run stores every file it wrote into the package in ODM. A Transform that fails before its result stores nothing; one that fails later lists the files it stored. If the run cannot store a file, the attempt fails, and its error names the file, for example *Failed to store the Package file study.tsv in ODM's storage: …*.

While the **Transform** card is picked, the run page lists the stored files below the **Review** panel and its supporting views: a **Package files** list for each Transform attempt that stored files, newest first, with the same rows and marks as the **Input files** lists. Each file downloads in full, the files the import does not import included.

## Import into ODM

The Import stage shows the **Package to import**: every file of the package, with its entity, rows, columns and size, and a preview of the file you select. A file of one row, such as `study.tsv`, shows as a record, as in **Harmonised data**. Each file has its own preview here, the data and the metadata of a measurement included.

ODM imports `study.tsv` and `samples.tsv`, marked **to import into ODM** (**imported into ODM** once the import has succeeded), as you, as the study and its samples, linked to each other. It imports the files the run stored, exactly as the preview shows them: it does not build the package again, and makes no second copy of the files. The other files of the package are not imported: see [Download the package files](#download-the-package-files).

1. Click **Import into ODM**. ODM imports `study.tsv` and `samples.tsv`.
2. Wait until the attempt, `export-1`, has succeeded. **Import result** shows the study, with a link to it in ODM, and the rows of the files that went in. The package stays below it.
3. Click **Open in ODM** to check the study.

The import does not import expression data.

Once the import has succeeded, the run takes no more stages: a second import would import the study again.

If the import failed, the run page shows why, and **Import into ODM** runs it again. But an import that failed part-way may have imported the study, and perhaps the samples, already: its error then names them, for example *Import into ODM failed: … (imported before it: study GSF…)*. Before you import again, find what it names in ODM and delete it, or the new import imports a second study.

!!! note
    The import needs `study.tsv` and `samples.tsv`. If the study or the samples part of Transform failed, the package lacks one of them, and the import fails before it imports anything. The run page offers no rerun of Transform then: start a new run.

## Finish the run

ODM finishes the run itself once the import has succeeded. To end a run earlier, click **Cancel run**: see [Finish a run](start-and-finish-a-run.md#finish-a-run). The run's attempts, their reviews and your comments are kept for good.

## Later attempts

The run page shows the latest attempt of each stage. A rerun of Read is a new attempt: once it succeeds, it replaces the attempt before it, which ODM marks as superseded. An attempt that fails changes nothing: the attempt before it is still the one you review.

## Related

- [About Harmonise](about-harmonise.md#stages-attempts-and-review), what stages, attempts and reviews are.
- [Save your LLM credentials](save-your-llm-credentials.md), the credentials the stages call the LLM with.
- [How to run Harmonise via the API](../../odm-api/contribute/harmonise/how-to-run-harmonise-via-the-api.md), the same stages through the API.
