# Wrapping

What if your class doesn't want to hold objects. And every time take them from DI.
This may be necessary for systems and programs that are most resistant to memory deficiencies.
Each class uses the others only when necessary, otherwise releases them for purge opportunities.

The second need of the wrapping mechanism is lazy retrieval of objects.
This approach allows you to gradually request new objects from DI and save yourself from the need to warm up features.

All this is available through the mechanism of wrapping the provided objects in shells - object providers.

The library allows you to wrap provided objects in the following wrappers
  - WeakReference - provides an object as a weak reference
  - SoftReference - provides an object as a soft reference
  - LazyProvide - provides an object through a lazy provider. When an object is used for the first time, the provider stores a link, the object is then held by the consumer.
  - PhantomProvide - provides a phantom provider. The object will not be held by the consumer, the object will be provided each time through DI, cached according to the rules in DI.

Wrapping can be customized for component methods.

```kotlin 
@Component
interface TechFactoryComponent {

    fun battery(): PhantomProvide<Battery>

    fun ramMemory(): LazyProvide<Ram>

}
```

And also use in injection.

```kotlin 
class GoodPhone {

    @Inject
    lateinit var battery: PhantomProvide<Battery>

    @Inject
    lateinit var ram: LazyProvide<Ram>

    fun create() {
        DI.inject(this)
    }

}
```


## Delegates in Kotlin

In kotlin, the use of delegates allows you to hide intermediate calls to the object access shell.
This makes the code more readable and of higher quality.

Use the `kotlin_lib` library


```kotlin
@Component(wrapperProviders = [KotlinWrappersStone::class])
interface TechFactoryComponent {

    fun battery(): PhantomProvide<Battery>

    fun ram(): Lazy<Ram>

}
```

Usage is now available via delegate.

```kotlin 
class GoodPhone {

    val battery by DI.battery()

    val ram by DI.ram()

}
```


## Creating your own wrappers

If you noticed a strange configuration of a component, then this is the place for you.
Configuring the `wrapperProviders` component allows you to determine the available wrapping mechanisms in applications.

```kotlin
@Component(wrapperProviders = [CustomWrapper::class])
```

Each `wrapperProviders` must implement the `ProviderWrapper` interface to describe the mechanism for creating providers.

```java 
@WrappersCreator(wrappers = [CustomLazy::class])
class CustomWrapper : ProviderWrapper {

    override fun <Wr, T> wrap(wrapperCl: Class<Wr>, originalProvider: Provider<T>): Wr? {
    if (wrapperCl == CustomLazy::class.java) {
        return CustomLazy { originalProvider.get() } as Wr
    }
    return null
    }

}
```