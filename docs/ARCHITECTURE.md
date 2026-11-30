# Architecture

**Exchange asset:** `json-logger` (`mule-plugin`), a Java SDK extension (`mule-extension` packaging, parent `mule-modules-parent` 1.9.0) for Java 17. It adds the `json-logger:logger` operation and the `json-logger:logger-scope` scope to a Mule application.

## Context

```mermaid
flowchart LR
    App[Mule application] -->|logger and logger-scope| Ext[json-logger extension]
    Ext -->|JSON entries| Log[SLF4J logger of the category]
    Ext -.->|optional external destination| Dest[JMS, AMQP or Anypoint MQ]
    Pipeline[Azure Pipelines library pipeline] -->|publishes releases| Exchange[Anypoint Exchange]
    Exchange -->|mule-plugin dependency| App
```

## Main flow: the logger operation

```mermaid
sequenceDiagram
    participant F as Flow
    participant O as JsonloggerOperations
    participant C as JsonloggerConfiguration
    participant M as JsonMasker
    participant L as SLF4J logger
    participant Q as LogEventSingleton
    F->>O: logger with message, content and priority
    O->>C: get or set the start time of the correlation ID
    alt priority enabled for the category
        O->>O: drop disabled fields and resolve content
        opt JSON content parsed and masking fields set
            O->>M: mask the content
        end
        O->>L: write the JSON entry
        opt external destination accepts the category
            O->>Q: publish the entry to the ring buffer
        end
    end
    O-->>F: success
```

The start time is removed when the flow completes. A field that fails to resolve is logged as `Error parsing expression. See logs for details.` and the flow goes on.

When its priority is enabled, the scope writes one entry before its processors (`<scopeTracePoint>_BEFORE`) and one after them (`<scopeTracePoint>_AFTER`), or an `EXCEPTION_SCOPE` entry at `ERROR` when they fail, and then propagates the error. It takes the name of the global configuration (`configurationRef`) and finds it in `ConfigsSingleton`.

## Module map

| Responsibility | Source path |
|---|---|
| Extension declaration, exported DataWeave module | `src/main/java/org/mule/extension/jsonlogger/internal/JsonloggerExtension.java` |
| Global configuration and elapsed-time cache | `src/main/java/org/mule/extension/jsonlogger/internal/JsonloggerConfiguration.java` |
| Logger operation and logger scope | `src/main/java/org/mule/extension/jsonlogger/internal/JsonloggerOperations.java` |
| Data masking | `src/main/java/org/mule/extension/jsonlogger/internal/datamask/JsonMasker.java` |
| External destinations (JMS, AMQP, Anypoint MQ) | `src/main/java/org/mule/extension/jsonlogger/internal/destinations/` |
| Shared objects: configurations, object mapper, log event ring buffer | `src/main/java/org/mule/extension/jsonlogger/internal/singleton/` |
| Registration of the shared objects | `src/main/resources/META-INF/org/mule/runtime/core/config/registry-bootstrap.properties` |
| DataWeave helpers used by the default `content` | `src/main/resources/modules/JSONLoggerModule.dwl` |
| Global configuration schema | `src/main/resources/schema/loggerConfig.json` |
| Logger operation schema | `src/main/resources/schema/loggerProcessor.json` |
| Scope trace point schema | `src/main/resources/schema/loggerScopeProcessor.json` |
| Mule test resources | `src/test/resources/` |

## Schema generation

The parameters of the global configuration and of the logger operation are declared as JSON Schema, not as handwritten Java. The destination parameter and the destination classes are handwritten.

| Setting (`pom.xml`) | Value |
|---|---|
| Plugin | `jsonschema2pojo-maven-plugin` 0.5.1, goal `generate` |
| Annotator | `org.mule.custom.annotation.utils.CustomMuleAnnotator`, from `jsonschema2pojo-mule-annotations` 1.2.0; the schemas carry its settings in `sdk` blocks |
| Input | `src/main/resources/schema` |
| Output | `target/generated-sources` |
| Package | `org.mule.extension.jsonlogger.api.pojos` |

The Java code uses the generated `LoggerConfig` (extended by `JsonloggerConfiguration`), `LoggerProcessor`, `Priority`, `TracePoint` and `ScopeTracePoint`. To change a generated parameter, edit the schema and rebuild; never edit `target/generated-sources`. The parameters of the scope are declared in `JsonloggerOperations.loggerScope`, with the generated `Priority` and `ScopeTracePoint` types.

## Data masking

`contentFieldsDataMasking` is a comma-separated list of JSON keys (matched without regard to case) and JSONPath expressions (items that start with `$`). It applies to the logger operation's content only when `parseContentFieldsInJsonOutput` is on and the content is `application/json`. Under a matched node, in strings digits become `*`, capital letters `X` and other non-special characters `x`; in numbers digits become `*` and the value becomes a string.

## Runtime settings

| System property | Default | Effect |
|---|---|---|
| `json.logger.timezone` | `UTC` | Time zone of `timestamp` |
| `json.logger.dateformat` | ISO date-time | Format of `timestamp` |
| `json.logger.destinations.buffersize` | `1024` | Size of the ring buffer for external destinations (a power of 2) |
| `json.logger.destinations.waittimeout` | `100` | Wait timeout of the ring buffer, in milliseconds |

## Tests and delivery

`src/test/` holds only resources (`json-logger.properties`, `test-mule-config.xml`): there are no Java tests and no test of `JsonMasker`. Delivery is the library pipeline referenced by [`azure-pipelines.yml`](../azure-pipelines.yml); see [AGENTS.md](../AGENTS.md).

## Decision records

None in this repository.
