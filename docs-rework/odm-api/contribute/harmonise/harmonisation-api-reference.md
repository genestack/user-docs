---
diataxis: reference
tab: odm-api
---

# Harmonisation API reference

Every endpoint of the Harmonisation API, and the fields and values of what it returns. For the concepts, see [About the Harmonisation API](about-the-harmonisation-api.md). The full specification, where you can also try the calls, is the [Harmonisation API in Swagger](/swagger/?urls.primaryName=harmonisation).

Times are ISO 8601, in UTC.

## Endpoints

| Method and path | Who | Does | Returns |
| --- | --- | --- | --- |
| `GET /api/v1/harmonisation/runs` | Curators | Lists the runs you started, newest first, those that are over included | `200`, runs without the files their steps found |
| `POST /api/v1/harmonisation/runs` | Curators | Starts a run on the folder and the template its body names, with your LLM credentials | `201`, the run |
| `GET /api/v1/harmonisation/runs/{id}` | Curators | Reads a run you started | `200`, the run |
| `POST /api/v1/harmonisation/runs/{id}/steps` | Curators | Queues a `list-files` step | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/upload` | Curators | Queues an `upload-to-odm` step | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/check-llm` | Curators | Queues a `check-llm` step | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/extract` | Curators | Starts an `extract` step, Read: the first extraction again after it failed, or a rerun of the latest one with comments | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/transform` | Curators | Starts a `transform` step: approves the latest extraction, or reruns the latest transformation with comments | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/export` | Curators | Starts an `export` step, Import: approves the latest transformation | `201`, the step |
| `GET /api/v1/harmonisation/runs/{id}/steps/{stepId}/review` | Curators | Reads the review payload of an `extract` or a `transform` step | `200`, the [review](#review) |
| `GET /api/v1/harmonisation/runs/{id}/steps/{stepId}/entity-schema` | Curators | Reads the entity schema page of an `extract` step | `200`, the [entity schema page](#entity-schema-page), `text/html` |
| `GET /api/v1/harmonisation/runs/{id}/files/{fileId}` | Curators | Downloads a file an `extract` or a `transform` step of the run stored, also once the run is over | `200`, the [file](#stored-files), `application/octet-stream` |
| `POST /api/v1/harmonisation/runs/{id}/finish` | Curators | Finishes a run. ODM also finishes a run once its export succeeded | `200`, the run |
| `GET /api/v1/harmonisation/llm-credentials` | Curators | Reads your credentials, without the key | `200`, the credentials |
| `PUT /api/v1/harmonisation/llm-credentials` | Curators | Saves your credentials, replacing any saved before | `200`, the credentials |
| `DELETE /api/v1/harmonisation/llm-credentials` | Curators | Deletes your credentials | `204` |
| `GET /api/v1/harmonisation/llm-providers` | Curators and Harmonisation Administrators | Lists the providers, ordered by name | `200`, providers |
| `POST /api/v1/harmonisation/llm-providers` | Harmonisation Administrators | Adds a provider | `201`, the provider |
| `PUT /api/v1/harmonisation/llm-providers/{id}` | Harmonisation Administrators | Replaces a provider's name, API, base URL and models | `200`, the provider |
| `DELETE /api/v1/harmonisation/llm-providers/{id}` | Harmonisation Administrators | Removes a provider and its models | `204` |

A run's `{id}` is its number. There is no endpoint to delete a run. Finishing is how a run is ended or cancelled.

## Errors

| Status | When |
| --- | --- |
| `400 Bad Request` | A run id or a file id that is not a number, or an invalid body, such as a run start without `bucket` or `path`, with a blank one, with a bucket that is not a valid S3 bucket name, with a blank `templateId` or one that names no template you can read, or without `templateId` when the organisation has no default template; a first extraction without `path`, or with a blank one; or feedback outside its [limits](#feedback). See each endpoint in Swagger. |
| `401 Unauthorized` | No valid token. |
| `403 Forbidden` | Not a Curator, or, to change providers, not a Harmonisation Administrator. |
| `404 Not Found` | No run with this id that you started, no step with this id in it, a step without a review payload, an extract step without an entity schema page, no file with this id that a step of the run stored, a stored file ODM's storage no longer has, no credentials saved, or no provider with this id. |
| `409 Conflict` | Starting a run without usable LLM credentials; a step on a run that cannot take one now, because it is not ready yet or is finishing or over; an upload before any listing found files; a phase the run cannot take now (see [Phases](#phases)); adding a provider whose id is in use. |
| `503 Service Unavailable` | The cluster the runs' processing environments run on, or the database that keeps their history, cannot be reached. A file download answers it only when the database or ODM's storage cannot be reached. Retry later. |

## Run

| Field | Description |
| --- | --- |
| `id` | The run's number: 1, 2, 3, … in the order runs start, across the instance. A start that failed may leave a gap. |
| `status` | One of the [run statuses](#run-statuses). |
| `startedBy` | Email of the Curator who started the run, the only user who sees and steers it. |
| `createdAt` | When the run started. |
| `readyAt` | When the run first became ready to take steps. |
| `finishedAt` | When the run ended; set once it is `FINISHED` or `FAILED`. |
| `exitCode` | Exit code of the run's process; `0` after a clean finish. Absent if it never ran. |
| `reason` | Why the run waits, failed or ended as it did, for example `ErrImagePull` or `Finished before its Pod was ready`. |
| `bucket`, `path` | The folder the run was started on: its bucket and the folder in it. ODM extracts it as `extract-1` once the run is `READY`. A `list-files` step or a first extraction reads `bucket` when it names none; an extraction with `feedback` reads the bucket of the attempt it revises. `bucket` is absent on runs started before runs named a bucket. |
| `templateId` | The accession of the ODM metadata template the run harmonises to: the one the start named, or the organisation's default when it named none. Every `transform` step of the run writes the package for it. Absent on runs started before runs had a template. |
| `templateName` | The template's name when the run started. Absent on runs started before runs had a template. |
| `connected` | Whether the run's processing environment is connected to ODM now; `false` once the run is over. |
| `steps` | The [steps](#steps) you asked for, in order, and `shutdown` last once the run shuts down. |
| `study` | The study the run harmonises, its `title` and its `tags`, as ODM read them from a review payload when it arrived. Absent until an `extract` step has sent an entity schema with a `title`, and on runs read before this version. |

ODM sets `study` from two sources:

- **The latest extraction**, once an `extract` step sends an entity schema with a `title`. `title` is the entity schema's `title`. `tags` are the entity schema's `accession`, then the ODM `data_class` of each measurement, each once, in the entity schema's order.
- **The latest transformation**, once a `transform` step sends its review payload. This replaces the extraction's study, and no later extraction replaces it. `title` is the package's `Study Title`, or `Untitled study` when the package gives none. `tags` are what the package says of the study, in this order, each only when the package gives it:
    1. The assay: `Assay Type` of the libraries, preparations or samples, for example `RNA-Seq`.
    2. The species: `Species` of the samples, for example `Homo sapiens`.
    3. The diseases of the samples, as `A vs B`, at most three, then how many others, for example `psoriasis vs healthy`.
    4. The source: `Study Source` and `Study Source ID`, for example `GEO GSE127696`.

### Run statuses

| Status | Meaning |
| --- | --- |
| `PENDING` | The run has started, and its processing environment is being set up. Steps are refused. |
| `READY` | The run waits for a step. |
| `RUNNING` | The run is taking a step. |
| `FINISHING` | The run was finished, and completes the step in progress before it shuts down. |
| `FINISHED` | The run shut down after it was finished. Final. |
| `FAILED` | The run's processing environment stopped, reached its time limit or failed to shut down, or ODM restarted while the run was open. Final. |

See [Run lifecycle](../../../contribute/harmonise/run-lifecycle.md) for how a run moves between them.

## Steps

!!! note
    The step actions other than `shutdown` are early versions and may change as Harmonise develops.

| Field | Description |
| --- | --- |
| `id` | Unique within the run: `list-files-1`, `upload-to-odm-1`, `check-llm-1`, `extract-1`, `transform-1`, `export-1`, … and `shutdown`. |
| `action` | `list-files`, `upload-to-odm`, `check-llm`, `extract`, `transform`, `export` or `shutdown`. |
| `status` | One of the [step statuses](#step-statuses). |
| `startedAt`, `finishedAt` | When the step started and ended. |
| `error` | Why the step failed. |
| `failure` | For a failed step that called the LLM, its [cause](#llm-failures), where the run can tell it. |
| `bucket`, `path` | What a `list-files` or an `extract` step reads, or the listing an `upload-to-odm` step uploads. |
| `files` | What a `list-files` step found: each file's `key`, `size` in bytes and `lastModified`. Absent in run lists. |
| `storedFiles` | The files an `extract` or a `transform` step stored in ODM, each with its `path`, `fileId` and `size`: see [Stored files](#stored-files). Empty until the step has stored any; absent for other steps and in run lists. |
| `keys` | The files an `upload-to-odm` step uploads. |
| `upload` | What an `upload-to-odm` or an `export` step imported into ODM: `studyAccession`, `sampleGroupAccession` and `expressionGroupAccessions`, empty for an export. |
| `basedOn` | The attempt a `transform` or an `export` step is built on: the one approved, for example `extract-2`. |
| `revises` | The attempt of the same phase an `extract` or a `transform` step revises; absent for the first attempt of a phase. |
| `feedback` | The comments a revising step carries: `attemptStepId` and `comments`. Absent in run lists. |
| `reviewKind` | `extraction` or `transformation`, once the step has a review payload. |
| `review` | For a successful `extract` or `transform` step: `AWAITING`, nothing asked on it yet; `APPROVED`, a later step is built on it; `CHANGES_REQUESTED`, a later step's feedback names it. When both happened, the latest counts. |
| `superseded` | `true` for an `extract` or a `transform` step once a later attempt of its phase has succeeded. Nothing can be built on it or comment on it. |

What `POST /api/v1/harmonisation/runs` takes:

| Field | Description |
| --- | --- |
| `bucket` | Required. The bucket of the folder. Blank, or not a valid S3 bucket name, is refused with `400 Bad Request`. |
| `path` | Required. The folder of the study's files in the bucket. Blank (`""` or `/`) is refused with `400 Bad Request`. |
| `templateId` | Optional. The accession of the template the run harmonises to, one of those `GET /api/v1/templates` lists: see [How to read templates through the REST API](../templates/read-templates.md). The organisation's default template when absent. Blank, a template that does not exist or you cannot read, or no `templateId` when the organisation has no default template, is refused with `400 Bad Request`, and no run is created. |

The run reads its template from ODM once, as it starts, and keeps that copy to its end: a change to the template in ODM applies to the runs started after. A run that cannot read it is `FAILED` before it is ready, with `exitCode` `3` and a `reason` that gives the cause, for example `Cannot read template GSF000123 from ODM: HTTP 404: ...`.

The body of `POST /api/v1/harmonisation/runs/{id}/steps` is optional: `bucket`, the run's `bucket` when absent, and `path`, a folder in the bucket, the whole bucket when absent.

### Phases

`extract`, `transform` and `export` are accepted only when the run is `READY` with no step queued or running, and in this order:

| Where the run is | Approve | Rerun with `feedback` |
| --- | --- | --- |
| No successful extraction: ODM queues `extract-1` itself once the run is `READY` | `POST .../extract` with `path`, only if `extract-1` failed | — |
| An extraction succeeded, no transformation yet | `POST .../transform`, its body `{}` | `POST .../extract` with `feedback` on the latest extraction |
| A transformation succeeded, no export yet | `POST .../export` | `POST .../transform` with `feedback` on the latest transformation: the UI does not offer it |
| An export succeeded | No more phases: ODM finishes the run itself | — |

Anything else is refused with `409 Conflict`. A failed export does not count: another can be asked for. `list-files`, `upload-to-odm` and `check-llm` keep their own rules. An extraction with `feedback` keeps the bucket and path of the attempt it revises unless it gives others, and a blank `path` (`""` or `/`) keeps the revised attempt's folder too; a transformation with `feedback` keeps its extraction. Every transformation is to the run's template.

### Feedback

| Field | Description |
| --- | --- |
| `attemptStepId` | Required. The attempt reviewed: the latest successful step of the same phase. |
| `comments` | Required. 1 to 100 comments, each with a `comment`, 1 to 4000 characters, and an optional `context`, at most 500 characters, such as `file:raw/samples.csv` or `entity_schema`. |

ODM keeps the feedback with the step, and the run does not use it: an `extract` step with `feedback` reads the folder and draws the entity schema again, and a `transform` step with `feedback` runs Transform again on the same extraction, both without the comments.

### Step statuses

| Status | Meaning |
| --- | --- |
| `PENDING` | The step waits for its turn. |
| `RUNNING` | The run is taking the step. |
| `SUCCEEDED` | The step completed. |
| `FAILED` | The step did not complete, also when the run's processing environment failed while the step was sent to it. |
| `SKIPPED` | The step never ran, because the run was finished, or failed, before its turn. |

### LLM failures

| Failure | Cause |
| --- | --- |
| `LLM_KEY_REJECTED` | The provider refused the key. |
| `LLM_MODEL_UNAVAILABLE` | The provider does not know the model, or the key may not use it. |
| `LLM_UNREACHABLE` | No answer from the provider. |
| `LLM_KEY_MISSING` | The run's Curator had no usable credentials when it started. |
| `LLM_API_UNSUPPORTED` | The step needs an API the provider does not speak: `transform` needs `OPENAI`. |

A run keeps the credentials it started with: a key saved since applies to the next run.

## Review

What `GET /api/v1/harmonisation/runs/{id}/steps/{stepId}/review` returns. It never changes once the step has it.

| Field | Description |
| --- | --- |
| `stepId` | The step. |
| `kind` | `extraction` or `transformation`: the format of `payload`. |
| `payload` | The JSON object the run produced for review, a bounded summary of the attempt, with `snake_case` keys. |

An `extraction` payload has the following fields:

| Field | Description |
| --- | --- |
| `data_path` | The folder read, `s3://<bucket>/<path>/`. |
| `file_count`, `block_count` | How many files the folder has, and how many blocks Read stored. `files` lists a bounded number of them. |
| `files` | Each file's `path`, `size`, first lines, and `blocks`: each block's `id`, `name`, `shape`, `reader` and a preview. |
| `failed` | The files that could not be read, by path. |
| `usage` | The tokens the LLM used. |
| `omitted` | What the summary left out to stay bounded. |
| `entity_schema` | The entity schema Read drew; `null` for an extraction made before Read drew one. See below. |

`entity_schema` has the following fields:

| Field | Description |
| --- | --- |
| `error` | Why Read drew no entity schema. A `transform` step on this extraction fails. |
| `title`, `accession` | The study's title and accession, as the entity schema reads them. |
| `entities` | Each entity: its `id`, its `kind`, `study`, `sample`, `intermediate` or `measurement`, its `name`, its `blocks`, the key of its ids, `id_key`, a measurement's ODM `data_class`, and the `reason`. |
| `links` | Each id link between two entities: `source` and `target`, their keys, the `reason`, and what the run measured on the ids: `confirmed`, `true` when every source id is in the target, `coverage`, the share of source ids found in the target, and `target_coverage`, the share of target ids found in the source. |
| `unlinked`, `unplaced` | The entities left without a link, and the blocks left without an entity, each with a `reason`. |
| `issues` | What the entity schema leaves open: each issue's `source`, `model` when the LLM raised it or `code` when the run measured it, its `kind`, what it is `about`, and a `description`. |
| `files_without_blocks` | The files in which Read found no block. |
| `html` | The [entity schema page](#entity-schema-page); empty when `error` is set. |
| `usage` | The LLM, its tokens and the time it took. |

A `transformation` payload has `version` `2`. A transformation made before this version has no `version`, and another format. A version 2 payload has the following fields:

| Field | Description |
| --- | --- |
| `version` | `2`. |
| `template_id` | The template the package is for. |
| `files` | Every file of the package, `study.tsv` and `samples.tsv` first: its `name`, its `entity`, `study`, `samples`, `libraries`, `preparations`, `data`, `metadata` or `other`, `imported`, `true` for the files the `export` step imports into ODM and `false` for those it does not import, its `size` in bytes, `row_count` and `column_count`, and a preview: the first 200 `columns` and the first 50 `rows`, each cell cut to 200 characters. |
| `errors` | Each part of Transform that failed, its `path`, `study`, `samples` or `measurements`, and its `message`. The other parts still wrote their files. |
| `dropped` | Each column of the source data the package leaves out: its `block`, its `column` and the `reason`. |
| `measurements` | Each measurement entity of the entity schema, linked or not: its id, `measurement`, its ODM `data_class`, `written`, `true` when its data file is in the package, that `file`, `data_<name>.tsv`, and the `reason` it was written or skipped. |
| `issues` | What Transform left open: each issue's `path`, `study`, `samples` or `measurements`, and its `description`. |
| `plan_yaml` | The plan Transform made for the samples, in YAML, cut to 200,000 characters; empty when the samples part failed before it made one. |
| `usage` | The LLM, its tokens and the time it took. |
| `omitted` | What the summary left out to stay bounded. |

The `export` step imports the `study.tsv` and `samples.tsv` of `files` exactly as the transformation wrote them. The `transform` step's `storedFiles` holds the files of the package in full, to download: see [Stored files](#stored-files).

### Entity schema page

What `GET /api/v1/harmonisation/runs/{id}/steps/{stepId}/entity-schema` returns: `entity_schema.html` of an `extract` step's review payload, a self-contained HTML page that draws the study's entities and the id links between them. It has its script and styles inline, and loads nothing from the network. It never changes once the step has its review payload.

ODM serves it as `text/html; charset=utf-8`, with `X-Content-Type-Options: nosniff` and a `Content-Security-Policy` of its own, `sandbox allow-scripts; default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:`, so that it can be shown in an `iframe` by its URL. It answers `404 Not Found` when the step is not an `extract` step, has no review payload, or has no entity schema, or when its `html` is empty, as it is when the entity schema has an `error`.

## Stored files

What a step's `storedFiles` lists, and what `GET /api/v1/harmonisation/runs/{id}/files/{fileId}` downloads. The run stores these files in ODM's internal storage, where they stay once its processing environment is gone. ODM never deletes them.

| Field | Description |
| --- | --- |
| `path` | The file's path, `/`-separated. For an `extract` step, its key relative to the folder the step read, for example `raw/samples.csv`. For a `transform` step, its path within the package, for example `study.tsv`. |
| `fileId` | The file's number in the run: 1, 2, 3, … in the order the run's steps stored files, and the `{fileId}` to download it with. It is not the file's id in ODM's storage, which the API does not return. |
| `size` | Size in bytes. |

Which files a step stores:

- **`extract`**: every file of the folder, before Read reads them, so a failed extraction has them too. The run stores a folder once: an extraction of a folder the run has read before lists the files stored then, with the same `fileId`s.
- **`transform`**: every file the attempt wrote into the package, once Transform has returned its result, with errors or not: `study.tsv`, `samples.tsv`, `libraries.tsv` and `preparations.tsv` when the study needs them, and each `data_<name>.tsv` and `metadata_<name>.tsv`. A transform that fails before its result stores nothing; one that fails later lists the files it stored.

A step adds files to `storedFiles` while it runs: read the list once the step has ended.

A step that cannot store a file fails, and its `error` names the file and the status the storage answered, for example `Failed to store the input file raw/samples.csv in ODM's storage: the storage service answered INTERNAL` or `Failed to store the Package file study.tsv in ODM's storage: the storage service answered INTERNAL`. Its `storedFiles` lists the files it stored before. The rest of the storage's answer can name the file's id in ODM's storage, so it is only in the run's technical log, where your administrator can read it.

The download returns the file's bytes as `application/octet-stream`, an attachment named after the last segment of `path`. It takes the same access as `GET /api/v1/harmonisation/runs/{id}`, and answers `404 Not Found` when no step of the run stored a file with this `fileId`, or when ODM's storage no longer has the file.

## LLM credentials

What `GET` and `PUT /api/v1/harmonisation/llm-credentials` return. ODM never returns the key.

| Field | Description |
| --- | --- |
| `provider` | Id of the provider. |
| `model` | The model. |
| `status` | `USABLE`: runs can start with them. `PROVIDER_REMOVED` or `MODEL_REMOVED`: a Harmonisation Administrator removed the provider or the model since, and no run can start until you choose again. |
| `updatedAt` | When you last saved them. |

What `PUT` takes:

| Field | Description |
| --- | --- |
| `provider` | Required. Id of a provider. |
| `model` | Required. One of that provider's models. |
| `apiKey` | Your key: 1 to 1024 printable ASCII characters, without spaces. Required with no credentials saved, or with another provider than the saved one; left out, the saved key stays. |

## LLM provider

| Field | Description |
| --- | --- |
| `id` | Chosen when the provider is added, and fixed after: lowercase letters, digits and hyphens, at most 64 characters. |
| `name` | The name Curators see, at most 128 characters. |
| `api` | The API runs speak to the provider: `ANTHROPIC`, or `OPENAI`, which also covers endpoints compatible with OpenAI's API. |
| `baseUrl` | The root of the provider's API: `https`, without a version, user info, query or fragment, for example `https://api.anthropic.com`. |
| `models` | At least one model, as the provider names them, in printable ASCII without spaces. Returned sorted. |
| `updatedAt` | Read-only. When the provider was last added or changed. |
