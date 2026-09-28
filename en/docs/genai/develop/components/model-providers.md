---
sidebar_position: 2
title: Model Providers for LLMs
description: Reference for every LLM model provider in WSO2 Integrator, covering the Configure Model Provider Connection form fields, defaults, shared connection settings, and supported models for the Default WSO2 provider, OpenAI, Azure OpenAI, Anthropic, Google Vertex, Mistral, DeepSeek, Ollama, and OpenRouter.
keywords: [wso2 integrator, model provider, llm, large language model, ai, anthropic, openai, azure openai, google vertex, mistral, deepseek, ollama, openrouter, gpt-5, responses api, reasoning effort]
---

# Model Providers for LLMs

A **Large Language Model (LLM)** is a neural network trained on large text corpora. You send it a prompt (a text instruction) and it generates a response. LLMs power natural language tasks such as answering questions, summarizing content, extracting structured data, and planning and executing tool calls.

A **Model Provider** is WSO2 Integrator's unified abstraction over LLMs. It wraps the provider-specific API behind a consistent interface, so Direct LLM Calls, Natural Functions, the RAG `generate` node, and AI agents all work the same way regardless of which LLM you choose.

Every model provider exposes the same two actions, so switching LLMs is a connection-level swap that leaves the rest of your flow unchanged.

## Available actions

Every model provider exposes the following actions.

| Action | What it does | Required parameters | Optional parameters |
|---|---|---|---|
| **Generate** | Sends a prompt to the model and binds the response to a typed Ballerina value. The everyday action behind a `generate` node, a Natural Function, or RAG `ai:generate`. | **Prompt** (the instruction template), **Expected Type** (the type the response is parsed into) | None per call. Anything you want to tune (temperature, max tokens) lives on the connection. |
| **Chat** | Sends a list of chat messages and (optionally) tool definitions; returns the model's reply, including any tool calls. Used by Agents. | **Messages** (the conversation) | **Tools** (tool definitions for tool calling; defaults to none), **Stop** (a stop sequence). |

:::note
Per-call overrides are not exposed in the form. Anything that varies per request belongs in the prompt; anything that varies across the project is set once on the connection (see each provider's form fields and the [shared connection settings](#standard-http-advanced-configurations) below).
:::

## Where to find model providers for LLM

1. Open the **Add Node** panel and go to **AI** > **Direct LLM** > **Model Provider**. The **Model Providers** panel opens on the right.

   ![Right-side Model Providers panel showing the search bar and a + Add Model Provider button at the top of an empty list.](/img/genai/develop/components/model-providers/01-panel-empty.png)

2. Click **+ Add Model Provider**. The **Select Model Provider** picker opens with a card for each provider type.

   ![Select Model Provider picker listing Default Model Provider (WSO2), Anthropic, Azure OpenAI, DeepSeek, Google Vertex, Mistral, Ollama, OpenAI, with one-line descriptions for each.](/img/genai/develop/components/model-providers/02-select-list-top.png)

3. Scroll to see the remaining options.

   ![Select Model Provider picker scrolled to show DeepSeek (highlighted), Google Vertex, Mistral, Ollama, OpenAI, and OpenRouter Model Provider entries.](/img/genai/develop/components/model-providers/03-select-list-bottom.png)

4. Pick a provider. The **Configure Model Provider Connection** panel opens with the provider's form. Fill in the fields and click **Save**.

Any AI node that needs a model provider (for example, an AI Agent or a Direct LLM call) also opens the same **Configure Model Provider Connection** panel. There, the **Select Model Provider** dropdown lists the providers already in the project, and **+ Create New Model Provider** opens the picker shown above.

## Implementations overview

| Provider | Module | API key required? | Has embedding provider? |
|---|---|---|---|
| **Default WSO2** | `ballerina/ai` | No (signed-in via WSO2) | Yes. See [Default WSO2 Embedding Provider](./embedding-providers.md#default-wso2-embedding-provider) |
| **Anthropic** | [`ballerinax/ai.anthropic`](https://central.ballerina.io/ballerinax/ai.anthropic/latest) | Yes | No |
| **Azure OpenAI** | [`ballerinax/ai.azure`](https://central.ballerina.io/ballerinax/ai.azure/latest) | Yes | Yes |
| **DeepSeek** | [`ballerinax/ai.deepseek`](https://central.ballerina.io/ballerinax/ai.deepseek/latest) | Yes | No |
| **Google Vertex** | [`ballerinax/ai.googleapis.vertex`](https://central.ballerina.io/ballerinax/ai.googleapis.vertex/latest) | OAuth2 / service account | Yes |
| **Mistral** | [`ballerinax/ai.mistral`](https://central.ballerina.io/ballerinax/ai.mistral/latest) | Yes | No |
| **Ollama** | [`ballerinax/ai.ollama`](https://central.ballerina.io/ballerinax/ai.ollama/latest) | No (local) | No |
| **OpenAI** | [`ballerinax/ai.openai`](https://central.ballerina.io/ballerinax/ai.openai/latest) | Yes | Yes |
| **OpenRouter** | [`ballerinax/ai.openrouter`](https://central.ballerina.io/ballerinax/ai.openrouter/latest) | Yes | Yes |

## Connection settings shared by all providers {#standard-http-advanced-configurations}

Every provider except the Default WSO2 provider (which is preconfigured) shares the same HTTP client settings. They apply to every request the provider makes. The provider-specific fields (API key, model, service URL, model parameters) come first in each form, followed by these shared fields, then a collapsed **Advanced Configurations** section, and finally **Model Provider Name** and **Result Type**.

### Shared connection fields

These fields appear at the top level of every provider form, after the provider-specific fields.

| Field | Default | Available values | What it controls |
|---|---|---|---|
| **HTTP Version** | `http:HTTP_2_0` | `HTTP_1_1`, `HTTP_2_0` | The HTTP version understood by the client. |
| **Timeout** | `60` | Any positive number | The maximum time to wait (in seconds) for a response before closing the connection. |
| **Forwarded** | `"disable"` | `"disable"`, `"enable"`, `"transient"` | The choice of setting the `forwarded` / `x-forwarded` header. |
| **Compression** | `AUTO` | `AUTO`, `ALWAYS`, `NEVER` | Specifies the way of handling the compression (`accept-encoding`) header. |
| **Payload Validation** | `true` | `true`, `false` | Enables the inbound payload validation functionality provided by the constraint package. |

### Advanced configurations

Click **Expand** in the **Advanced Configurations** section to reveal the remaining HTTP client records. Every field is a record with a default of `{}` and can be entered in **Record** or **Expression** mode. The section is identical for all providers.

![Configure Model Provider Connection panel with Advanced Configurations expanded, showing HTTP1 Settings, HTTP2 Settings, Pool Configuration, Cache Configuration, Circuit Breaker Configuration and Retry Configuration, each with Default: \{\} and a Record/Expression toggle. The middle of the window shows an Automation flow canvas.](/img/genai/develop/components/model-providers/advanced-configurations-1.png)

![The same panel scrolled down, showing Retry Configuration, Response Limit Configuration, Secure Socket Configuration and Proxy Configuration, each with Default: \{\}, followed by Model Provider Name set to openaiModelprovider, Result Type locked to openai:ModelProvider, and a Save button.](/img/genai/develop/components/model-providers/advanced-configurations-2.png)

| Field | Default | What it controls |
|---|---|---|
| **HTTP1 Settings** | `{}` | Configurations related to the HTTP/1.x protocol. |
| **HTTP2 Settings** | `{}` | Configurations related to the HTTP/2 protocol. |
| **Pool Configuration** | `{}` | Configurations associated with request pooling. |
| **Cache Configuration** | `{}` | HTTP caching related configurations. |
| **Circuit Breaker Configuration** | `{}` | Configurations associated with the behaviour of the Circuit Breaker. |
| **Retry Configuration** | `{}` | Configurations associated with retrying. |
| **Response Limit Configuration** | `{}` | Configurations associated with inbound response size limits. |
| **Secure Socket Configuration** | `{}` | SSL/TLS-related options. |
| **Proxy Configuration** | `{}` | Proxy server related options. |

Below, each provider's section documents only the provider-specific fields that come before the shared connection fields.

## Default WSO2 model provider

Provided by the core `ballerina/ai` package. Routes through the WSO2 intelligence service. **No API key in your source**. A one-time WSO2 sign-in writes the credentials into your project's `Config.toml`. The fastest way to get an LLM running while you're prototyping.

### Configure form

The Default WSO2 model provider has no create form. Select it in the **Select Model Provider** dropdown of the **Configure Model Provider Connection** panel, then configure it with the Command Palette command shown in the banner.

![Configure Model Provider Connection panel with the Select Model Provider dropdown set to Default WSO2 Model Provider, a + Create New Model Provider link, and a banner that says to configure this model provider using the command palette command, with the command shown below. A Save button is at the bottom.](/img/genai/develop/components/model-providers/default-wso2-configure.png)

| Field | Required | Description |
|---|---|---|
| **Select Model Provider** | Yes | Choose an existing model provider or create a new one. Select **Default WSO2 Model Provider**. |

To sign in, open the Command Palette with **Cmd+Shift+P** (**Ctrl+Shift+P** on Windows and Linux) and run the command shown in the banner. Sign in once and the credentials are written to `Config.toml` automatically. You can re-run the command at any time to refresh them.

![The Command Palette open at the top of the WSO2 Integrator window with the configure default WSO2 model provider command highlighted. The Automation flow below has an ai:chat node wired to an aiWso2modelprovider connection, which also appears under Connections in the project explorer.](/img/genai/develop/components/model-providers/default-wso2-command-palette.png)

After you click **Save**, the provider appears under **Connections** in the project explorer as `aiWso2modelprovider`.

## Anthropic

Anthropic's Claude family includes three model tiers: **Opus**, **Sonnet**, and **Haiku**.

Official website: [anthropic.com](https://www.anthropic.com/).

### Configure form

![Configure Model Provider Connection form for Anthropic. Description reads 'Initializes the Anthropic model with the given connection configuration and model configuration.' Fields: Api Key* (Text/Expression), Model Type* (Select, No Selection), Service URL (Default: https://api.anthropic.com/v1), Maximum Tokens (Default: 512), Temperature (Default: 0.7), HTTP Version (Default: http:HTTP_2_0) set to HTTP_2_0, and Timeout (Default: 60).](/img/genai/develop/components/model-providers/anthropic-form-1.png)

![The Anthropic form scrolled down, showing Timeout, Forwarded (Default: "disable"), Compression (Default: AUTO), Payload Validation (Default: true), a collapsed Advanced Configurations section, Model Provider Name set to anthropicModelprovider, Result Type locked to anthropic:ModelProvider, and a Save button.](/img/genai/develop/components/model-providers/anthropic-form-2.png)

| Field | Required | Default | Description |
|---|---|---|---|
| **Api Key** | Yes | - | The Anthropic API key. |
| **Model Type** | Yes | - | The Anthropic model name: `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5`, `claude-opus-4-5-20251101`, `claude-sonnet-4-5`, `claude-sonnet-4-5-20250929`, `claude-haiku-4-5`, `claude-haiku-4-5-20251001`. |
| **Service URL** | No | `https://api.anthropic.com/v1` | The base URL of the Anthropic API endpoint. |
| **Maximum Tokens** | No | `512` | The upper limit for the number of tokens in the response generated by the model. Anthropic requires this value on every call, so the connection always carries a default. |
| **Temperature** | No | `0.7` | The temperature for controlling randomness in the model's output. Range `0.0`-`1.0`. |
| **Model Provider Name** | Yes | `anthropicModelprovider` | Name of the model-provider connection. |
| **Result Type** | Yes | `anthropic:ModelProvider` | Type of the variable. Locked. |

Plus the [connection settings shared by all providers](#standard-http-advanced-configurations).

:::note
The **Model Type** dropdown also lists older Claude 3, 3.5, 3.7, 4 and 4.1 model IDs that Anthropic has retired. Requests to those IDs fail. See [Anthropic's model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) for retirement dates.
:::

## Azure OpenAI

Same family of models as OpenAI (including the GPT-5 family), hosted on Azure with per-resource deployments. Like the OpenAI provider, it can call either the **Chat Completions API** (the default) or the **Responses API**, and it supports both Azure's newer **v1** endpoint and the legacy date-based `api-version` endpoints. For details on the two API surfaces and their URL and `api-version` requirements, see the [Azure OpenAI API version lifecycle documentation](https://learn.microsoft.com/azure/ai-services/openai/api-version-lifecycle).

Official website: [Azure OpenAI Service](https://azure.microsoft.com/services/cognitive-services/openai-service/).

### Configure form

![Configure Model Provider Connection form for Azure OpenAI. Description reads 'Initializes the Azure OpenAI model with the given connection configuration and model configuration.' Fields: Service URL* with a hint to use the v1 GA URL or the legacy URL, API Key*, Deployment ID*, API Version with value () and a hint that it is required for legacy non-/v1 URLs, and Maximum Tokens (Default: 4096).](/img/genai/develop/components/model-providers/azure-openai-form-1.png)

![The Azure OpenAI form scrolled down, showing Timeout, Forwarded (Default: "disable"), Compression (Default: AUTO), Payload Validation (Default: true), a collapsed Advanced Configurations section, Model Provider Name set to azureOpenaimodelprovider, Result Type locked to azure:OpenAiModelProvider, and a Save button.](/img/genai/develop/components/model-providers/azure-openai-form-2.png)

| Field | Required | Default | Description |
|---|---|---|---|
| **Service URL** | Yes | - | The base URL of the Azure OpenAI API endpoint. Use the new v1 GA URL (`https://<resource>.services.ai.azure.com/openai/v1`) or the legacy URL (`https://<resource>.openai.azure.com/openai`). |
| **API Key** | Yes | - | The Azure OpenAI API key. |
| **Deployment ID** | Yes | - | The deployment identifier for the specific model deployment in Azure. The model name is implicit in the deployment. |
| **API Version** | No | `()` | The Azure OpenAI `api-version`. **Required** for legacy (non-`/v1`) service URLs (e.g. `"2024-10-21"`). For v1 (`/v1`) service URLs the value is optional and normally omitted; pass `"preview"` or `"v1"` to opt into a specific v1 surface (any other value is ignored on v1 URLs). |
| **Maximum Tokens** | No | `4096` | The upper limit for the number of tokens in the response generated by the model. |
| **Temperature** | No | `()` | The temperature for controlling randomness in the model's output. Leave empty for deployments of models that reject the parameter (the GPT-5 and o-series reasoning models). |
| **Reasoning Effort** | No | `()` | Reasoning effort level for reasoning models: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`. Not every model accepts every value (for example, `minimal` only on the original `gpt-5` reasoning models, `none` from `gpt-5.1` onward, `xhigh` from `gpt-5.2` onward). Because the model is implicit in the deployment, the value is validated by the Azure service rather than at initialization; an unsupported value fails on the first call. |
| **API Type** | No | `CHAT_COMPLETIONS` | The Azure OpenAI API surface to use: `CHAT_COMPLETIONS` or `RESPONSES`. Same semantics as the OpenAI provider; see [Chat Completions vs Responses API](#openai-api-type). |
| **Model Provider Name** | Yes | `azureOpenaimodelprovider` | Name of the model-provider connection. |
| **Result Type** | Yes | `azure:OpenAiModelProvider` | Type of the variable. Locked. |

Plus the [connection settings shared by all providers](#standard-http-advanced-configurations).

:::info
The Azure package also ships an **Embedding Provider** and the **Azure AI Search Knowledge Base**. See [Azure OpenAI](./embedding-providers.md#azure-openai) and [Azure AI Search](./knowledge-bases.md#azure-ai-search-knowledge-base).
:::

## DeepSeek

DeepSeek's chat and reasoning models.

Official website: [deepseek.com](https://www.deepseek.com/).

### Configure form

![Configure Model Provider Connection form for DeepSeek. Description reads 'Initializes the Deepseek model client with the provided configurations.' Fields: API Key*, Model Type (Default: DEEPSEEK_CHAT) set to DEEPSEEK_CHAT, Service URL (Default: https://api.deepseek.com), Maximum Token (Default: 512), Temperature (Default: 0.7), HTTP Version (Default: http:HTTP_2_0) set to HTTP_2_0, and Timeout (Default: 60).](/img/genai/develop/components/model-providers/deepseek-form-1.png)

![The DeepSeek form scrolled down, showing Timeout, Forwarded (Default: "disable"), Compression (Default: AUTO), Payload Validation (Default: true), a collapsed Advanced Configurations section, Model Provider Name set to deepseekModelprovider, Result Type locked to deepseek:ModelProvider, and a Save button.](/img/genai/develop/components/model-providers/deepseek-form-2.png)

| Field | Required | Default | Description |
|---|---|---|---|
| **API Key** | Yes | - | The Deepseek API Key. |
| **Model Type** | No | `DEEPSEEK_CHAT` | Which DeepSeek model to use: `DEEPSEEK_CHAT` (`deepseek-chat`) or `DEEPSEEK_REASONER` (`deepseek-reasoner`). See the warning below. |
| **Service URL** | No | `https://api.deepseek.com` | The base URL of the Deepseek API endpoint. |
| **Maximum Token** | No | `512` | The upper limit for the number of tokens in the response generated by the model. |
| **Temperature** | No | `0.7` | The temperature for controlling randomness in the model's output. Range `0.0`-`1.0`. |
| **Model Provider Name** | Yes | `deepseekModelprovider` | Name of the model-provider connection. |
| **Result Type** | Yes | `deepseek:ModelProvider` | Type of the variable. Locked. |

Plus the [connection settings shared by all providers](#standard-http-advanced-configurations).

:::warning
DeepSeek announced that the legacy model names `deepseek-chat` and `deepseek-reasoner` were discontinued on July 24, 2026 in favour of `deepseek-flash` and `deepseek-v4-pro`. The connector's **Model Type** dropdown does not yet offer the new names. Check the [DeepSeek changelog](https://api-docs.deepseek.com/updates) for the current status of the legacy names before relying on this provider.
:::

## Google Vertex AI

Vertex AI exposes Google's Gemini models alongside hosted Anthropic, Mistral, Meta, DeepSeek, and other open-weight models.

Official website: [Vertex AI](https://cloud.google.com/vertex-ai).

### Configure form

![Configure Model Provider Connection form for Google Vertex. Description reads 'Initializes the Vertex AI model provider with the given configuration.' Fields: Auth* (Record/Expression) with the value \{clientId: "", clientSecret: "", refreshToken: ""\} and a hint naming OAuth2RefreshConfig and ServiceAccountConfig, Project ID*, Model* with the hint to use publisher/model-name format, Location (Default: "global"), and Service URL (Default: "") with a hint that it defaults to the regional URL https://\{location\}-aiplatform.googleapis.com.](/img/genai/develop/components/model-providers/google-vertex-form-1.png)

![The Google Vertex form scrolled down, showing Timeout, Forwarded (Default: "disable"), Compression (Default: AUTO), Payload Validation (Default: true), a collapsed Advanced Configurations section, Model Provider Name set to vertexModelprovider, Result Type locked to vertex:ModelProvider, and a Save button.](/img/genai/develop/components/model-providers/google-vertex-form-2.png)

| Field | Required | Default | Description |
|---|---|---|---|
| **Auth** | Yes | `{clientId: "", clientSecret: "", refreshToken: ""}` | Authentication config: an `OAuth2RefreshConfig` record for the OAuth2 refresh token flow, or a `ServiceAccountConfig` record for automatic token refresh via a service account. A path to a service-account JSON file is also accepted. See [auth options](#vertex-auth-options) below. |
| **Project ID** | Yes | - | The Google Cloud project ID. |
| **Model** | Yes | - | The model in `publisher/model-name` format. Examples: `google/gemini-2.5-flash`, `anthropic/claude-sonnet-4-6`, `mistralai/mistral-medium-3`, `meta/llama-4-maverick-17b-128e-instruct-maas`, `minimax/minimax-m2`. See the [Vertex AI partner models overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-partner-models) for the current catalog. |
| **Location** | No | `"global"` | The Google Cloud region (e.g. `"global"`, `"us-central1"`). |
| **Service URL** | No | `""` | The base URL of the Vertex AI API endpoint. Defaults to the regional URL `https://{location}-aiplatform.googleapis.com`. |
| **Maximum Tokens** | No | `512` | The upper limit for the number of tokens in the response generated by the model. |
| **Temperature** | No | `()` | The temperature for controlling randomness in the model's output. Leave empty for models that reject the field (e.g. some Anthropic-on-Vertex calls). |
| **Model Provider Name** | Yes | `vertexModelprovider` | Name of the model-provider connection. |
| **Result Type** | Yes | `vertex:ModelProvider` | Type of the variable. Locked. |

Plus the [connection settings shared by all providers](#standard-http-advanced-configurations).

### Vertex auth options {#vertex-auth-options}

| Auth type | Fields | When to use |
|---|---|---|
| **OAuth2 refresh config** | `clientId`, `clientSecret`, `refreshToken`, optional `refreshUrl` | Already have OAuth2 refresh-token credentials. This is the shape the form pre-fills. |
| **Service account config** | `clientEmail`, `privateKey`, optional `scopes` | Want explicit credentials in source. |
| **Service account JSON path** | A file path string | Easiest - point at the downloaded service-account JSON file from the Google Cloud console. The connector reads `client_email` and `private_key` automatically and refreshes the token. Enter it in **Expression** mode. |

:::info
Vertex also ships an **Embedding Provider**. See [Google Vertex](./embedding-providers.md#google-vertex).
:::

## Mistral

EU-hosted Mistral models, including Ministral and Codestral.

Official website: [mistral.ai](https://www.mistral.ai/).

### Configure form

![Configure Model Provider Connection form for Mistral. Description reads 'Initializes the Mistral AI model with the given connection configuration and model configuration.' Fields: API Key*, Model Type* (Select, No Selection), Service URL (Default: https://api.mistral.ai/v1), Maximum Tokens (Default: 512), Temperature (Default: 0.7), HTTP Version (Default: http:HTTP_2_0) set to HTTP_2_0, and Timeout (Default: 60).](/img/genai/develop/components/model-providers/mistral-form-1.png)

![The Mistral form scrolled down, showing Timeout, Forwarded (Default: "disable"), Compression (Default: AUTO), Payload Validation (Default: true), a collapsed Advanced Configurations section, Model Provider Name set to mistralModelprovider, Result Type locked to mistral:ModelProvider, and a Save button.](/img/genai/develop/components/model-providers/mistral-form-2.png)

| Field | Required | Default | Description |
|---|---|---|---|
| **API Key** | Yes | - | The Mistral AI API key. |
| **Model Type** | Yes | - | The Mistral AI model name: `mistral-large-latest`, `mistral-medium-latest`, `mistral-small-latest`, `codestral-latest`, `ministral-8b-latest`, `ministral-3b-latest`. |
| **Service URL** | No | `https://api.mistral.ai/v1` | The base URL of the Mistral AI API endpoint. |
| **Maximum Tokens** | No | `512` | The upper limit for the number of tokens in the response generated by the model. |
| **Temperature** | No | `0.7` | The temperature for controlling randomness in the model's output. Range `0.0`-`1.0`. |
| **Model Provider Name** | Yes | `mistralModelprovider` | Name of the model-provider connection. |
| **Result Type** | Yes | `mistral:ModelProvider` | Type of the variable. Locked. |

Plus the [connection settings shared by all providers](#standard-http-advanced-configurations).

:::note
The **Model Type** dropdown also lists date-pinned IDs (for example `mistral-large-2411`, `codestral-2501`), the `open-*` models, Pixtral, Devstral Small, and Mistral Saba. Mistral has retired all of them. Requests to those IDs fail. See [Mistral's model overview](https://docs.mistral.ai/getting-started/models/models_overview/) for the current lineup and retirement dates.
:::

## Ollama

Local model runner. With the default **Service URL**, nothing leaves the machine. It is useful for offline development, privacy-sensitive flows, and any model Ollama supports.

Official website: [ollama.com](https://ollama.com/).

### Configure form

Ollama exposes Mirostat sampling and other decoding controls that the hosted providers don't.

![Configure Model Provider Connection form for Ollama. Description reads 'Initializes the client with the given connection configuration and model configuration.' Fields: Model Type* (Text/Expression, 'The Ollama model name.'), Service URL (Default: http://localhost:11434), Mirostat Sampling (Default: 0) with options 0 = disabled, 1 = Mirostat, 2 = Mirostat 2.0, Mirostat Eta (Default: 0.1), and Mirostat Tau (Default: 5.0).](/img/genai/develop/components/model-providers/ollama-form-1.png)

![The Ollama form scrolled down, showing Timeout, Forwarded (Default: "disable"), Compression (Default: AUTO), Payload Validation (Default: true), a collapsed Advanced Configurations section, Model Provider Name set to ollamaModelprovider, Result Type locked to ollama:ModelProvider, and a Save button.](/img/genai/develop/components/model-providers/ollama-form-2.png)

| Field | Required | Default | Description |
|---|---|---|---|
| **Model Type** | Yes | - | The Ollama model name. Anything `ollama pull` can fetch (e.g. `llama3.2`, `mistral`, `qwen2.5`). |
| **Service URL** | No | `http://localhost:11434` | The base URL for the Ollama API endpoint. |
| **Mirostat Sampling** | No | `0` | Enable Mirostat sampling for controlling perplexity: `0` = disabled, `1` = Mirostat, `2` = Mirostat 2.0. |
| **Mirostat Eta** | No | `0.1` | Influences how quickly the algorithm responds to feedback from the generated text. A lower value results in slower adjustments, while a higher value makes the model more responsive. |
| **Mirostat Tau** | No | `5.0` | Controls the balance between coherence and diversity of the output. A lower value results in more focused and coherent text. |
| **Context Window Size** | No | `2048` | Sets the size of the context window used to generate the next token. |
| **Repeat Last N** | No | `64` | Sets how far back the model looks to prevent repetition: `0` = disabled, `-1` = context window size. |
| **Repeat Penalty** | No | `1.1` | Sets how strongly to penalize repetitions. A higher value penalizes repetitions more strongly. |
| **Temperature** | No | `0.8` | The temperature of the model. Increasing the temperature makes the model answer more creatively. |
| **Seed** | No | `0` | Sets the random number seed used for generation. A specific number makes the model generate the same text for the same prompt. |
| **Number of Tokens to Predict** | No | `-1` | Maximum number of tokens to predict when generating text. `-1` = infinite generation. |
| **Top K** | No | `40` | Reduces the probability of generating nonsense. A higher value gives more diverse answers, a lower value is more conservative. |
| **Top P** | No | `0.9` | Works together with Top K. A higher value leads to more diverse text, a lower value generates more focused and conservative text. |
| **Min P** | No | `0.0` | Alternative to Top P. The minimum probability for a token to be considered, relative to the probability of the most likely token. |
| **Model Provider Name** | Yes | `ollamaModelprovider` | Name of the model-provider connection. |
| **Result Type** | Yes | `ollama:ModelProvider` | Type of the variable. Locked. |

Plus the [connection settings shared by all providers](#standard-http-advanced-configurations).

:::note
Ollama has **no API key** field. Authentication is implicit because the daemon trusts callers on `localhost`.
:::

## OpenAI

Connects to OpenAI's hosted models (the GPT-5 family, GPT-4o, GPT-4.1, and the o3 reasoning models). The provider can call either the **Chat Completions API** (the default) or the newer **Responses API**, selected with the **API Type** field; see [Chat Completions vs Responses API](#openai-api-type).

Official website: [platform.openai.com](https://platform.openai.com/).

### Configure form

![Configure Model Provider Connection form for OpenAI. Description reads 'Initializes the OpenAI model with the given connection configuration and model configuration.' Fields: API Key*, Model Type* (Select, No Selection), Service URL (Default: https://api.openai.com/v1), Maximum Tokens (Default: 4096), Temperature with value () and a hint that some models do not support it, and Reasoning Effort (Select) described as applying to both the Chat Completions and Responses APIs.](/img/genai/develop/components/model-providers/openai-form-1.png)

![The OpenAI form scrolled down, showing Timeout, Forwarded (Default: "disable"), Compression (Default: AUTO), Payload Validation (Default: true), a collapsed Advanced Configurations section, Model Provider Name set to openaiModelprovider, Result Type locked to openai:ModelProvider, and a Save button.](/img/genai/develop/components/model-providers/openai-form-2.png)

| Field | Required | Default | Description |
|---|---|---|---|
| **API Key** | Yes | - | The OpenAI API key (starts with `sk-…`). Reference a `configurable` in production. |
| **Model Type** | Yes | - | The OpenAI model name: `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `gpt-5.1`, `gpt-5.2`, `gpt-5.2-pro`, `gpt-5.3-codex`, `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano`, `gpt-5.4-pro`, `gpt-5.5`, `gpt-5.5-pro`, `gpt-5.6`, `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini`, `o3`, `o3-pro`. Date-pinned variants (e.g. `gpt-4o-2024-11-20`) are also available. `gpt-5.6` is an alias that always routes to the latest `gpt-5.6-sol` snapshot; `gpt-5.6-sol`, `gpt-5.6-terra`, and `gpt-5.6-luna` pin a specific snapshot. |
| **Service URL** | No | `https://api.openai.com/v1` | The base URL of the OpenAI API endpoint. Override only for OpenAI-compatible gateways. |
| **Maximum Tokens** | No | `4096` | The upper limit for the number of tokens in the response generated by the model. Sent as `max_completion_tokens` on the Chat Completions API and `max_output_tokens` on the Responses API. |
| **Temperature** | No | `()` | The temperature for controlling randomness in the model's output. Some models do not support this parameter, in which case supplying it results in an error. Leave empty for the GPT-5 and o-series reasoning models. |
| **Reasoning Effort** | No | `()` | Reasoning effort level for reasoning-capable models: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`. Applies to both the Chat Completions (`reasoning_effort`) and the Responses (`reasoning.effort`) APIs. Each model accepts only a subset of the values; the combination is validated when the provider is created, so an unsupported pairing fails at initialization with a descriptive error. See [Reasoning effort support by model](#openai-reasoning-effort). |
| **API Type** | No | `CHAT_COMPLETIONS` | The OpenAI endpoint the provider calls: `CHAT_COMPLETIONS` or `RESPONSES`. See [Chat Completions vs Responses API](#openai-api-type). |
| **Model Provider Name** | Yes | `openaiModelprovider` | Name of the model-provider connection. |
| **Result Type** | Yes | `openai:ModelProvider` | Type of the variable. Locked. |

Plus the [connection settings shared by all providers](#standard-http-advanced-configurations).

:::note
`gpt-4-turbo`, `gpt-3.5-turbo`, `gpt-4.1-nano`, `o1`, `o1-pro`, `o3-mini`, and `o4-mini` still work but are scheduled for shutdown by OpenAI on October 23, 2026. The dropdown also lists IDs that OpenAI has already shut down, including `o1-mini`, `chatgpt-4o-latest`, `gpt-4o-audio-preview`, `computer-use-preview`, `codex-mini-latest`, and all `*-chat-latest` and Codex models other than `gpt-5.3-codex`. Requests to those IDs fail. See [OpenAI's deprecations page](https://developers.openai.com/api/docs/deprecations).
:::

### Chat Completions vs Responses API {#openai-api-type}

The **API Type** setting selects which OpenAI endpoint the provider talks to. Everything else in your flow stays the same: both endpoints support the same **Generate** and **Chat** actions, tool calling, and typed responses, so switching is a connection-level change.

| API Type | Endpoint | Notes |
|---|---|---|
| **`CHAT_COMPLETIONS`** *(default)* | `POST /chat/completions` | OpenAI's long-standing chat API. |
| **`RESPONSES`** | `POST /responses` | OpenAI's newer API surface. System prompts are sent as top-level `instructions`, and tool calls travel as typed input/output items. Requests are sent with `store: false`, so OpenAI does not retain them for later retrieval. |

### Reasoning effort support by model {#openai-reasoning-effort}

Reasoning effort applies only to reasoning models. The `gpt-4o` and `gpt-4.1` families are not reasoning models and reject the parameter.

| Model | Accepted values |
|---|---|
| `gpt-5`, `gpt-5-mini`, `gpt-5-nano` | `minimal`, `low`, `medium`, `high` |
| `gpt-5-pro` | `high` |
| `gpt-5.1` | `none`, `low`, `medium`, `high` |
| `gpt-5.2` | `none`, `low`, `medium`, `high`, `xhigh` |
| `gpt-5.2-pro`, `gpt-5.4-pro`, `gpt-5.5-pro` | `medium`, `high`, `xhigh` |
| `gpt-5.3-codex` | `low`, `medium`, `high`, `xhigh` |
| `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano`, `gpt-5.5`, and the `gpt-5.6` family | `none`, `low`, `medium`, `high`, `xhigh` |
| o-series (`o1`, `o1-pro`, `o3`, `o3-mini`, `o3-pro`, `o4-mini`) | Accepted; the value is passed through without a per-model restriction list. |

:::note
The `gpt-5.6` family also accepts a `max` effort level on the OpenAI side, but the connector cannot send it yet. Use `xhigh` as the highest available value.
:::

:::info
The OpenAI package also ships an **Embedding Provider**. See [OpenAI](./embedding-providers.md#openai).
:::

## OpenRouter

OpenRouter routes a single API across many model providers (OpenAI, Anthropic, Mistral, Meta, Cohere, and others). Use it when you want one key and the freedom to swap models by string.

Official website: [openrouter.ai](https://openrouter.ai/).

### Configure form

![Configure Model Provider Connection form for OpenRouter. Description reads 'Initializes the OpenRouter model provider with the given configuration.' Fields: API Key* with a hint to obtain it from https://openrouter.ai/keys, Model Type* (Text/Expression) with example values, Service URL (Default: https://openrouter.ai/api/v1), Site URL with value () sent as the HTTP-Referer header, Site Name with value () sent as the X-OpenRouter-Title header, and Maximum Tokens (Default: 512).](/img/genai/develop/components/model-providers/openrouter-form-1.png)

![The OpenRouter form scrolled down, showing Timeout, Forwarded (Default: "disable"), Compression (Default: AUTO), Payload Validation (Default: true), a collapsed Advanced Configurations section, Model Provider Name set to openrouterModelprovider, Result Type locked to openrouter:ModelProvider, and a Save button.](/img/genai/develop/components/model-providers/openrouter-form-2.png)

| Field | Required | Default | Description |
|---|---|---|---|
| **API Key** | Yes | - | The OpenRouter API key. Obtain one from [openrouter.ai/keys](https://openrouter.ai/keys). |
| **Model Type** | Yes | - | The OpenRouter model to use, as a qualified name. Examples: `openai/gpt-4o`, `anthropic/claude-sonnet-4.6`, `mistralai/mistral-large`, `meta-llama/llama-3.1-70b-instruct`. See OpenRouter's [model list](https://openrouter.ai/models). |
| **Service URL** | No | `https://openrouter.ai/api/v1` | The base URL of the OpenRouter API endpoint. |
| **Site URL** | No | `()` | Optional site URL sent as the `HTTP-Referer` header for OpenRouter attribution. |
| **Site Name** | No | `()` | Optional site name sent as the `X-OpenRouter-Title` header for OpenRouter attribution. |
| **Maximum Tokens** | No | `512` | The upper limit for the number of tokens in the response generated by the model. |
| **Temperature** | No | `()` | The temperature for controlling randomness in the model's output. Leave empty to omit. |
| **Model Provider Name** | Yes | `openrouterModelprovider` | Name of the model-provider connection. |
| **Result Type** | Yes | `openrouter:ModelProvider` | Type of the variable. Locked. |

Plus the [connection settings shared by all providers](#standard-http-advanced-configurations).

:::info
The OpenRouter package also ships an **Embedding Provider**. See [OpenRouter](./embedding-providers.md#openrouter).
:::

## Model provider connections

Once you **save** a model provider, it becomes a reusable project connection that can be accessed throughout your integration and AI flows.

The saved model provider appears in multiple places:

- In the **Connections** tree on the left side of the project explorer, where all project-level connections are listed (for example, `aiWso2modelprovider` or `openaiModelprovider`).

- The integration project's **Design** view wires each artifact to the provider it depends on:

![The integration project Design overview with the left sidebar Connections tree populated with four model-provider connections, and the main canvas wiring three artifacts (chat agent service, HTTP service, MCP service) to their respective model-provider nodes on the right with provider logos.](/img/genai/develop/components/model-providers/22-project-design-multi-providers.png)

- The **Model Providers** panel lists every model provider connection available in the project. Use the **+** button to add a new provider connection, or expand a provider to view its available actions.

![The Model Providers right-side panel listing four model-provider connections - anthropicModelprovider, azureOpenaimodelprovider, openaiModelprovider, wso2ModelProvider - each with a chevron and provider logo.](/img/genai/develop/components/model-providers/21-model-providers-panel-multi.png)

## Editing or replacing a model provider

To change a provider's API key, model name, or any other field after it's been created, click the provider name in the left **Connections** tree. The **Edit Connection** modal opens:

![Edit Connection modal centered on screen with Variable Name field, Variable Type field with edit pencil icon, Update Connection button at the bottom.](/img/genai/develop/components/model-providers/23-edit-connection-model.png)

| Field | What it does |
|---|---|
| **Variable Name** | Rename the connection. Click the pencil icon to edit the name. Updates every reference automatically. |
| **Variable Type** | The Ballerina type of the connection (for example, `ai:Wso2ModelProvider`). |
| **Advanced Configurations** | Shown for providers that have them. Expand to edit HTTP and model parameters. |
| **Update Connection** | Save the change. Existing nodes that referenced the connection continue to work. |

:::tip
Editing a connection follows the same pattern for every component type. Embedding providers, vector stores, knowledge bases, and chunkers all use the same Edit Connection modal.
:::

## What's next

- [Embedding providers](./embedding-providers.md) — Vector embeddings for RAG. The OpenAI, Azure, Vertex, OpenRouter, and Default WSO2 packages also ship embedding providers.
- [Vector stores](./vector-stores.md) — Persist and query embeddings using Pinecone, Weaviate, Qdrant, pgvector, and other backends.
- [Knowledge bases](./knowledge-bases.md) — Managed retrieval sources, including Azure AI Search, that plug directly into RAG flows.
- [Chunkers](./chunkers.md) — Split documents into chunks before embedding for ingestion into a vector store.
