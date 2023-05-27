# Providing 

To use objects from everywhere, you need to use in DI.
In order for DI to provide objects, for them, first of all, you need to describe the generation.

As described above, all objects must be declared in a module in order to be exposed.

```java 
@Module
public class SevenPlanetModule {

    public Earth earth(){
        return new Earth();
    }

}
```
In many cases, a simple constructor call can be ignored.
The annotation processor will independently find and call the object constructor, taking into account the parameters used.

```java 
@Module
public interface TechFactoryModule {

    @Provide(cache = Provide.CacheType.Factory)
    OperationSystem phoneOs(PhoneOsType phoneOsType, PhoneOsVersion version);

}
```

Note that the order of the arguments is important to the provided function object.
If the set of arguments does not match the constructor, the library will raise an error.


If the arguments of the methods, you can specify dependencies to create an object.
Dependencies must be specified via arguments in order for them to be cached in DI as well.
Dependent objects must also be provided by the DI component.


```java
@Module
public class HouseModule {

    public Kichen kichen() {
        return new Kichen(null, null, null);
    }

    public House house(Kichen kichen) {
        return new House(kichen, null, null, null);
    }

}
```

You can also provide parameterized types, but you cannot provide primitives and their object implementations.


```java 
@Module
public abstract class WireModule {

    public abstract Wire<Usb, MiniUsb> usb_miniusb();

}
```

## Qualifiers

Qualifiers allow you to generate objects of the same type several times, as well as cache by a unique key - a qualifier.

```java 
@Module
public interface TechFactoryModule {

    @Provide(cache = Provide.CacheType.Weak)
    OperationSystem phoneOs(PhoneOsType phoneOsType, PhoneOsVersion version);

}
```

The code above, for example, allows you to reuse `OperationSystem` with the same values
`phoneOsType` and `version` and distinguish different instances by these keys.

To use qualifiers, you must declare them in the `@Component` annotation.

```java 
@Component(qualifiers = { PhoneOsType.class, PhoneOsVersion.class })
public interface TechFactoryComponent extends ITechProviderComponent, IComponent {

    TechFactoryModule factory();

}
```

Qualifiers cannot be provided and used as dependencies.
In addition, they must override `hashCode` and `equals` to be used as a key.

```java 
public enum PhoneOsType {
    Android,
    Ios,
    UbuntuTouch,
}

public class PhoneOsVersion {
    public String version;

    public PhoneOsVersion(String version) {
        this.version = version;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        PhoneOsVersion that = (PhoneOsVersion) o;
        return Objects.equals(version, that.version);
    }

    @Override
    public int hashCode() {
        return Objects.hash(version);
    }
}
```

Be careful, if there is no qualifier in the provider, it will simply be replaced with `null`.
You cannot use multiple qualifiers of the same type in the same provider location.
For each qualifier, you need to create your own type.
When providing with dependencies, the qualifier is also passed to dependent classes to provide a unique instance of it.


## Binding 

Some objects in the application cannot be created, they can be provided by external libraries.
In the Library, they can be bound and provided in the project via DI.

You can declare a binding object using the provider method in the module using the `@BindInstance` annotation.


```java 
@Module
public interface SunSystemModule {

    @BindInstance(cache = BindInstance.CacheType.Weak)
    Sun sun(Sun sun);

}
```

An annotation can specify the following caching methods
  - Weak - caching a weak link
  - Soft - soft link caching
  - Strong - strong link caching


For ease of use, you can also expose the provider of the object in the component directly.

```java 
@Component
public interface GodWorkspaceComponent {

    SunSystemModule sunSystem();

    Sun sun();

}
```

Then you can use instead of the full notation `DI.sunSystem().sun(null)`
abbreviated `DI.sun()`.
Binding is initialized by calling `DI.sunSystem().sun( new Sun() )`.
However, calling an identical method with a `null` parameter does not nullify the binding, it only passes the value.
Next post will work.


```java 
//Given
GodWorkspaceComponent DI = Stone.createComponent(GodWorkspaceComponent.class);
Sun sun = new Sun();
//When
DI.sunSystem().sun(sun);
//Then
assertEquals(sun, DI.sunSystem().sun(null));
```

For a more abbreviated notation, you can declare a binding without declaring it in a module. It is enough to make the same entry completely in the component.


```java 
@Component
public interface SunSystemComponent {

    @BindInstance
    Sun sun(Sun sun);

}
```

It also saves the usage rule with `null` parameter

```java
//Given
SunSystemComponent DI = Stone.createComponent(SunSystemComponent.class);
Sun sun = new Sun();
//When
DI.sun(sun);
//Then
assertEquals(sun, DI.sun(null));
```

Resetting object binding can be done through cache management.


## Inject  

In many cases, constantly referring to DI to get some kind of object becomes inconvenient, especially if there are several such objects in the class.
A good way in this case would be to use the injection of objects from the component.
By declaring the injection method in the component without any annotations.

```java 
@Component
public interface ForestComponent {

    void inject(Mowgli mowgli);

}
```

You can inject inside this class into variables and methods.
The methods are called once, when the injection is called.

```java 
public class Mowgli {

    @Inject
    public Blood blood;

    @Inject
    void firstBreath(Pain pain) {
        // start to breath 
    }

    void born() {
        ForestComponent DI = Stone.createComponent(ForestComponent.class);
        DI.inject(this);
    }

}
```

You can also use qualifiers as arguments when injecting.
This allows for each new screen to build its own unique chain of objects according to the qualifier key.

```java 
@Component(
    qualifiers = {DataStorageSize.class, RamSize.class, PhoneOsType.class, OperationSystem.class}
)
public interface PhoneComponent extends IComponent {

    void inject(Phone Phone, IStoneLifeCycleOwner lifeCycleOwner, DataStorageSize dataStorageSize, RamSize ramSize);

}
```

In the example above, we injected objects into `phone`, taking into account the `dataStorageSize` and `ramSize` qualifiers, and also set up protection against destruction of objects when recreating `phone` using the `lifeCycleOwner` lifecycle control parameter.