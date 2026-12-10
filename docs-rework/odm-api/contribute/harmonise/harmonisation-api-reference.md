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
| `POST /api/v1/harmonisation/runs` | Curators | Starts a run on the folder its body names, with your LLM credentials | `201`, the run |
| `GET /api/v1/harmonisation/runs/{id}` | Curators | Reads a run you started | `200`, the run |
| `POST /api/v1/harmonisation/runs/{id}/steps` | Curators | Queues a `list-files` step | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/upload` | Curators | Queues an `upload-to-odm` step | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/check-llm` | Curators | Queues a `check-llm` step | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/extract` | Curators | Starts an `extract` step: the first extraction again after it failed, or changes to the latest one | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/transform` | Curators | Starts a `transform` step: approves the latest extraction, or changes to the latest transformation | `201`, the step |
| `POST /api/v1/harmonisation/runs/{id}/export` | Curators | Starts an `export` step: approves the latest transformation | `201`, the step |
| `GET /api/v1/harmonisation/runs/{id}/steps/{stepId}/review` | Curators | Reads the review payload of an `extract` or a `transform` step | `200`, the [review](#review) |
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
| `400 Bad Request` | A run id that is not a number, or an invalid body, such as a run start without `bucket` or `path`, with a blank one, or with a bucket that is not a valid S3 bucket name; a first extraction without `path`, or with a blank one; a first transformation without `templateId`; or feedback outside its [limits](#feedback). See each endpoint in Swagger. |
| `401 Unauthorized` | No valid token. |
| `403 Forbidden` | Not a Curator, or, to change providers, not a Harmonisation Administrator. |
| `404 Not Found` | No run with this id that you started, no step with this id in it, a step without a review payload, no credentials saved, or no provider with this id. |
| `409 Conflict` | Starting a run without usable LLM credentials; a step on a run that cannot take one now, because it is not ready yet or is finishing or over; an upload before any listing found files; a phase the run cannot take now (see [Phases](#phases)); adding a provider whose id is in use. |
| `503 Service Unavailable` | The cluster the runs' processing environments run on, or the database that keeps their history, cannot be reached. Retry later. |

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
| `connected` | Whether the run's processing environment is connected to ODM now; `false` once the run is over. |
| `steps` | The [steps](#steps) you asked for, in order, and `shutdown` last once the run shuts down. |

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
| `keys` | The files an `upload-to-odm` step uploads. |
| `upload` | What an `upload-to-odm` or an `export` step imported into ODM: `studyAccession`, `sampleGroupAccession` and `expressionGroupAccessions`, empty for an export. |
| `templateId` | The template a `transform` step harmonises to. |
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

The body of `POST /api/v1/harmonisation/runs/{id}/steps` is optional: `bucket`, the run's `bucket` when absent, and `path`, a folder in the bucket, the whole bucket when absent.

### Phases

`extract`, `transform` and `export` are accepted only when the run is `READY` with no step queued or running, and in this order:

| Where the run is | Approve | Request changes |
| --- | --- | --- |
| No successful extraction: ODM queues `extract-1` itself once the run is `READY` | `POST .../extract` with `path`, only if `extract-1` failed | — |
| An extraction succeeded, no transformation yet | `POST .../transform` with `templateId` | `POST .../extract` with `feedback` on the latest extraction |
| A transformation succeeded, no export yet | `POST .../export` | `POST .../transform` with `feedback` on the latest transformation |
| An export succeeded | No more phases: ODM finishes the run itself | — |

Anything else is refused with `409 Conflict`. A failed export does not count: another can be asked for. `list-files`, `upload-to-odm` and `check-llm` keep their own rules. An extraction with `feedback` keeps the bucket and path of the attempt it revises unless it gives others, and a blank `path` (`""` or `/`) keeps the revised attempt's folder too; a transformation with `feedback` keeps its extraction and template.

### Feedback

| Field | Description |
| --- | --- |
| `attemptStepId` | Required. The attempt reviewed: the latest successful step of the same phase. |
| `comments` | Required. 1 to 100 comments, each with a `comment`, 1 to 4000 characters, and an optional `context`, at most 500 characters, such as `object:samples` or `field:Sample.Disease`. |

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
| `payload` | The JSON object the run produced for review, a bounded summary of the attempt: for an extraction, its files, how it read them, the objects extracted and the findings; for a transformation, its plan, how it ran, the entities, the lineage of their fields and the findings. |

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
