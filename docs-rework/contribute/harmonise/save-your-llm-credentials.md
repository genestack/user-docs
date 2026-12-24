---
diataxis: how-to
tab: contribute
---

# How to save your LLM credentials

Harmonise runs call a large language model (LLM) with your own API key. This guide explains how to save your credentials, a provider, a model and your key, on your Profile page, how to change them, and what to do when the provider does not accept your key. You cannot start a run until you have saved credentials that ODM can use.

## Prerequisites

- Membership of the **Curator** group.
- An account with one of the LLM providers your ODM instance offers, and an API key for it. The providers and their models are set up by a user with the **LLM Providers Administrator** role; see [Manage LLM providers](../../admin/manage-users/manage-llm-providers.md).

## Which provider to choose

The stages of a run call the LLM through the OpenAI API:

- **Read** reads most file formats without the LLM. It needs a provider that uses the OpenAI API for xlsx, docx and PDF files, and to draw the study's entity schema. With another provider, those files fail to read, and Read draws no entity schema.
- **Transform** needs a provider that uses the OpenAI API, and the entity schema. With another provider, the transformation fails, saying that your provider does not support the API it needs.

To take a study through every stage, choose such a provider, `openai` for example, and a key for it. Ask your LLM Providers Administrator which of your instance's providers use the OpenAI API.

## Save your credentials

1. Click your username or email address in the top-right corner and select **Profile**.
2. Scroll to the last section, **LLM credentials for Harmonise**.
3. Choose a **Provider**, then one of its models in **Model**.
4. Paste your key for that provider into **API key**.
5. Click **Save**. The section reads *Key saved on* and the date.

ODM never shows your key again once it is saved. When you save, ODM first looks your model up at the provider with your key, which costs no tokens. If that fails, nothing is saved, and the section says why (see [Check your key](#check-your-key)).

A key is 1 to 1024 printable ASCII characters, without spaces.

## Change your credentials

- **Another model of the same provider:** choose it in **Model** and click **Save**, leaving **API key** empty. Your saved key stays.
- **A new key:** type it into **API key** and click **Save**.
- **Another provider:** choose it and its model, and type your key for that provider: another provider needs its own key.

What you save applies to the next step you ask for that calls the LLM, in the runs already open too.

## Delete your credentials

Click **Delete** in the section and confirm. You cannot start a run until you save credentials again. Until then, in your open runs, Transform fails, and Read plans by file names only.

## When your credentials stop working

An LLM Providers Administrator can disable a provider, or remove one of its models, after you chose it. The section then says so:

- *Your provider is disabled: choose another*
- *Your model is no longer offered: choose another*

Until you choose again and save, or the provider is enabled again, you cannot start a run, and in your open runs Transform fails, and Read plans by file names only.

## Check your key

ODM checks your key when you save it, but the key can stop working later, for example once it is revoked or expires. A step that then fails on the key says why. Through the API, a run can also check the key before any step: see [Run Harmonise via the API](../../odm-api/contribute/harmonise/how-to-run-harmonise-via-the-api.md#step-4-ask-the-run-for-steps).

A failed step says why in a sentence, with the provider's answer, and links to your Profile page when saving new credentials can fix it. The most common causes, the first three for a failed save too:

| Meaning | What to do |
| --- | --- |
| The provider refused your key. | Check the key with your provider, and save it again. |
| The provider does not know your model, or your key may not use it. | Choose a model your key may use, and save. |
| The provider did not answer. | Try again later. If it persists, ask your administrator whether the provider's base URL is right and ODM can reach it. |
| No usable credentials were saved when the step was asked for. | Save your credentials. |

A step can also fail for another reason, such as an answer from the provider that ODM does not expect, or a provider address it cannot call. Its message then says why.

Each step that calls the LLM takes your credentials as they are when it is asked for, so a key you fix applies to the next such step, in the run that found the problem too.

A transformation that calls the LLM fails for the same causes, and says so in the same way. Read fails only when no file of the folder could be read: a file that the LLM could not read is listed as failed, and an entity schema that the LLM could not draw is reported as an error of Read. A transformation also fails when your provider does not use the OpenAI API: see [Which provider to choose](#which-provider-to-choose).

## Related

- [About Harmonise](about-harmonise.md), how runs use your key.
- [Start and finish a run](start-and-finish-a-run.md), starting a run once your credentials are saved.
- [Manage LLM credentials via the API](../../odm-api/contribute/harmonise/manage-llm-credentials-via-the-api.md), the same operations through the API.
