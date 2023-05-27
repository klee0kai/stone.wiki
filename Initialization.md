
# Initialization 

The library supports DI component initialization: installation of dependencies and module instances.
The main feature of the initialization process is that the library supports hot swapping of its main components.
There are no builders in the library, all initialization methods are defined by creating initialization methods in the component.
All initialization methods are annotated with the `@Init` annotation.

```java
@Component
public interface ForestComponent {

    UnitedModule united();

    @Init
    void initUnitedModule(UnitedModule unitedModule);

}
```

Now you can execute the initialization method not only at the time of DI creation.
But also when updating the application context, for example, loading dynamic features.


```java
// init stage
UnitedModule module = new UnitedModule();
ForestComponent DI = Stone.createComponent(ForestComponent.class);
DI.initUnitedModule(module);
// some work 
// dynamic feature loaded 
UnitedModule moduleNewFeatures = new UnitedModule();
DI.initUnitedModule(moduleNewFeatures);
```

The DI component will also store already provided objects according to caching rules and scopes.
And after their destruction and re-creation, it will generate new ones, described in the `moduleNewFeatures` module.

For an application it would look like this:
  - The user walks through the screens. Each screen is an object holder (provided from DI)
  - The user on one of the screens sees a warning to install a new dynamic feature.
    Sets it, DI is initialized with the new module.
  - After installation, the user also sees the old functionality on the screen, since the screen is still an object holder. And DI did not clear them from the cache.
  - The user exits the screen. For DI, GC is called, all released objects are cleaned.
  - The user enters the screen and sees the new functionality.

Note that strong references will not be cleared from DI, if they too need to be updated after a new initialization, change the cache type for them using `@SwitchCache`

## Dependency initialization

In addition to initializing modules, the library allows you to configure dependencies for each of the components.
This approach allows you to develop feature modules for the application independently of each other, while specifying for each feature only those dependencies that are necessary.
Dependencies differ from components only in that there is no caching for them.
Dependencies are provided through another component, where there is already caching.

```java
@Dependencies
public interface PlanningDependencies {

    WorkCalendar workCalendar();

}
```

You can also use the above entry as a module, only for each method you would have to specify the `factory` caching.

```java 
@Module
public interface PlanningDependencies {

    @Provide(cache = Provide.CacheType.Factory)
    WorkCalendar workCalendar();

}
```

## Component extension

Imagine that you are developing a pro and free version of an application.
Where pro implements all the functionality of a free application, but also provides a paid one.
In some cases, from can also replace some free objects with pro.
Developing such an application through the feature approach seems inconvenient.

The library allows you to fully extend the functionality of one component with another.
To do this, you need to create a child DI component and explicitly extend one with the other using the `@ExtendOf` annotation.

```java 
@Component
public interface GodRebrandingComponent extends GodWorkspaceComponent {

    @Override
    SunSystemRebrandingModule sunSystem();

    @ExtendOf
    void extendComponent(GodWorkspaceComponent parent);

}
```

Now, using the method we described, we can create 2 different components and link them together.

```java 
GodWorkspaceComponent DI = Stone.createComponent(GodWorkspaceComponent.class);
GodRebrandingComponent DIPro = Stone.createComponent(GodRebrandingComponent.class);
DIPro.extendComponent(DI);
```

The free subroutine makes full use of the simple `DI` implementation. `DIPro` is available for the pro subroutine.
After `DIPro.extendComponent(DI)` is executed, everything provided in `DI` will be provided from `DIPro` (cache clean included).
In the free subprogram, the objects are replaced by their pro implementation. The pro subroutine makes full use of pro objects.