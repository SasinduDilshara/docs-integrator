---
sidebar_position: 4
title: Memory
description: Reference for configuring AI agent memory in WSO2 Integrator — short-term in-memory, MSSQL, Redis, PostgreSQL, SQLite, Amazon DynamoDB, custom stores, overflow strategy, and the state after memory is attached.
keywords: [wso2 integrator, ai agent, memory, short term memory, memory store, mssql, redis, postgresql, sqlite, dynamodb, session]
---

# Memory

Memory is the infrastructure enabling AI systems to store, recall, and utilize past interactions to deliver personalized, continuous, and context-aware experiences. It transforms stateless models into persistent, long-term assistants by managing short-term conversations and long-term user preferences.

## Configure memory

Click **Open Agent**, and then click **+ Add Memory** on the AI Agent node. The **Configure Memory** panel opens on the right.

![The Configure Memory panel beside the hrAgent canvas, where the AI Agent node shows a + Add Memory button. The panel has a Select Memory dropdown set to Short Term Memory with the description 'Initializes short-term memory with an optional store and overflow configuration.', a Store field (Default: In-Memory Short Term Memory Store) with a Select/Expression toggle, an empty list reading 'No items available. Create one below.' and a + Create New Memory Store link, an Overflow Configuration field (Default: Overflow Trim Configuration) with a Record/Expression toggle and value \{\}, a Memory Name field set to aiShorttermmemory, and a Save button.](/img/genai/develop/agents/memory-configure-memory.png)

| Field | Required | Description |
|---|---|---|
| **Select Memory*** | Yes | Specifies the memory strategy used by the agent. Currently, the supported option is **Short Term Memory**. |
| **Store** | No | The memory store to use. If not provided, an in-memory store is used. Available options are **In-Memory Short Term Memory Store** and the database-backed **MSSQL**, **Redis**, **PostgreSQL**, **SQLite**, and **Amazon DynamoDB** short term memory stores. The same store persists both the conversation history and human-in-the-loop pause checkpoints, so a store with a durable backend makes both durable. Click **+ Create New Memory Store** to create one. See [Add memory store](#add-memory-store). |
| **Overflow Configuration** | No | The strategy that handles overflow when the memory window reaches its limit. If not provided, trimming is used. Default: **Overflow Trim Configuration**. See [Overflow configuration](#overflow-configuration). |
| **Memory Name*** | Yes | The variable name used in the generated source code. The default value is `aiShorttermmemory`. |

After saving, the AI Agent block on the canvas expands to include a Memory sub-block. See [Agent after memory is attached](#agent-after-memory-is-attached).

## Add memory store

The **Store** field determines where the conversation history is stored.

Click **+ Create New Memory Store** to open the **Select Memory Store** picker.

![The Select Memory Store panel with a search box and six cards: In Memory Short Term Memory Store ('Provides an in-memory chat message store.'), Amazon DynamoDB Short Term Memory Store ('Represents a DynamoDB-backed short-term memory store for messages.'), MSSQL Short Term Memory Store ('Represents an MS SQL-backed short-term memory store for messages.'), PostgreSQL Short Term Memory Store ('Represents a PostgreSQL-backed short-term memory store for messages.'), Redis Short Term Memory Store ('Represents a Redis-backed short-term memory store for messages.'), and SQLite Short Term Memory Store ('Represents a SQLite-backed short-term memory store for messages.').](/img/genai/develop/agents/memory-select-memory-store.png)

| Store | Module | Survives restart? | Recommended use |
|---|---|---|---|
| **In Memory Short Term Memory Store** | `ballerina/ai` | No — data is stored only in process memory. | Suitable for most agents. Lightweight, fast, and requires no additional infrastructure. |
| **MSSQL Short Term Memory Store** | [`ballerinax/ai.memory.mssql`](https://central.ballerina.io/ballerinax/ai.memory.mssql/latest) | Yes — backed by an MSSQL database. | Suitable for long-running conversations, audit/compliance requirements, and conversations that span multiple sessions. |
| **Redis Short Term Memory Store** | [`ballerinax/ai.memory.redis`](https://central.ballerina.io/ballerinax/ai.memory.redis/latest) | Yes — subject to your Redis persistence settings. | Suitable for low-latency shared memory, especially when several integration replicas serve the same sessions. |
| **PostgreSQL Short Term Memory Store** | [`ballerinax/ai.memory.postgresql`](https://central.ballerina.io/ballerinax/ai.memory.postgresql/latest) | Yes — backed by a PostgreSQL database. | Same use cases as MSSQL, for teams already running PostgreSQL. |
| **SQLite Short Term Memory Store** | [`ballerinax/ai.sqlite`](https://central.ballerina.io/ballerinax/ai.sqlite/latest) | Yes — when backed by a SQLite database file. A `jdbc:sqlite::memory:` database is lost on shutdown. | Suitable for durable single-node memory without running a database server; local development and lightweight deployments. |
| **Amazon DynamoDB Short Term Memory Store** | [`ballerinax/ai.aws.dynamodb`](https://central.ballerina.io/ballerinax/ai.aws.dynamodb/latest) | Yes — backed by an Amazon DynamoDB table. | Suitable for serverless, AWS-native deployments with on-demand scaling. |

For backends that are not available in the picker (for example, MySQL), implement the `ai:Memory` interface in a custom class. See [Custom memory](#custom-memory).

### Creating an in-memory short-term memory store

Selecting **In Memory Short Term Memory Store** opens the **Create Memory Store** form for an in-memory memory store. This form has no required parameters.

![Create Memory Store form for the in-memory store. Description reads 'Initializes a new in-memory store.' followed by the banner 'This operation has no required parameters. Optional settings can be configured below.' Fields: Size (Default: 10) with description 'The maximum capacity for stored messages.' and a Number/Expression toggle, Memory Store Name set to aiInmemoryshorttermmemorystore, Result Type locked to ai:InMemoryShortTermMemoryStore, and a Save button.](/img/genai/develop/agents/memory-in-memory-store-form.png)

Configure the following settings and save the configuration.

| Field | Required | Description |
|---|---|---|
| **Size** | No | The maximum number of interactive messages stored per session. Default: `10`. Must be at least `3`. |
| **Memory Store Name*** | Yes | The variable name used for the generated memory store. Default: `aiInmemoryshorttermmemorystore`. |
| **Result Type*** | Yes | The generated result type. Default: `ai:InMemoryShortTermMemoryStore`. |

### Creating an MSSQL short-term memory store

Selecting **MSSQL Short Term Memory Store** opens the **Create Memory Store** form for an MSSQL-backed memory store.

Creating the chat messages table and, if you use human-in-the-loop, the checkpoint table is a prerequisite. See the [`ai.memory.mssql` module documentation](https://central.ballerina.io/ballerinax/ai.memory.mssql/latest) for the required schemas.

![Create Memory Store form for MSSQL. Description reads 'Initializes the MS SQL-backed short-term memory store.' with a note that creating the chat messages table and the checkpoint table is a pre-requisite. Fields: MS SQL Client* (Record/Expression, value new ("", (), (), (), 0, "", (), ())), Max Messages Per Key (Default: 20, Number/Expression), Cache Config (Record/Expression, value ()), Table Name (Default: "ChatMessages", Text/Expression), and Checkpoint Table Name (Default: "Checkpoints", Text/Expression).](/img/genai/develop/agents/memory-mssql-store-form.png)

| Field | Required | Description |
|---|---|---|
| **MS SQL Client*** | Yes | The MSSQL client or database configuration used to connect to the database. Supports both **Record** and **Expression** modes. The default value initializes an `mssql:Client`: `new ("", (), (), (), 0, "", (), ())`. Configure the required connection details such as host, username, password, database name, and port. |
| **Max Messages Per Key** | No | The maximum number of interactive messages stored per session ID. Default: `20`. When the limit is reached, the [overflow configuration](#overflow-configuration) decides which messages are removed. |
| **Cache Config** | No | Configures an optional in-memory cache layer on top of the SQL store. This helps reduce database round-trips for frequently accessed sessions. Default: `()`. |
| **Table Name** | No | The database table used to store chat messages. Create this table before use. Must start with a letter or underscore and contain only letters, digits, and underscores. Default: `"ChatMessages"`. |
| **Checkpoint Table Name** | No | The database table holding human-in-the-loop pause checkpoints. Create this table before using human-in-the-loop. Must start with a letter or underscore and contain only letters, digits, and underscores. Default: `"Checkpoints"`. |
| **Memory Store Name*** | Yes | The variable name used for the generated memory store. Default: `mssqlShorttermmemorystore`. |
| **Result Type*** | Yes | The generated result type. Default: `mssql:ShortTermMemoryStore`. |

In an agent hosted on `ai:Listener`, each chat request's `sessionId` is used as the key for storing conversation messages in the database table. Inspecting this table directly can help debug and analyze conversations.

### Creating a Redis short-term memory store

Selecting **Redis Short Term Memory Store** opens the **Create Memory Store** form for a Redis-backed memory store.

![Create Memory Store form for Redis. Description reads 'Initializes the Redis-backed short-term memory store.' Fields: Redis Client* (Record/Expression, value new (\{\})), Max Messages Per Key (Default: 20, Number/Expression), Cache Config (Record/Expression, value ()), Key Prefix (Default: "chat_memory", Text/Expression), Memory Store Name set to redisShorttermmemorystore, Result Type locked to redis:ShortTermMemoryStore, and a Save button.](/img/genai/develop/agents/memory-redis-store-form.png)

| Field | Required | Description |
|---|---|---|
| **Redis Client*** | Yes | The Redis client or connection configuration used to connect to the Redis server. Supports both **Record** and **Expression** modes. The default value `new ({})` initializes a `redis:Client` with the default connection configuration. Provide a `redis:ConnectionConfig` record (connection URI or host/port with authentication, connection pooling, cluster mode, and TLS options) or an existing `redis:Client`. |
| **Max Messages Per Key** | No | The maximum number of interactive messages stored per session ID. Default: `20`. When the limit is reached, the [overflow configuration](#overflow-configuration) decides which messages are removed. |
| **Cache Config** | No | Configures an optional in-memory cache layer on top of Redis. This helps reduce Redis round-trips for frequently accessed sessions. Default: `()`. |
| **Key Prefix** | No | The prefix for the Redis keys that store chat messages. A session's messages are stored under `<prefix>:<sessionId>:system` and `<prefix>:<sessionId>:interactive`. Default: `"chat_memory"`. |
| **Memory Store Name*** | Yes | The variable name used for the generated memory store. Default: `redisShorttermmemorystore`. |
| **Result Type*** | Yes | The generated result type. Default: `redis:ShortTermMemoryStore`. |

Whether the conversation history survives a restart depends on your Redis persistence settings (RDB/AOF).

### Creating a PostgreSQL short-term memory store

Selecting **PostgreSQL Short Term Memory Store** opens the **Create Memory Store** form for a PostgreSQL-backed memory store.

Creating the chat messages table and, if you use human-in-the-loop, the checkpoint table is a prerequisite. See the [`ai.memory.postgresql` module documentation](https://central.ballerina.io/ballerinax/ai.memory.postgresql/latest) for the required schemas.

![Create Memory Store form for PostgreSQL. Description reads 'Initializes the PostgreSQL-backed short-term memory store.' with a note that creating the chat messages table and the checkpoint table is a pre-requisite. Fields: Database Connection* (Record/Expression, value \{database: ""\}), Max Messages Per Key (Default: 20, Number/Expression), Table Name (Default: "chat_messages", Text/Expression) with a note that PostgreSQL folds unquoted identifiers to lower case, and Checkpoint Table Name (Default: "checkpoints", Text/Expression).](/img/genai/develop/agents/memory-postgresql-store-form.png)

| Field | Required | Description |
|---|---|---|
| **Database Connection*** | Yes | The PostgreSQL client or database configuration used to connect to the database. Supports both **Record** and **Expression** modes. The default value `{database: ""}` shows the only mandatory field, the database name. Add the host, username, password, port, and optional client options and connection pool settings as needed, or provide an existing `postgresql:Client`. |
| **Max Messages Per Key** | No | The maximum number of interactive messages stored per session ID. Default: `20`. When the limit is reached, the [overflow configuration](#overflow-configuration) decides which messages are removed. |
| **Table Name** | No | The database table used to store chat messages. Create this table before use. Must start with a letter or underscore and contain only letters, digits, and underscores. Note that PostgreSQL folds unquoted identifiers to lower case. Default: `"chat_messages"`. |
| **Checkpoint Table Name** | No | The database table holding human-in-the-loop pause checkpoints. Create this table before using human-in-the-loop. Must start with a letter or underscore and contain only letters, digits, and underscores. Note that PostgreSQL folds unquoted identifiers to lower case. Default: `"checkpoints"`. |
| **Memory Store Name*** | Yes | The variable name used for the generated memory store. Default: `postgresqlShorttermmemorystore`. |
| **Result Type*** | Yes | The generated result type. Default: `postgresql:ShortTermMemoryStore`. |

### Creating a SQLite short-term memory store

Selecting **SQLite Short Term Memory Store** opens the **Create Memory Store** form for a SQLite-backed memory store. SQLite provides durable, file-backed memory without running a separate database server.

Creating the chat messages table and, if you use human-in-the-loop, the checkpoint table is a prerequisite. See the [`ai.sqlite` module documentation](https://central.ballerina.io/ballerinax/ai.sqlite/latest) for the required schemas.

![Create Memory Store form for SQLite. Description reads 'Initializes the SQLite-backed short-term memory store.' with a note that creating the chat messages table and the checkpoint table is a pre-requisite. Fields: Database Connection* (Record/Expression, value \{url: ""\}), Maximum Messages Per Key (Default: 20, Number/Expression, must be a positive integer), Table Name (Default: "chat_messages", Text/Expression), and Checkpoint Table Name (Default: "checkpoints", Text/Expression).](/img/genai/develop/agents/memory-sqlite-store-form.png)

| Field | Required | Description |
|---|---|---|
| **Database Connection*** | Yes | The SQLite JDBC client or database configuration used to connect to the database. Supports both **Record** and **Expression** modes. The default value `{url: ""}` shows the mandatory field, the JDBC **URL**. It must start with `jdbc:sqlite:` — for example, `jdbc:sqlite:./chat.db` for a file-backed database or `jdbc:sqlite::memory:` for an in-process one. Optionally add session **Options** (journal mode, busy timeout) and a **Connection Timeout** (default `30` seconds), or provide an existing `jdbc:Client`. |
| **Maximum Messages Per Key** | No | The maximum number of interactive messages stored per session ID. Must be a positive integer. Default: `20`. When the limit is reached, the [overflow configuration](#overflow-configuration) decides which messages are removed. |
| **Table Name** | No | The database table used to store chat messages. Create this table before use. Must start with a letter or underscore and contain only letters, digits, and underscores. Default: `"chat_messages"`. |
| **Checkpoint Table Name** | No | The database table holding human-in-the-loop pause checkpoints. Create this table before using human-in-the-loop. Must start with a letter or underscore and contain only letters, digits, and underscores. Default: `"checkpoints"`. |
| **Memory Store Name*** | Yes | The variable name used for the generated memory store. Default: `sqliteShorttermmemorystore`. |
| **Result Type*** | Yes | The generated result type. Default: `sqlite:ShortTermMemoryStore`. |

:::note
SQLite is a single-writer database, so the store pins its connection pool to a single connection. A `jdbc:sqlite::memory:` database lives in the integration process and loses its data on shutdown — use a file-backed URL for memory that must survive restarts.
:::

### Creating an Amazon DynamoDB short-term memory store

Selecting **Amazon DynamoDB Short Term Memory Store** opens the **Create Memory Store** form for a DynamoDB-backed memory store.

![Create Memory Store form for Amazon DynamoDB. Description reads 'Initializes the DynamoDB-backed short-term memory store.' Fields: Database Connection* (Record/Expression, value \{awsCredentials: \{accessKeyId: "", secretAccessKey: ""\}, region: ""\}), Max Messages Per Key (Default: 20, Number/Expression), Table Configuration (Default: \{\}, Record/Expression) described as the configuration for the DynamoDB table including the table name, auto-create, billing mode, provisioned throughput, read consistency, tags, and server-side encryption, Memory Store Name set to dynamodbShorttermmemorystore, Result Type locked to dynamodb:ShortTermMemoryStore, and a Save button.](/img/genai/develop/agents/memory-dynamodb-store-form.png)

| Field | Required | Description |
|---|---|---|
| **Database Connection*** | Yes | The DynamoDB client or connection configuration used to connect to Amazon DynamoDB. Supports both **Record** and **Expression** modes. The default value `{awsCredentials: {accessKeyId: "", secretAccessKey: ""}, region: ""}` shows the mandatory fields of a `dynamodb:ConnectionConfig` record: the AWS credentials and the region. Alternatively, provide an existing `dynamodb:Client`. |
| **Max Messages Per Key** | No | The maximum number of interactive messages stored per session ID. Default: `20`. When the limit is reached, the [overflow configuration](#overflow-configuration) decides which messages are removed. |
| **Table Configuration** | No | Configures the DynamoDB table that backs the store, including the table name, whether to auto-create the table, billing mode, provisioned throughput, read consistency, tags, and server-side encryption. Default: `{}`. See the table below. |
| **Memory Store Name*** | Yes | The variable name used for the generated memory store. Default: `dynamodbShorttermmemorystore`. |
| **Result Type*** | Yes | The generated result type. Default: `dynamodb:ShortTermMemoryStore`. |

The **Table Configuration** record contains the following fields:

| Field | Default | Description |
|---|---|---|
| **Table Name** | `"chat_memory"` | The DynamoDB table used to store chat messages. Must be 3–255 characters long and contain only letters, digits, underscores, dots, and hyphens. |
| **Create Table If Not Exists** | `true` | Whether the store creates the backing table when it does not already exist. Table creation requires the `dynamodb:DescribeTable` and `dynamodb:CreateTable` IAM permissions. Set to `false` when the table is provisioned out of band (for example, via IaC) and the runtime role is restricted to data-plane permissions. |
| **Billing Mode** | `dynamodb:PAY_PER_REQUEST` | The billing mode requested when the store creates the table. The default is on-demand, which differs from the AWS `CreateTable` default of `PROVISIONED`. Set to `dynamodb:PROVISIONED` (and provide the capacity units below) for provisioned-capacity tables. Ignored when the table already exists. |
| **Read Capacity Units** / **Write Capacity Units** | `5` / `5` | The throughput to provision when **Billing Mode** is `dynamodb:PROVISIONED`. |
| **Consistent Reads** | `false` | Whether reads use strongly consistent reads. Strongly consistent reads cost twice the read capacity units of eventually consistent reads; enable only when strong consistency is required. |
| **Tags** | `()` | Optional tags applied to the table when the store creates it. |
| **Server-Side Encryption** | `()` | Optional server-side encryption settings applied when the store creates the table. If omitted, the table uses the default AWS-owned encryption key. |

:::note
The store keys items by a `MemoryKey` partition key and a `MessageId` sort key. Session IDs beginning with `checkpoint#` are reserved for human-in-the-loop pause checkpoints and are rejected.
:::

## Overflow configuration

Memory works as a sliding window measured in messages, not tokens. The window size is the store's message limit: **Size** for the in-memory store and **Max Messages Per Key** for the database-backed stores. The system message is stored separately and does not count toward the limit. When adding new messages would push the number of stored interactive messages over the limit, the **Overflow Configuration** determines how the older messages are handled.

| Strategy | Behavior | Configuration |
|---|---|---|
| **Overflow Trim Configuration** (`ai:TrimOverflowHandlerConfiguration`) *(default)* | Removes the oldest interactive messages, `trimCount` at a time, until the new messages fit within the window. | Optional: `trimCount` (default `1`) |
| **Model-assisted** (`ai:ModelAssistedOverflowHandlerConfiguration`) | Summarizes the older messages into a single assistant message using a model, keeping the latest user message intact. | Optional: `model` (defaults to the Default WSO2 model provider) and `prompt` (defaults to a built-in summarization prompt) |

The message limit does not account for the model's context window. If your messages are long, lower the limit or use the model-assisted strategy so the conversation stays within the model's context.

## Agent after memory is attached

After memory is configured, the AI Agent block on the canvas displays the attached memory configuration as a sub-block. The sub-block shows the icon of the configured memory store, and the store itself appears under **Connections** in the project explorer.

![The hrAgent canvas after memory has been attached. The AI Agent block now has an inner Memory block labelled ShortTermMemory with a Redis icon, between the agent name (AI Agent / hrAgent) and the HR Assistant instructions. The project explorer on the left lists redisShorttermmemorystore under Connections.](/img/genai/develop/agents/memory-agent-with-memory-attached.png)

## Sessions and isolation

Regardless of the configured memory store, each session ID maintains its own isolated conversation history. If multiple users interact with the same agent simultaneously, their conversations remain separate.

```text
sessionId = "user-alice-1234"  ────►  Alice's history
sessionId = "user-bob-5678"    ────►  Bob's history
sessionId = "user-alice-9999"  ────►  Alice's other conversation
```

The session ID is included in every chat request through `ai:ChatReqMessage.sessionId`. The listener automatically reads and manages memory using this value.

## Custom memory

For storage backends that are not available in the memory store picker, implement the `ai:Memory` interface in a custom class. The interface is defined in the `ballerina/ai` module as follows.

```ballerina
public type Memory isolated object {
    public isolated function get(string sessionId) returns ChatMessage[]|MemoryError;

    public isolated function update(
            string sessionId,
            ChatMessage|ChatMessage[] message)
            returns MemoryError?;

    public isolated function delete(string sessionId) returns MemoryError?;
};
```

The following example shows a minimal MySQL-backed implementation. MySQL is not available in the picker, so it is a typical case for a custom store.

```ballerina
public isolated class MySqlMemory {
    *ai:Memory;

    private final mysql:Client db;

    public isolated function init(mysql:Client db) {
        self.db = db;
    }

    public isolated function get(string key)
            returns ai:ChatMessage[]|ai:MemoryError {
        // Load messages for `key` from the database and return them.
        return [];
    }

    public isolated function update(
            string key,
            ai:ChatMessage|ai:ChatMessage[] message)
            returns ai:MemoryError? {
        // Append messages.
    }

    public isolated function delete(string key)
            returns ai:MemoryError? {
        // Clear messages for the session.
    }
}
```

## Editing memory after it is attached

To update the memory configuration after it has been created:

1. Click the **Memory** sub-block inside the AI Agent block on the canvas.
2. The **Configure Memory** panel opens with the existing configuration.
3. Update the required settings and click **Save**.

To change the underlying memory store:

1. Open **Configure Memory** and go to the **Store** field.
2. Select a different store or click **+ Create New Memory Store**.
3. Save the configuration.

## Designing memory for your agent

The following table provides general recommendations for choosing a memory setup.

| Situation | Recommended setup |
|---|---|
| Getting started with a new chat agent | Use the default configuration — **Short Term Memory** with the **In Memory Short Term Memory Store** and the default overflow configuration. |
| The agent needs to retain conversations across restarts | Configure **Short Term Memory** with a database-backed store — **MSSQL**, **PostgreSQL**, **SQLite**, **Redis**, or **Amazon DynamoDB**. |
| Several integration replicas must share session state with low latency | Configure **Redis Short Term Memory Store**. |
| Durable memory without running a database server | Configure **SQLite Short Term Memory Store** with a file-backed URL. |
| Serverless deployment on AWS | Configure **Amazon DynamoDB Short Term Memory Store**. |
| You want to use a backend that is not in the picker (for example, MySQL) | Implement a custom `ai:Memory` implementation. |
| You do not want conversation context to persist across requests | Call the agent's `run` method without a session ID instead of using `ai:Listener`. See [Creating an agent](creating-an-agent.md). |
| Multiple agents need to share the same conversation memory | Configure the same database-backed memory store for all related agents. |

## What's next

- **[Observability](observability.md)** — Trace LLM and tool calls as the agent runs, including the messages loaded from memory.
- **[Evaluations](evaluations/overview.md)** — Learn how to prevent regressions in AI agent quality.
