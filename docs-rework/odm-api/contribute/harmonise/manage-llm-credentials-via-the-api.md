---
diataxis: how-to
tab: odm-api
---

# How to manage LLM credentials via the API

Harmonise runs call a large language model (LLM) with the credentials of the user who started them: a provider, a model and their own API key. This guide covers saving, reading and deleting your credentials through the LLM API and, for LLM Providers Administrators, managing the providers and models users choose from.

For how runs use credentials, see [About the Harmonisation API](about-the-harmonisation-api.md). For every field, see the [Harmonisation API reference](harmonisation-api-reference.md#llm-credentials).

## Prerequisites

- An API token. See [Authentication and tokens](../../getting-started/authentication-and-tokens.md).
- For your credentials: Curator group membership, and an API key for one of the providers your ODM instance offers.
- For the providers: the **LLM Providers Administrator** role and, to add a provider or a model, an API key for the provider. See [Manage LLM providers](../../../admin/manage-users/manage-llm-providers.md).

## List the providers and models

```text
GET /api/v1/llm/providers
```

Returns the providers, disabled ones included, ordered by name, each with its models:

```json
[
  {
    "id": "openai",
    "name": "OpenAI",
    "api": "OPENAI",
    "baseUrl": "https://api.openai.com",
    "models": ["gpt-6-astra", "gpt-6-luna", "gpt-6.2-sol"],
    "enabled": true,
    "updatedAt": "2026-10-26T12:00:00Z"
  }
]
```

Note the `id` of the provider you have a key for, and the model you want. Its `enabled` must be `true`: you cannot choose a disabled provider.

## Save your credentials

```text
PUT /api/v1/llm/credentials
```

```json
{
  "provider": "openai",
  "model": "gpt-6-astra",
  "apiKey": "<your key>"
}
```

The response, `200 OK`, is your credentials, without the key, which ODM never returns. Saving replaces any credentials saved before. ODM first looks the model up at the provider with the key, which costs no tokens, and saves nothing unless the provider has it.

`apiKey` is required when you have no credentials saved, or when you change provider. To change only the model, leave `apiKey` out: the saved key stays, and is checked with the new model. A key is 1 to 1024 printable ASCII characters, without spaces. An unknown or disabled provider, a model it does not list, or an invalid or missing key is refused with `400 Bad Request`. So are credentials whose provider refuses the key, does not have the model for it, or does not answer as an LLM provider: the message says which.

What you save applies to the next step you ask for that calls the LLM, in the runs already open too.

## Read your credentials

```text
GET /api/v1/llm/credentials
```

```json
{
  "provider": "openai",
  "model": "gpt-6-astra",
  "status": "USABLE",
  "updatedAt": "2026-10-26T12:00:00Z"
}
```

A run can start only while `status` is `USABLE`. `PROVIDER_DISABLED` or `MODEL_REMOVED` means an LLM Providers Administrator disabled your provider or removed your model since you saved them: save credentials again with another. `404 Not Found` means you have none saved.

## Delete your credentials

```text
DELETE /api/v1/llm/credentials
```

Returns `204 No Content`. You cannot start a run until you save credentials again. For your open runs, see [Credentials are taken when each step is asked for](about-the-harmonisation-api.md#credentials-are-taken-when-each-step-is-asked-for).

## Manage the providers

Holders of the **LLM Providers Administrator** role add, change, disable and enable providers. Other users get `403 Forbidden`.

To add a provider:

```text
POST /api/v1/llm/providers
```

```json
{
  "id": "my-provider",
  "name": "My provider",
  "api": "OPENAI",
  "baseUrl": "https://llm.example.com",
  "models": ["model-a", "model-b"],
  "apiKey": "<a key for the provider>"
}
```

- `id` is fixed once the provider is added: lowercase letters, digits and hyphens, at most 64 characters. An `id` in use, even by a disabled provider, is refused with `409 Conflict`.
- `api` is the API runs speak to the provider: `ANTHROPIC`, or `OPENAI`, which also covers endpoints compatible with OpenAI's API. Only `OPENAI` can take a study through every stage: see [Which provider to choose](../../../contribute/harmonise/save-your-llm-credentials.md#which-provider-to-choose).
- `baseUrl` is the root of the provider's API: `https`, without a version, user info, query or fragment, for example `https://api.anthropic.com`. It receives the API keys of the users who choose this provider.
- `models` lists at least one model, as the provider names it.
- `apiKey` is any key for the provider, 1 to 1024 printable ASCII characters, without spaces. ODM neither stores nor returns it.

ODM first looks every model up at the provider with the key, `GET <baseUrl>/v1/models/<model>`, which costs no tokens, and adds the provider only if it has them all. Otherwise the request is refused with `400 Bad Request`, and the message says why: the provider refuses the key, does not have a model for it, or does not answer as an LLM provider. The last two can also mean a wrong `baseUrl`.

To change a provider, send the whole provider again, with the same `id` and `baseUrl`:

```text
PUT /api/v1/llm/providers/{id}
```

Include `apiKey` when you add a model or change `api`: ODM looks up the models you add, or all of them for another `api`, as when you add a provider, and changes nothing if that fails. Other changes need no key.

Another `baseUrl` is refused with `400 Bad Request`, so that the keys users saved for the provider go to no other address. For another URL, disable the provider and add a new one under another `id`.

A provider cannot be deleted, only disabled: send it with `"enabled": false`. Users cannot choose a disabled provider, and runs cannot use it. To enable it again, send it with `"enabled": true`. A `PUT` without `enabled` enables the provider too: include `"enabled": false` in every change to a provider that is to stay disabled.

Users who chose a provider you disable, or a model you no longer list, keep their credentials, which then read `PROVIDER_DISABLED` or `MODEL_REMOVED`, and cannot start runs until they choose again, or you enable the provider again. Until then, their open runs go on as if they had none saved: see [Credentials are taken when each step is asked for](about-the-harmonisation-api.md#credentials-are-taken-when-each-step-is-asked-for).

## Related

- [Save your LLM credentials](../../../contribute/harmonise/save-your-llm-credentials.md), the same for your credentials in the user interface.
- [Manage LLM providers](../../../admin/manage-users/manage-llm-providers.md), the same for providers in the user interface.
- [Harmonisation API reference](harmonisation-api-reference.md), every endpoint, field and value.
