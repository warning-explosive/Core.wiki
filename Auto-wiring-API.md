**Service** - interface or concrete implementation inherited from resolvable interface and could be resolved directly from _IDependencyContainer_ or injected in another service as dependency via constructor injection e.g.

## Interfaces

**IResolvable** - represents single _service_.

    DependencyContainer.Resolve<ISomeService>();             // returns ISomeService instance
    DependencyContainer.Resolve(typeof(ISomeService));       // returns ISomeService instance as object
    DependencyContainer.Resolve<SomeServiceImpl>();          // returns SomeServiceImpl instance
    DependencyContainer.Resolve(typeof(SomeServiceImpl));    // returns SomeServiceImpl instance as object


**IExternalResolvable** - _IResolvable_ analogue for third-party types.

    MyType : IExternalResolvable<IComparable<string>> { }
    DependencyContainer.Resolve<IComparable<string>>();    // returns MyType instance as IComparable<string> service

**ICollectionResolvable** - represents resolvable collection of services.

    DependencyContainer.ResolveCollection<ISomeService>();          // returns IEnumerable<ISomeService>
    DependencyContainer.ResolveCollection(typeof(ISomeService));    // returns IEnumerable<object>

Collections have deterministic order and have sorted by _DependencyAttribute_.
Supported collections types for injection:
    
    IEnumerable<TCollectionResolvable>
    ICollection<TCollectionResolvable>
    IList<TCollectionResolvable>
    IReadOnlyCollection<TCollectionResolvable>
    IReadOnlyList<TCollectionResolvable>

## Decorators

    IDecorator<TService>
    IConditionalDecorator<TServiceCollection, TAttribute>
    ICollectionDecorator<TServiceCollection>
    IConditionalCollectionDecorator<TServiceCollection, TAttribute>

## Attributes

**LifestyleAttribute** - all implementations of services must be marked with _LifestyleAttribute_. This attribute specifies details for container which controls creation and lifetime of service instances.

**ManualRegistrationAttribute** - implementations marked with this attribute will be skipped in auto-registration stage, but must be registered manually with _IRegistrationContainer_ API. After registration if any types marked with _ManualRegistrationAttribute_ weren't registered, container would throw an exception.

**UnregisteredAttribute** - implementations marked with this attribute will be skipped at auto-registration stage. After registration if any types marked with _UnregisteredAttribute_ finded, container would throw an exception.

**OpenGenericFallBackAttribute** - for generic services, e.g. `ISomeService<TContext>`, where we want to have the default open-generic implementation.

**DependencyAttribute** - sorts decorators, collection resolvable services and [versions](https://github.com/warning-explosive/Core/wiki/Versioned-services) by specified dependencies.
