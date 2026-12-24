---
diataxis: how-to
tab: admin
---

# How to manage LLM providers

Harmonise runs call a large language model (LLM) with each Curator's own API key, for a provider and a model the Curator chooses on their Profile page. This guide explains how to set up the providers and models Curators choose from, and who may do it.

## The LLM Providers Administrator role

Managing LLM providers takes the **LLM Providers Administrator** role, whose description in **Users and Roles** reads "Manages the LLM providers and models users choose from for Harmonise." It is the only thing the role allows: it grants no access to study data, and holders who are not in the Curator group do not see Harmonise itself.

Users get it like any other role, from a user with the **Organisation Administrator** role; see [Assign and remove roles](assign-and-remove-roles.md).

Assign it sparingly, and to users who do not start Harmonise runs themselves. A provider's base URL receives the API key of every Curator who chooses that provider, when they save it and from their runs, and a run acts in ODM with the full identity of the Curator who started it: a run of a Curator who holds the role could add a provider too, and collect the keys of the Curators who choose it.

## The default provider

Every ODM instance starts with one provider, which you can edit or disable like any other:

| Id | Name | API | Base URL | Model |
| --- | --- | --- | --- | --- |
| `openai` | OpenAI | OpenAI or compatible | `https://api.openai.com` | `gpt-6-astra` |

## Prerequisites

You must have the **LLM Providers Administrator** role. To add a provider or a model, you also need an API key for the provider.

## Open the LLM Providers page

Click the three-line menu at the top left of the Dashboard and select **LLM Providers**. The page lists every enabled provider, with its API, base URL and models. Tick **Show disabled** to list the disabled ones too.

## Add a provider

1. Click **Add provider**.
2. Fill in the provider:
    - **Id**: a short identifier of lowercase letters, digits and hyphens, at most 64 characters. It cannot be changed later.
    - **Name**: the name Curators see.
    - **API**: the API runs speak to the provider: **Anthropic**, or **OpenAI or compatible** for OpenAI and services compatible with its API. Only the latter can take a study through every stage: see [Which provider to choose](../../contribute/harmonise/save-your-llm-credentials.md#which-provider-to-choose).
    - **Base URL**: the root of the provider's API, starting with `https://` and without a version, for example `https://api.anthropic.com`. It cannot be changed later.
    - **Models**: one per line, as the provider names them.
    - **API key**: any key for the provider, 1 to 1024 printable ASCII characters, without spaces. ODM checks the models with it and does not store it: Curators save keys of their own.
3. Click **Add**.

ODM first looks every model up at the provider with the key, which costs no tokens. If that fails, nothing is added, and the dialog says why: the provider refused the key, does not have one of the models for it, did not answer, or did not answer as an LLM provider does. The last three can also mean a wrong base URL. A provider that does not offer this lookup, `GET <base URL>/v1/models/<model>`, cannot be added.

Once the provider is added, Curators can choose it and its models on their Profile page at once.

## Edit a provider

Click **Edit** in the provider's row, change its name, API or models, and click **Save**. Its id and base URL stay, so that the keys Curators saved for it go to no other address.

To add a model or change the API, enter an **API key** too: ODM looks up the models you add, or all of them for another API, as when you add a provider, and saves nothing if that fails. Other changes need no key.

For another base URL, disable the provider and add a new one under another id. Curators who used the old one choose the new one and enter their key for it.

Curators who chose a model you removed keep their credentials, but cannot start a run until they choose another: their Profile page says *Your model is no longer offered: choose another*.

## Disable or enable a provider

A provider cannot be deleted, only disabled: click **Disable** in its row and confirm. Curators cannot choose a disabled provider, and runs cannot use it.

Curators who chose it keep their credentials, but cannot start a run until they choose another provider: their Profile page says *Your provider is disabled: choose another*.

To enable the provider again, tick **Show disabled** and click **Enable** in its row. The credentials Curators still have for it work again.

A change here applies to runs that have already started too, from their next step that calls the LLM: each such step takes its Curator's provider and model as they are when it is asked for. Until a Curator whose provider is disabled, or whose model you removed, chooses another, their open runs go on as if they had no credentials saved: see [Delete your credentials](../../contribute/harmonise/save-your-llm-credentials.md#delete-your-credentials).

## Related

- [Save your LLM credentials](../../contribute/harmonise/save-your-llm-credentials.md), how Curators choose a provider and a model.
- [About Harmonise](../../contribute/harmonise/about-harmonise.md), how runs use the LLM.
- [Manage LLM credentials via the API](../../odm-api/contribute/harmonise/manage-llm-credentials-via-the-api.md#manage-the-providers), managing providers through the API.
