**Service** - interface or concrete implementation inherited from resolvable interface and could be resolved directly from `IDependencyContainer` or injected in another service as dependency,  e.g. via constructor injection.

## Interfaces

**IResolvable** - represents a single resolvable service.

    interface ISomeService : IResolvable { }
    class SomeServiceImpl : ISomeService { }

    DependencyContainer.Resolve<ISomeService>();             // returns ISomeService instance
    DependencyContainer.Resolve(typeof(ISomeService));       // returns ISomeService instance as object
    DependencyContainer.Resolve<SomeServiceImpl>();          // returns SomeServiceImpl instance
    DependencyContainer.Resolve(typeof(SomeServiceImpl));    // returns SomeServiceImpl instance as object


**`IExternalResolvable<TService>`** - `IResolvable` analogue for third-party types.

    MyType : IExternalResolvable<IComparable<string>> { }
    DependencyContainer.Resolve<IComparable<string>>();    // returns MyType instance as IComparable<string> service


**`ICollectionResolvable<TService>`** - represents resolvable collection of services.

    interface ISomeService : ICollectionResolvable<ISomeService>

    DependencyContainer.ResolveCollection<ISomeService>();          // returns IEnumerable<ISomeService>
    DependencyContainer.ResolveCollection(typeof(ISomeService));    // returns IEnumerable<object>

Collections have deterministic order and have sorted by `DependencyAttribute`.
Supported collections types for injection:
    
    IEnumerable<TCollectionResolvable>
    ICollection<TCollectionResolvable>
    IList<TCollectionResolvable>
    IReadOnlyCollection<TCollectionResolvable>
    IReadOnlyList<TCollectionResolvable>


## Decorators

**`IDecorator<TService>`** - represents decorator, which registered in container and applied on single resolvable service.

**`IConditionalDecorator<TServiceCollection, TAttribute>`** - represents decorator, which registered in container and applied conditionally on single resolvable service marked with specified attribute.

**`ICollectionDecorator<TServiceCollection>`** - represents decorator, which registered in container and applied on each collection resolvable service.

**`IConditionalCollectionDecorator<TServiceCollection, TAttribute>`** - represents decorator, which registered in container and applied conditionally on each collection resolvable service marked with specified attribute.


## Attributes

**ComponentAttribute** - all implementations of services should be marked with `ComponentAttribute`. This attribute specifies details for container which controls creation and lifetime of service instances.

    [Component(EnLifestyle.Singleton, EnComponentKind.Regular)]
    class ServiceImpl : IService

    [Component(EnLifestyle.Transient, EnComponentKind.OpenGenericFallback)]
    class OpenGenericServiceImpl<T> : IOpenGenericService<T>

**DependencyAttribute** - sorts decorators and collection resolvable services by specified dependencies.
