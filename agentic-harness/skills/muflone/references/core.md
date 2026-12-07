# Core and specification tests

Sources: [Muflone](https://github.com/CQRS-Muflone/Muflone), [SpecificationTests](https://github.com/CQRS-Muflone/Muflone.SpecificationTests).

The core README documents registration since 8.3: `AddCommandHandler<T>()`, `AddDomainEventHandler<T>()`, `AddIntegrationEventHandler<T>()`, `AddGenericHandler<T>()`. Explicit consumers remain supported in documented versions. Since 10.2 full handler names are used for consumer naming: check topology compatibility before migration. Transport examples show `ICommandHandlerAsync<T>`, `IDomainEventHandlerAsync<T>`, `IRepository`, `SaveAsync` and `CancellationToken`; inspect actual interfaces before implementation.

Model the aggregate's identity and invariants, record facts only after accepted behavior, replay deterministically and distinguish new events from historical events. Inspect repository version/concurrency and event dispatch semantics; do not infer atomicity. Use given historical events / when command / then emitted events or rejection specifications. Verify no events on rejected command, replay equivalence and optimistic concurrency. SpecificationTests README uses older `InMemoryEventRepository` mocking example: check current APIs rather than copying. Run real-store tests for persistence claims.
