The Plugin exposes SAP Commerce project data and server operations as MCP tools via IntelliJ's built-in [MCP Server](https://plugins.jetbrains.com/plugin/26071-mcp-server). Any MCP-capable AI agent connected to the IDE (Claude, Copilot, Junie, etc.) can query the project's type system, bean system and business processes, and execute against configured HAC/Solr/CCv2 connections without leaving the IDE.

# Why This Matters

An LLM working on a SAP Commerce project is normally blind to it: no access to `*-items.xml`, `*-beans.xml`, business process definitions, or a live server. Without MCP, a developer has to manually paste type definitions, FlexibleSearch results, or log output into the chat for the agent to reason about anything project-specific. That's slow and the context goes stale the moment the model checks it.

These toolsets give the agent direct, structured access to the same data the IDE itself uses:

* Type system, bean system and business process queries hit the project's parsed local model, the same one backing the "Type System" and "Bean System" tool windows, so answers are accurate for the current branch and always up to date.
* FlexibleSearch, SQL, Groovy and ImpEx execution tools run through the project's configured HAC connections, so an agent can query or modify real data on a real environment instead of guessing from source.
* Solr and CCv2 tools extend that same access to search cores and cloud environments: listing builds, checking deployment status, restarting a pod, pulling build logs, all from a chat message instead of switching to a browser tab.

Net effect: an agent can investigate a bug, answer "does this type have that attribute", check what changed in the last deployment, or run a query against a real environment, all grounded in live project state rather than a stale training snapshot or a summary a developer typed up by hand. Filtering and the `FILE` output mode keep large results (a full type system, a huge bean list) from blowing the context window.

> [!IMPORTANT]
> MCP tools run with the same permissions as the IDE's configured connections. Anything reachable through HAC, Solr or CCv2 in the IDE is reachable by an agent using these tools, including data-mutating operations like ImpEx import, Groovy execution and CCv2 deployments.

Each toolset is registered independently (`com.intellij.mcpServer.mcpToolset`). Tools are only available while the corresponding module is enabled for the project.

# API Capabilities

**Output format.** Tools accept an `outputFormat` parameter: `JSON` (inline in the response) or `FILE` (writes the result to a temp file, returns the absolute path). Default is `JSON` unless noted otherwise per tool.

> [!WARNING]
> Tools flagged as mutating in the tables below change server or environment state (data, runtime config, deployments). Several CCv2, Groovy and ImpEx tools write to live environments or execute arbitrary code on a real server. Treat an agent with these tools enabled the same as a developer with HAC/CCv2 credentials: scope connections and review calls before approving them, especially in CI or unattended agent runs.

# Type System

[`TSMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/typeSystem/mcp/src/sap/commerce/toolset/typeSystem/mcp/TSMcpToolset.kt), mirrors the "Type System" tool window, reads `*-items.xml`, no server connection required. All list tools filter by name + `extensions`: `filter` is a case-insensitive substring, or a regex if the value parses as one; `extensions` is a comma-separated allow-list matched exactly against the owning extension; both combine with AND. `sap_commerce_get_type_system` defaults to `FILE` — a full type system dump is large enough to blow the context window; scope it with `extensions` when possible.

| Tool | Default Output | Description |
|---|---|---|
| `sap_commerce_list_item_types` | JSON | `<itemtype>` declarations, e.g. `Product`, `Order`, the core entity types of the type system |
| `sap_commerce_list_atomic_types` | JSON | Primitive/scalar building blocks (e.g. `java.lang.String`, `java.util.Date`); name and `extends` are fully-qualified Java class names |
| `sap_commerce_list_collection_types` | JSON | Types wrapping an element type as a `collection`, `list` or `set` |
| `sap_commerce_list_enum_types` | JSON | Enumerations and their values (e.g. `OrderStatus` with `CREATED`, `COMPLETED`, ...); flags whether values are `dynamic` (resolved at runtime) |
| `sap_commerce_list_map_types` | JSON | Types associating a key type (`argumentType`) with a value type (`returnType`) |
| `sap_commerce_list_relation_types` | JSON | Relations between two item types, with each end's `type`, `qualifier`, `cardinality` and collection kind |
| `sap_commerce_get_type_system` | **FILE** | All of the above in one call, filters by `extensions` only. Scope it or the response gets huge |

# Bean System

[`BSMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/beanSystem/mcp/src/sap/commerce/toolset/beanSystem/mcp/BSMcpToolset.kt), mirrors the "Bean System" tool window, reads `*-beans.xml`. All list tools filter by name + `extensions`. `sap_commerce_get_bean_system` defaults to `FILE` — same reason as `sap_commerce_get_type_system`; scope with `extensions` to reduce output size.

| Tool | Default Output | Description |
|---|---|---|
| `sap_commerce_list_dto_beans` | JSON | `<bean type='bean'>` declarations, plain data-transfer objects (not web-service or event beans) |
| `sap_commerce_list_ws_beans` | JSON | `<bean>` declarations flagged `wsRelated`, DTOs used by web services; a subset of DTO beans |
| `sap_commerce_list_event_beans` | JSON | `<bean type='event'>` declarations, application events |
| `sap_commerce_list_bean_enums` | JSON | `<enum>` declarations in `*-beans.xml`; distinct from type-system enum types (`sap_commerce_list_enum_types`) |
| `sap_commerce_get_bean_system` | **FILE** | All of the above in one call, filters by `extensions` only |

# Business Process

[`BpMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/businessProcess/mcp/src/sap/commerce/toolset/businessProcess/mcp/BpMcpToolset.kt) lists Business Process XML definitions from the project. Source has no class-level description; the single tool below covers everything.

| Tool | Default Output | Description |
|---|---|---|
| `sap_commerce_list_business_processes` | JSON | Name + absolute file path for each business process XML. Filters by `scope` (`CUSTOM` vs `ALL` extensions) + `extensions` |

# HAC

[`HacMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/hac/mcp/src/sap/commerce/toolset/hac/mcp/HacMcpToolset.kt) reports the HAC (Hybris Administration Console) connections configured for the project. Other toolsets' server-execution tools target one of these by name. No filter, single tool.

| Tool | Default Output | Description |
|---|---|---|
| `sap_commerce_list_hac_connections` | JSON | Configured HAC connections, with `authMode` and `supportedByMcp` |

Connections with `authMode=MANUAL` aren't usable by MCP tools yet, since they need interactive browser login. Check `supportedByMcp` before targeting one.

> [!NOTE]
> `authMode=MANUAL` support for MCP tools is planned for a later plugin version. Until then, switch the connection to `AUTOMATIC` auth if you want an agent to use it.

# FlexibleSearch / SQL

[`FxSMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/flexibleSearch/mcp/src/sap/commerce/toolset/flexibleSearch/mcp/FxSMcpToolset.kt) executes against a live server via HAC, requires an authenticated connection. No filter; query text is the input.

| Tool | Default Output | Description |
|---|---|---|
| `sap_commerce_execute_flexible_search` | JSON | Runs a FlexibleSearch query |
| `sap_commerce_execute_sql` | JSON | Runs a raw SQL query |
| `sap_commerce_execute_and_transform_flexible_search` | JSON | Runs a FlexibleSearch query, then converts the result rows to ImpEx via the `fxs-to-impex` transformer, resolving FK values to natural keys, enum codes and localized attributes through the type system. Output is a ready-to-import ImpEx script, not raw query rows, useful for turning a query result straight into re-importable or shareable data |

# ImpEx

[`ImpExMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/impex/mcp/src/sap/commerce/toolset/impex/mcp/ImpExMcpToolset.kt) runs and validates ImpEx scripts: server-side import/validate via HAC, or a local syntax-only check. No filter.

| Tool | Default Output | Mutates | Description |
|---|---|---|---|
| `sap_commerce_execute_impex` | JSON | **Yes** | Runs on the server via HAC. `validate=true` does a server-side dry run through the real import pipeline (type system, interceptors, persistence constraints) instead of importing |
| `sap_commerce_validate_impex_syntax` | JSON | No | Local, IDE-editor-equivalent syntax check only, no server round-trip. Accepts inline `content` or an existing `filePath` |

> [!TIP]
> `sap_commerce_validate_impex_syntax` is local and safe to run freely, no HAC connection or committed changes. Reach for `sap_commerce_execute_impex` with `validate=true` only when you need the server-side pipeline (interceptors, persistence constraints) that the local check can't reach.

# Groovy

[`GroovyMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/groovy/mcp/src/sap/commerce/toolset/groovy/mcp/GroovyMcpToolset.kt) runs Groovy scripts on the server via HAC, or converts a Groovy script to ImpEx through a registered transformer. No filter.

| Tool | Default Output | Mutates | Description |
|---|---|---|---|
| `sap_commerce_execute_groovy` | JSON | **Yes** | Runs arbitrary Groovy on the target server |
| `sap_commerce_transform_groovy` | JSON | No | Wraps a Groovy script as an ImpEx `Script` item plus a `ScriptingJob` via the `groovy-to-impex-script` transformer, so it can be imported and scheduled/triggered like any other CronJob instead of run ad hoc through the console |

# Solr

[`SolrMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/solr/mcp/src/sap/commerce/toolset/solr/mcp/SolrMcpToolset.kt) queries and inspects the project's configured Solr servers: run a query against a core, list cores on a server, or list the configured connections themselves. No filter.

| Tool | Default Output | Description |
|---|---|---|
| `sap_commerce_solr_query` | JSON | Executes a query against a configured Solr server |
| `sap_commerce_solr_list_cores` | JSON | Lists available cores |
| `sap_commerce_list_solr_connections` | JSON | Configured Solr connections for the project |

# Logging

[`LoggingMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/logging/mcp/src/sap/commerce/toolset/logging/mcp/LoggingMcpToolset.kt) reads and changes logger levels on a server via HAC.

| Tool | Default Output | Mutates | Description |
|---|---|---|---|
| `sap_commerce_list_loggers` | JSON | No | Declared loggers and current levels. Filters by name |
| `sap_commerce_update_logger_level` | JSON | **Yes** | Sets a single logger's level. No filter |

# CCv2

[`CCv2McpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/ccv2/mcp/src/sap/commerce/toolset/ccv2/mcp/CCv2McpToolset.kt) talks to SAP Cloud Portal / CCv2 API, requires a configured subscription and API token (see [Integrations: CCv2](Integrations:-CCv2)). No filter; tools target specific subscriptions/environments/codes. `sap_commerce_ccv2_download_build_logs` has no `outputFormat` param — it always writes to a local temp directory and returns the path.

| Tool | Default Output | Mutates | Description |
|---|---|---|---|
| `sap_commerce_ccv2_list_subscriptions` | JSON | No | Subscriptions configured in the plugin's CCv2 settings |
| `sap_commerce_ccv2_list_environments` | JSON | No | Environments for a subscription |
| `sap_commerce_ccv2_list_builds` | JSON | No | Recent builds for a subscription, excludes deleted |
| `sap_commerce_ccv2_get_build` | JSON | No | Details for a specific build by code |
| `sap_commerce_ccv2_create_build` | JSON | **Yes** | Triggers a build from a Git branch |
| `sap_commerce_ccv2_list_deployments` | JSON | No | Deployments for a subscription |
| `sap_commerce_ccv2_deploy_build` | JSON | **Yes** | Deploys a build to an environment |
| `sap_commerce_ccv2_get_deployment_status` | JSON | No | Status of a deployment by code |
| `sap_commerce_ccv2_list_environment_services` | JSON | No | Services (pods/replicas) running in an environment |
| `sap_commerce_ccv2_restart_service_pod` | JSON | **Yes** | Restarts a specific replica |
| `sap_commerce_ccv2_list_environment_endpoints` | JSON | No | Public endpoint URLs for an environment |
| `sap_commerce_ccv2_toggle_endpoint_maintenance` | JSON | **Yes** | Flips maintenance mode on an endpoint |
| `sap_commerce_ccv2_list_data_backups` | JSON | No | Data backups for an environment, newest first |
| `sap_commerce_ccv2_list_scheduled_activities` | JSON | No | Scheduled maintenance activities, newest first |
| `sap_commerce_ccv2_download_build_logs` | **FILE only** | No | Downloads and extracts build logs to a local temp dir |
| `sap_commerce_ccv2_unscramble_log` | JSON | No | Decodes a scrambled CCv2 JSON exception into a readable stack trace |
| `sap_commerce_ccv2_set_credentials` | JSON | **Yes** | Stores OAuth client_id/secret in the IDE credential store |

# Transformers

[`TransformerMcpToolset`](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/mcp/src/sap/commerce/toolset/shared/mcp/TransformerMcpToolset.kt) lists the `Transformer` extension-point implementations registered in the project: converters that turn a query or script into another language's source. Single tool, filters by `languageId` (matched against the output language, e.g. `ImpEx`, `FlexibleSearch`, `PolyglotQuery`).

| Tool | Default Output | Description |
|---|---|---|
| `sap_commerce_list_transformers` | JSON | Registered transformers, optionally filtered by `languageId` |

## Registered Transformers

| Id | Input | Output | Description | Used by |
|---|---|---|---|---|
| `fxs-to-impex` | FlexibleSearch | ImpEx | Converts query results to ImpEx, resolving FK values to natural keys, enum codes and localized attributes through the type system | `sap_commerce_execute_and_transform_flexible_search` |
| `groovy-to-impex-script` | Groovy | ImpEx | Wraps a Groovy script as an ImpEx `Script` item plus a `ScriptingJob`, so it can be scheduled as a CronJob | `sap_commerce_transform_groovy` |
| `impexValueLine-to-fxs` | ImpEx (value line) | FlexibleSearch | Converts an ImpEx value-line statement (e.g. a subselect in an `INSERT_UPDATE` row) to a FlexibleSearch query | IDE quick action (line marker), not yet wired to a dedicated MCP tool |
| `impexValueLine-to-pgq` | ImpEx (value line) | PolyglotQuery | Converts an ImpEx value-line statement to PolyglotQuery | IDE quick action (line marker), not yet wired to a dedicated MCP tool |

The last two operate on a single ImpEx value-line statement rather than a whole file; they show up in `sap_commerce_list_transformers`, but an agent currently has no dedicated tool to invoke them directly.
