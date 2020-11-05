**`IVersioned<TService>`** - abstraction for versioned services, which could have several versions. Could be resolved directly from `IDependencyContainer` or injected in another service as dependency, via constructor injection e.g.

    IVersioned<TService>.Current     // Current service, which selected by current version scope
    IVersioned<TService>.Original    // Original service registered in container
    IVersioned<TService>.Versions    // Collection of registered versions, IVersionFor<TService>

**`IVersionFor<TService>`** - abstraction for versions. Could be resolved directly from `IDependencyContainer` or injected in another service as collection dependency, via constructor injection e.g. Doesn't contains original service in resolved collection.

**`IVersionedContainer`** - abstraction of container, which can open version scope. Scope could be manipulated by next methods:

    // for registered versions
    IDisposable UseVersion<TService, TVersion>()

    // for externally managed from container services, e.g. for moqs
    IDisposable UseVersion<TService>(Func<IVersionFor<TService>> versionFactory)

## Design decisions

* Collection resolvable services must be injected into single resolvable composite, which supports versions.
* If you defines version (implementation of `IVersionFor<TService>`), you must use `IVersioned<TService>` abstraction everywhere. Container verifies dependencies and would throw an error, if you defined version in code and injected it without `IVersioned<TService>` wrapper.
* You could inject `IVersioned<TService>` without defining any versions. Container will apply registration of versioned service automatically. It сan be useful for testing.
* You must register `IVersioned<TService>` by hand only for open-generic services and for services registered by decorators. You can specify its closed versions by `IRegistrationContainer.RegisterVersioned(Type closedGenericService)` method.