
# Cache control 

The provided objects in Stone are cached, and with the help of various types of links.
In some cases, when using objects, it is necessary to explicitly clean up objects from DI.

The library supports object cleanup through the java garbage collection process.
This means that if you explicitly plan to remove an object from the DI cache, you first need to get rid of that object's holders.
When the object is untied from everyone, the GC will independently collect and destroy it.

DI allows you to explicitly call the GC on different scopes.
Each scope is defined by a scope annotation declared as follows.

```java
@GcScopeAnnotation
@Retention(RUNTIME)
@Target(METHOD)
public @interface GcSiriusScope {
}
```

Here we have declared `@GcSiriusScope`, which can be used when declaring object bindings and object providing.

```java
@Module
public interface StarModule extends SunModule {

    @GcSiriusScope
    @BindInstance
    Sirius sirius(Sirius sirius);

}
```

Now we can clean up the cache of this object. Having previously declared the cleaning method in the component.

```java 
@Component
public interface PlanetRollingComponent {

    StarModule sunModule();

    @GcSiriusScope
    void gcSirius();

}
```

By calling the `DI.gcSirius()` method we will clean up the `Sirius` object if it is not held by anyone.
Also note that any cached weak reference objects will also be destroyed if they are not held by anyone.

The library also supports a set of standard scopes
  - `@GcAllScope` - all objects in the component
  - `@GcStrongScope` - all objects in the component cached with a strong reference
  - `@GcSoftScope` - all objects in the component cached with a soft link
  - `@GcWeakScope` - all objects in the component cached with a weak reference. Equivalent to calling `System.gc()`

You can use multiple areas in one method to clear only the intersection of those areas.
Thus, the following method will clear `Sirius` objects cached only by `soft` reference.

```java 
@Component
public interface PlanetRollingComponent {

    @GcSoftScope
    @GcSiriusScope
    void gcSoftSirius();

}
```

## SwitchCache

In addition to directly clearing objects from DI, you can use the cache type change using the `@SwitchCache` annotation.
Changing the type of cache allows you to gradually remove unused objects from memory, as their holders free them.
This may be necessary for the following purposes:

  - If there is not enough memory, change the soft / strong link of in-memory storages to weak links. That will allow you to quickly free up memory from unused in-memory storages.
  - When integrating dynamic pro features, you can designate all objects as weak, which will allow you to smoothly replace them with pro objects
  - Protect objects from deletion for a while. This may be necessary when recreating the object holder.

Changing the cache works until explicitly redefined to default, or until the first destruction of each object in the DI cache.


```java 
@GcScopeAnnotation
@Retention(RUNTIME)
@Target(METHOD)
public @interface SunScope {
}


@Component
public interface SunSystemComponent {

    @SunScope
    @BindInstance
    Sun sun(Sun sun);

    @SunScope
    @SwitchCache(cache = SwitchCache.CacheType.Strong, timeMillis = 100)
    void protectSun();

}
```

## Protection from cleaning

For some events in the application, it is necessary to temporarily protect objects in the cache from deletion.
For example, during any re-creation of the screen, reconfiguration of the View, where the main holder is re-created, and it is necessary to protect its objects during this re-creation.

Purge protection is available for inject class variables.
If the object for which the inject was performed is re-created, then you can temporarily save its objects for the time of its re-creation.

```java 
@Component
public interface ForestComponent extends IComponent {

    void inject(Mowgli mowgli);

    @ProtectInjected(timeMillis = 30)
    void protectInjected(Mowgli mowgli);

}
```

Then at the time of re-creation, you can save the variables of the `Mowgli` class

```java 
public class Mowgli {

    @Inject
    public Blood blood;

    void born() {
        ForestComponent DI = Stone.createComponent(ForestComponent.class);
        DI.inject(this);
    }

    void stumbled(){
        DI.protectInjected(this);
    }

}
```

After `Mowgli` is recreated, its variables will also be available in the current instances.

In classic applications, objects have standard life cycles, which means we can move `protectInjected` into the standard mechanism for working with life cycles.
So if we have a standard object destruction life cycle event, then it can be used as a trigger for caching objects for a while.
Even if the object is not recreated, it will be possible to set the time after which the saved objects will return to their original caching settings and will be cleaned according to these settings.

With each inject method, we can supplement the `IStoneLifeCycleOwner` life cycle parameter

```java 
@Component
public interface ForestComponent extends IComponent {

    void inject(Mowgli mowgli, IStoneLifeCycleOwner lifecycle);

}
```

By creating your own implementation of `IStoneLifeCycleOwner` you can control the methods of protecting objects from destruction according to your life cycles in the application.

For Android development, the `android_lib` library provides the functionality to create an `IStoneLifeCycleOwner` based on android `LifecycleOwner`. To do this, it suffices to apply the method:

```java 
class SomeFragment extends Fragment {

    @Inject
    public SomeViewModel vm;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        DI.inject(AndroidStone.lifeCycleOwner(getLifecycle()));
    }
    
}
```

