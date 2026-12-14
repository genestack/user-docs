---
diataxis: how-to
tab: odm-api
---

# How to run Harmonise via the API

This guide covers the end-to-end steps of a Harmonise run through the Harmonisation API: check your credentials, start a run, wait until it is ready, ask it for steps, take a study through its stages, and finish it.

For the concepts behind runs, see [About the Harmonisation API](about-the-harmonisation-api.md). For every field of a run, see the [Harmonisation API reference](harmonisation-api-reference.md).

## Prerequisites

- An API token. See [Authentication and tokens](../../getting-started/authentication-and-tokens.md).
- Curator group membership.
- LLM credentials that ODM can use. See [Manage LLM credentials via the API](manage-llm-credentials-via-the-api.md).

## Step 1: Check your LLM credentials

```text
GET /api/v1/harmonisation/llm-credentials
```

A run can start only if the response's `status` is `USABLE`. A `404 Not Found` response means you have no credentials saved; `PROVIDER_REMOVED` or `MODEL_REMOVED` means you must choose again. In both cases, save your credentials first.

## Step 2: Start a run

```text
POST /api/v1/harmonisation/runs
```

The body names the folder the run works on: its `bucket`, and its `path` in the bucket. Both are required. It can also name the template the run harmonises to, as `templateId`, the accession of one of the templates `GET /api/v1/templates` lists: see [List the templates](../templates/read-templates.md#list-the-templates). Without `templateId`, the run takes the organisation's default template.

```json
{"bucket": "bio-test-data", "path": "harmonisation-demo/study-1", "templateId": "GSF000123"}
```

The response, `201 Created`, is the new run:

```json
{
  "id": 42,
  "status": "PENDING",
  "startedBy": "curator@example.com",
  "createdAt": "2026-10-24T17:19:08Z",
  "bucket": "bio-test-data",
  "path": "harmonisation-demo/study-1",
  "templateId": "GSF000123",
  "templateName": "Public studies template",
  "connected": false,
  "steps": []
}
```

Record the `id`: every other call about the run takes it. A start without a body, without `bucket` or `path`, with a blank `bucket` or `path` (`""` or `/`), with a bucket that is not a valid S3 bucket name, with a blank `templateId` or one that names no template you can read, or without `templateId` when the organisation has no default template, is refused with `400 Bad Request`. If you have no usable credentials, it is refused with `409 Conflict`. In both cases no run is created.

## Step 3: Wait until the run is ready

```text
GET /api/v1/harmonisation/runs/{id}
```

Poll the run until its `status` is `READY`. As it starts, the run reads its template from ODM, and keeps that copy to its end. A run that cannot read it is `FAILED` before it is ready, with `exitCode` `3` and a `reason` that gives the cause, for example `Cannot read template GSF000123 from ODM: HTTP 404: ...`. ODM then queues the first extraction, `extract-1`, of the run's `bucket` and `path` by itself. While it is `PENDING`, its `reason` says what it waits for, for example `Unschedulable` for a moment while its storage is set up, then `ContainerCreating`. A run that stays `PENDING` with a reason such as `ErrImagePull` or `Unschedulable` cannot start: finish it (Step 6), and let your administrator know.

## Step 4: Ask the run for steps

A `READY` or `RUNNING` run takes steps. Each request queues one step after those asked for before and returns it, `201 Created`; the run takes them one at a time. A run that cannot take a step, because it is not ready yet or is already finishing or over, refuses it with `409 Conflict`.

!!! note
    The stages of a run (Step 5) are not queued like this: see [Step 5](#step-5-take-a-study-through-the-stages). For every step a run can take, see the [Harmonisation API reference](harmonisation-api-reference.md#steps).

For example, to have the run check your LLM key with the provider:

```text
POST /api/v1/harmonisation/runs/{id}/check-llm
```

```json
{
  "id": "check-llm-1",
  "action": "check-llm",
  "status": "PENDING"
}
```

Poll the run (`GET /api/v1/harmonisation/runs/{id}`) to follow its steps: its `steps` array lists every step you asked for, in order, each with its own `status`. A failed step carries an `error`, and, for a step that called the LLM, a `failure` naming the cause where it is known. A failed step does not end the run.

## Step 5: Take a study through the stages

A run takes a study through three stages, Read, Transform and Import, as the steps `extract`, `transform` and `export`: see [Stages, attempts and review](../../../contribute/harmonise/about-harmonise.md#stages-attempts-and-review). A stage is accepted only when the run is `READY` with no step queued or running; otherwise it is refused with `409 Conflict`. Poll the run until it is `READY` before each request. Use LLM credentials for a provider whose `api` is `OPENAI`: with another provider, `extract` fails on xlsx, docx and PDF files and draws no entity schema, and `transform` fails.

1. Wait for the first extraction. ODM queues `extract-1` when the run is `READY`, so you send no request. Once it has `SUCCEEDED`, the step carries `reviewKind` `extraction` and `review` `AWAITING`. If it `FAILED`, extract again with a `path`, and a `bucket` if it is not the run's:

    ```text
    POST /api/v1/harmonisation/runs/{id}/extract
    ```

    ```json
    {"path": "harmonisation-demo/study-1"}
    ```

    The response, `201 Created`, is the step.

2. Read what the attempt extracted:

    ```text
    GET /api/v1/harmonisation/runs/{id}/steps/extract-1/review
    ```

    The response is `{"stepId", "kind", "payload"}`, where `payload` is a JSON object in the format `kind` names: for an extraction, the files, the blocks read from them, the files that failed, and the `entity_schema`. It never changes, so read it once. For the fields, see [Review](harmonisation-api-reference.md#review).

    If `payload.entity_schema.error` is set, Read drew no entity schema, and a `transform` step on this extraction fails. Otherwise, the entity schema page draws the entities and their id links:

    ```text
    GET /api/v1/harmonisation/runs/{id}/steps/extract-1/entity-schema
    ```

    The response is an HTML page, `text/html`, to open in a browser or an `iframe`.

    When the entity schema has a `title`, the run's `study` names it, with the `accession` and each measurement's ODM `data_class` as `tags`: see [Run](harmonisation-api-reference.md#run).

    The step's `storedFiles` lists the files of the folder, which the run stored in ODM before Read read them: each file's `path` in the folder, its `size` and its `fileId`. To download one:

    ```text
    GET /api/v1/harmonisation/runs/{id}/files/{fileId}
    ```

    The response is the file. See [Stored files](harmonisation-api-reference.md#stored-files).

3. To rerun Read, extract again with `feedback` naming the latest successful extract step. The new attempt, `extract-2`, has `revises` `extract-1`, and reads the same bucket and path unless you give others:

    ```json
    {
      "feedback": {
        "attemptStepId": "extract-1",
        "comments": [
          {"context": "file:raw/samples.csv", "comment": "One row per sample, not per file."}
        ]
      }
    }
    ```

    A comment's `context` is free text, such as `file:raw/samples.csv` or `entity_schema`, or empty for the whole attempt. ODM keeps the comments with the step, and the run does not use them: it reads the folder and draws the entity schema again. Once `extract-2` has succeeded, `extract-1` is `superseded`, with `review` `CHANGES_REQUESTED`.

4. To approve the extraction, transform it to the run's template:

    ```text
    POST /api/v1/harmonisation/runs/{id}/transform
    ```

    The body is an empty object:

    ```json
    {}
    ```

    The step, `transform-1`, has `basedOn` set to the latest successful extract step, which becomes `APPROVED`. Once it has `SUCCEEDED`, read its review (`reviewKind` `transformation`) as in item 2. Its payload has `version` `2` and lists every file of the package in `files`, `study.tsv` and `samples.tsv` first, each with `imported`, a preview of its first rows, and its row and column counts; `errors` lists the parts of Transform that failed, and `dropped` the source columns the package leaves out. Once the step has sent its review payload, the run's `study` names the study the package makes, its `title` and `tags`, in place of the extraction's: see [Run](harmonisation-api-reference.md#run).

    The step's `storedFiles` lists every file of the package, to download as in item 2.

    If `transform-1` `FAILED`, transform again. Once a transformation has succeeded, a `transform` request with `feedback` naming it is accepted, and runs Transform again on the same extraction, without the comments: the run does not use them. The UI does not offer this.

5. To approve the transformation, export it:

    ```text
    POST /api/v1/harmonisation/runs/{id}/export
    ```

    The request has no body. The step, `export-1`, imports the `study.tsv` and `samples.tsv` of the transformation's package into ODM as you, exactly as the transformation's review lists them, through the multipart imports `POST /api/v1/jobs/import/study/multipart` and `POST /api/v1/jobs/import/samples/multipart`, then links the samples to the study. ODM keeps the two files, as it keeps every file uploaded to an import (see [Multipart uploads reference](../import-data/multipart-uploads-reference.md#data-management)).

    The other files of the package are not imported: download them from the transformation's `storedFiles`. An export of a package without `study.tsv` or `samples.tsv` fails before it imports anything. Once it has `SUCCEEDED`, ODM finishes the run by itself, and its `upload` names the `studyAccession` and the `sampleGroupAccession`.

    A failed export can be asked for again. But one that failed part-way may have imported the study, and perhaps the samples, already: its `error` then names them, for example `Import into ODM failed: … (imported before it: study GSF…)`. Check for them in ODM, and delete them, before you export again, or the retry imports a second study.

Once a transform step has succeeded, the run takes no more extract steps, and once an export has succeeded, no more transform steps and no second export (only a successful export counts): such requests are refused with `409 Conflict`. So is a request without `feedback` for a phase that has succeeded already, and `feedback` naming an attempt that is not the latest successful one of its phase. To extract a study again, start a new run.

## Step 6: Finish the run, if it is still open

```text
POST /api/v1/harmonisation/runs/{id}/finish
```

The response, `200 OK`, is the run, now `FINISHING`: the step in progress runs to its end, the steps that have not started are `SKIPPED`, and the run shuts down. A run whose export succeeded needs no call: ODM finishes it. Finish any other run you are done with, and poll it until its `status` is `FINISHED`, with `finishedAt` and `exitCode` set. A run that was still `PENDING` and never came up is `FINISHED` at once.

Finishing is the only call that ends a run, and the UI's **Cancel run** button makes it. Finishing a run again, or a run that is over, returns it unchanged.

## Step 7: Read your runs later

```text
GET /api/v1/harmonisation/runs
```

Returns every run you started, newest first, those that are over included. Runs in the list carry their steps without the files the steps found or stored and without your feedback, and their `study` once an extraction or a transformation has named one; read a single run for the full record. Runs are never deleted.

## Related

- [Run lifecycle](../../../contribute/harmonise/run-lifecycle.md), what each run state means.
- [Manage LLM credentials via the API](manage-llm-credentials-via-the-api.md), the credentials a run needs to start.
- [Harmonisation API reference](harmonisation-api-reference.md), every endpoint, field and value.
