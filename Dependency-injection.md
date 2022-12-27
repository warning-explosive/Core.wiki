Dependency container solves next problems:
* **Automatic object composition and lifetime management** by `ComponentAttribure` and interfaces `IResolvable<>, ICollectionResolvable, IDecorator<>, IInitializable<>`;
* **Manual object composition and lifetime management** by `IManualRegistration, IComponentsOverride`;

Dependency container works with components and services:
* **Components** are classes inherited from resolvable interface and marked with `ComponentAttribure` that could be injected in another component as dependency, e.g. via constructor injection, or resolved directly from the `IDependencyContainer` instance.
* **Services** are abstractions basically represented by interfaces.

## Interfaces

**`IResolvable<TService>`** - represents resolvable component.

    [Component(EnLifestyle.Singleton)] class Component : IService, IResolvable<IService> { }

    IService component = DependencyContainer.Resolve<IService>();           // returns IService instance
    object component = DependencyContainer.Resolve(typeof(IService));       // returns IService instance as object


**`ICollectionResolvable<TService>`** - represents collection of resolvable components. Collections have deterministic order and sorted by `BeforeAttribute` and `AfterAttribute`.

    [Component(EnLifestyle.Transient)] class Component : IService, ICollectionResolvable<IService> { }

    IEnumerable<IService> components = DependencyContainer.ResolveCollection<IService>();        // returns IEnumerable<IService>
    IEnumerable<object> components = DependencyContainer.ResolveCollection(typeof(IService));    // returns IEnumerable<IService> as IEnumerable<object>


**`IDecorator<TService>`** - represents decorator, which registered in container and applied to resolvable component. Decorators have deterministic order and sorted by `BeforeAttribute` and `AfterAttribute`.

    [Component(EnLifestyle.Scoped)] class ServiceDecorator : IService, IDecorator<IService>
    {
        public ServiceDecorator(IService decoratee)
        {
            Decoratee = decoratee;
        }

        public IService Decoratee { get; }
    }


**`IInitializable<TRunTimeData>`** - represents component that should be resolved manually with specific run-time data, and cannot be injected. 

    [Component(EnLifestyle.Singleton)] class Component : IService, IResolvable<IService>, IInitializable<string>
    {
        private string _runTimeData;

        public void Initialize(string runTimeData)
        {
            _runTimeData = runTimeData;
        }
    }

    IService component = DependencyContainer.Resolve<IService, string>("qwerty");    // returns IService instance initialised with run-time data

## Attributes

**`ComponentAttribute`** - all components should be marked with `ComponentAttribute`. This attribute specifies details for container which controls creation and lifetime of object instances.

    [Component(EnLifestyle.Singleton] class Component : IService, IResolvable<IService>

    [Component(EnLifestyle.Transient)] class OpenGenericComponent<T> : IOpenGenericService<T>, IResolvable<IOpenGenericService<T>>

**`ComponentOverrideAttribute`** - allows to define component override and that should be manually registered in the dependency container in `IComponentsOverride` instance.

**`ManuallyRegisteredComponentAttribute`** - suspends auto registration for exact component and requires providing of the manual registration through `IManualRegistration` instance.

**`BeforeAttribute`**, **`AfterAttribute`** - maintain order of collections and decorators.
