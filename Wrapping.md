# Wrapping

What if your class doesn't want to hold objects. And each time to take them from DI.
This may be necessary for the most memory-resistant systems and programs.
Each class uses the others only when necessary, otherwise releases them to be cleaned up.

The second need of the wrapping mechanism is the lazy retrieval of objects.
This approach allows you to gradually request new objects from DI and save yourself from the need to warm up features.

All this is available through the mechanism of wrapping provided objects into wrappers - object providers.

The library allows you to wrap provided objects in the following wrappers
  - WeakReference - provides an object as a weak reference
  - SoftReference - provides an object as a soft reference
  - LazyProvide - provides an object through a lazy provider. When the object is used for the first time, the provider retains the link, the object is then held by the consumer.
  - PhantomProvide - provides a phantom provider. The object will not be held by the consumer, the object will be provided through DI each time, b cached according to the rules in DI.

Wrapping can be configured for component methods.

```java 
public interface TechFactoryComponent {

    PhantomProvide<Battery> battery();

    LazyProvide<Ram> ramMemory();

}
```

And also use in injection.

```java 
class GoodPhone {

    @Inject
    public PhantomProvide<Battery> battery;
 
    @Inject
    public LazyProvide<Ram> ram;

    public void create() {
        DI.inject(this);
    }

}
```


## Delegates in Kotlin

In kotlin, using delegates allows you to hide intermediate object access shell calls.
This makes the code more readable and better quality.

Use the `kotlin_lib` library


```kotlin
@Component(wrapperProviders = [KotlinWrappersStone::class])
interface TechFactoryComponent {

    fun battery(): PhantomProvide<Battery>
    
    fun ram(): Lazy<Ram>

}
```

The usage is now available through the delegate.

```kotlin 
class GoodPhone {

    val battery by DI.battery()

    val ram by DI.ram()

}
```


## Creating your own wrappers

If you pay attention to the strange setting of the component, then you are here.
Setting the `wrapperProviders` component allows you to define the available wrapping mechanisms in applications.

```kotlin
@Component(wrapperProviders = [KotlinWrappersStone::class])
```

Each `wrapperProviders` must implement the `IWrapperCreator` interface to describe the mechanism for creating providers.