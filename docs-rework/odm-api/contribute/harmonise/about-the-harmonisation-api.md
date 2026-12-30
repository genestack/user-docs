---
diataxis: explanation
tab: odm-api
---

# About the Harmonisation API

The Harmonisation API is the ODM API for Harmonise: it lets you start Harmonise runs, steer them one step at a time, finish them, and read them back once they are over. The LLM credentials your runs use, and the LLM providers and models those credentials choose from, are in an API of their own, the LLM API. The ODM user interface calls the same APIs, so everything the Harmonise pages do can be scripted.

For what Harmonise is and how a run behaves, see [About Harmonise](../../../contribute/harmonise/about-harmonise.md) and [Run lifecycle](../../../contribute/harmonise/run-lifecycle.md). For every endpoint, field and value, see the [Harmonisation API reference](harmonisation-api-reference.md), the [Harmonisation API in Swagger](/swagger/?urls.primaryName=harmonisation) and the [LLM API in Swagger](/swagger/?urls.primaryName=llm).

!!! note "Harmonise is in development"
    The endpoints that ask a run for a step, the steps themselves and their review payloads are early versions and may change. Runs, their states, and the LLM API are stable.

## Resources

The Harmonisation API lives under `/api/v1/harmonisation`, and the LLM API under `/api/v1/llm`. Together they have three resources:

- **Runs**, at `/api/v1/harmonisation/runs`. A run is one working session of Harmonise, which ODM starts as a processing environment of its own. You start a run, ask it for steps, which it takes one at a time, take a study through its stages, Read, Transform and Import, as the steps `extract`, `transform` and `export`, reviewing the attempts of Read and Transform, and finish it. Each run is identified by its number: runs are numbered 1, 2, 3, … in the order they start, across the ODM instance.
- **LLM credentials**, at `/api/v1/llm/credentials`. Your own provider, model and API key, which every run you start uses.
- **LLM providers**, at `/api/v1/llm/providers`. The providers, and their models, that credentials choose from.

## Who can do what

Every call needs an API token or an access token; see [Authentication and tokens](../../getting-started/authentication-and-tokens.md).

- **Runs and LLM credentials** are for users in the **Curator** group. Each sees and steers only the runs they started, and reads and changes only their own credentials. Other users get `403 Forbidden`. To start a run, a user also needs the **Study Creator** role, because the run's `export` step creates a study.
- **LLM providers** can be listed by the same users and by holders of the **LLM Providers Administrator** role. Only LLM Providers Administrators can add, change or disable them, because a provider's base URL receives the API keys of the users who choose it.

## A run works as you

When ODM starts an `export` step of your run, which imports into ODM, it creates an API token for you, in your request for the step, named `Harmonise-<run id>-<step id>-` and 8 random hexadecimal digits, and the step calls ODM with it: whatever it reads or writes in ODM, it does with your permissions. Each export gets a token of its own. The tokens are listed among your tokens while the run is open, and ODM deletes them once the run is over.

## Credentials are taken when each step is asked for

You cannot start a run without LLM credentials that work: ODM checks them with their provider, as when you save them. Otherwise the start is refused with `409 Conflict` and the reason, and nothing is created. The steps that use the LLM, `extract` and `transform`, take your credentials as they are when they are asked for, so credentials you save, change or delete apply to the next such step, in the runs already open too. Until you have usable credentials again, `transform` fails with `LLM_KEY_MISSING`, and `extract` reads no xlsx, docx or PDF files and draws no entity schema. ODM never returns your key: credentials are read back without it.

## Runs are kept

Runs are never deleted, and the API has no `DELETE` for them. A run that is over reads as it did: its status, times and steps, with what each step found or imported, and the review payloads of its `extract` and `transform` steps, with the entity schema page of each `extract` step. The files those steps stored, the input files of each extraction and the package of each transformation, stay in ODM's storage: ODM never deletes them, not even when you delete the study an export made from them, and they download at `/api/v1/harmonisation/runs/{id}/files/{fileId}`. The list of runs returns every run you started, newest first, those that are over included.

A run's technical log is not part of the API. The run writes it to the logs of the cluster ODM runs on, where your administrator can read it.

## When the API is unavailable

Runs depend on the cluster their processing environments run on, and their history is kept in ODM's analytics database. When either cannot be reached, calls about runs fail with `503 Service Unavailable`; retry them later. When only a run's own processing environment does not answer, the run still reads, as ODM last stored it, with `connected` `false`, and asking it for a step or finishing it fails with `503 Service Unavailable`.

## Related

- [How to run Harmonise via the API](how-to-run-harmonise-via-the-api.md), the end-to-end steps of a run.
- [Manage LLM credentials via the API](manage-llm-credentials-via-the-api.md), your credentials and, for LLM Providers Administrators, the providers.
- [Harmonisation API reference](harmonisation-api-reference.md), every endpoint, field and value.
