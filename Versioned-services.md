**`IVersioned<TService>`** - abstraction for versioned services (which have several versions). Could be resolved directly from `IDependencyContainer` or injected in another service as dependency, via constructor injection e.g.

    IVersioned<TService>.Current     // Current service selected by current version scope
    IVersioned<TService>.Original    // Original service registered in container
    IVersioned<TService>.Versions    // Collection of registered versions, IVersionFor<TService>

**`IVersionFor<TService>`** - abstraction for versions. Could be resolved directly from `IDependencyContainer` or injected in another service as collection dependency, via constructor injection e.g.

`IVersionedContainer` - abstraction of container, which can open version scope.

## Design decisions

Collection resolvable services must be injected into single resolvable composite, which supports versions.