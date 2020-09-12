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

**LifestyleAttribute** - all implementations of services must be marked with `LifestyleAttribute`. This attribute specifies details for container which controls creation and lifetime of service instances.

**ManualRegistrationAttribute** - implementations marked with this attribute will be skipped in auto-registration stage, but must be registered manually with `IRegistrationContainer` API. After registration if any types marked with `ManualRegistrationAttribute` weren't registered, container would throw an exception.

**UnregisteredAttribute** - implementations marked with this attribute will be skipped in auto-registration stage. After registration if any types marked with ` UnregisteredAttribute` finded, container would throw an exception.

**OpenGenericFallBackAttribute** - for generic services, e.g. `ISomeService<TContext>`, where we want to have the default open-generic implementation.

    [Lifestyle(EnLifestyle.Transient)]
    [OpenGenericFallBack(typeof(IOpenGenericTestService<>))]
    class OpenGenericTestServiceImpl<T> : IOpenGenericTestService<T>

**DependencyAttribute** - sorts decorators, collection resolvable services and [versions](https://github.com/warning-explosive/Core/wiki/Versioned-services) by specified dependencies.
