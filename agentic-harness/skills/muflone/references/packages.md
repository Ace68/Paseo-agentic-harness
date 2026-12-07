# Muflone package register

GitHub organization discovery and default-branch README inspection, 2026-12-07. The hashes below are README **blob** SHAs, not release or commit IDs. Repository names are not proof of published NuGet package availability. Inspect matching package metadata/source before use.

| Repository | Branch | README blob | Documented scope |
|---|---|---|---|
| [Muflone](https://github.com/CQRS-Muflone/Muflone/blob/master/README.md) | master | `3082781173b6050d54c8e7683de593b314aaee9f` | Core CQRS/ES; README 8.3 introduces automatic handler registration; 10.2 uses full handler type name for consumer names. |
| [Muflone.SpecificationTests](https://github.com/CQRS-Muflone/Muflone.SpecificationTests/blob/master/README.md) | master | `45aa950fb23bf20b004eb2bcde445f8d4e1291db` | Specification-test helpers; README shows older repository mocking API; verify actual version. |
| [Muflone.Transport.RabbitMQ](https://github.com/CQRS-Muflone/Muflone.Transport.RabbitMQ/blob/main/README.md) | main | `9d471d1fbc4316006bac79b3d33e0af9c10fd942` | Direct command exchange and topic event exchange; v10.1 durability breaking change; retry and tracing documented. |
| [Muflone.Transport.InMemory](https://github.com/CQRS-Muflone/Muflone.Transport.InMemory/blob/main/README.md) | main | `877fbeb0bdd24762f2eaeb1c996e1d70c873319c` | In-process channel-based transport; AddMufloneTransportInMemory; no external broker. |
| [Muflone.Transport.RabbitMQ.Saga](https://github.com/CQRS-Muflone/Muflone.Transport.RabbitMQ.Saga/blob/main/README.md) | main | `f6bc4f4e461b77ad1c27ca914e6cef2e35e8ecf8` | RabbitMQ saga transport; README shows explicit consumers and older DI example; verify current API. |
| [Muflone.Eventstore.gRPC](https://github.com/CQRS-Muflone/Muflone.Eventstore.gRPC/blob/main/README.md) | main | `8895e68989eeb4728ca876aa86a40d7cb6462862` | EventStoreDB repository and dispatcher over gRPC; HTTP port 2113 default; TLS disabled only for development. |
| [Muflone.Persistence.Sql](https://github.com/CQRS-Muflone/Muflone.Persistence.Sql/blob/main/README.md) | main | `79799210fb1fa87f045671f9ba1c90c3ab19dd1b` | SQL Server IRepository; EventStore and EventStorePosition; opt-in ensureSchema; ledger and schema migration considerations. |
| [Muflone.Transport.Azure.Saga](https://github.com/CQRS-Muflone/Muflone.Transport.Azure.Saga/blob/main/README.md) | main | `954358bd9871cef16a0cf86ac9c25d4aefc8b818` | Azure saga transport; README sparse, inspect source. |
| [Muflone.Transport.Azure](https://github.com/CQRS-Muflone/Muflone.Transport.Azure/blob/main/README.md) | main | `445464b88c852eabd5fca01f362d2c4a90ccfdcc` | Azure queues and topics; inspect actual client and settings. |
| [Muflone.Azure](https://github.com/CQRS-Muflone/Muflone.Azure/blob/main/README.md) | main | `fcb3ea56b64ccce94940834149b260c78934d933` | Explicitly deprecated; replacement Muflone.Transport.Azure. |
| [Muflone.Transport.Kafka](https://github.com/CQRS-Muflone/Muflone.Transport.Kafka/blob/main/README.md) | main | `c25e3ce5c2534be9b2a16ea0f84a9ab9910e2ecc` | Topic and consumer group routing; v10.1 automatic dispatch alignment; configurable naming and schema registry. |
| [Muflone.OpenTelemetry](https://github.com/CQRS-Muflone/Muflone.OpenTelemetry/blob/main/README.md) | main | `17f808d75e88b6752d4df602310ca8243f2b09d8` | Instrumentation and DI decorators; W3C context; README requires .NET 10, core 10.1+, OTel API 1.15+. |
| [Muflone.Eventstore](https://github.com/CQRS-Muflone/Muflone.Eventstore/blob/master/README.md) | master | `588ee3a3941930e70360b2cf51b653347860c437` | Archived and deprecated TCP implementation; use gRPC for new work. |
| [Muflone.MassTransit.RabbitMQ](https://github.com/CQRS-Muflone/Muflone.MassTransit.RabbitMQ/blob/master/README.md) | master | `44581232a8fb79be83bcbf0e568f10cceba439de` | MassTransit RabbitMQ registration example; README heading inconsistent; current maintenance not established. |
| [Muflone.Projections.MongoDb](https://github.com/CQRS-Muflone/Muflone.Projections.MongoDb/blob/main/README.md) | main | `a3ba5447498d6debd6bfd55fc88ce28f2ab8e09f` | ProjectionVersion guarded writes; IProjectionCoordinator singleton; older events may be lost, not magically reordered across processes. |
| [Muflone.Saga.Persistence.MongoDb](https://github.com/CQRS-Muflone/Muflone.Saga.Persistence.MongoDb/blob/main/README.md) | main | `e3193c920869a2597a6cb30361d020ad44dbc284` | MongoDB saga state persistence; README sparse. |
| [Muflone.Saga](https://github.com/CQRS-Muflone/Muflone.Saga/blob/master/README.md) | master | `66540801a5e213d2ec9ae793ad7b722413b64ba0` | Non-event-sourced saga implementation per README; 8.1.2 changes starter generic and override. |
| [Muflone.RabbitMQ](https://github.com/CQRS-Muflone/Muflone.RabbitMQ/blob/master/README.md) | master | `da59bf85b3897b72337a541fc5d79d5acedf321e` | RabbitMQ support; README sparse; maintenance and compatibility not established. |

Examples: [CQRS-ES testing workshop](https://github.com/CQRS-Muflone/CQRS-ES_testing_workshop), [BrewUp ERP](https://github.com/BrewUp/BrewUpErp). Workshop snippets may target older versions. Do not copy without checking.
