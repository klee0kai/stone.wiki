# Quick Start

Stone is a universal DI library designed specifically for jvm.
Removed the need to use scopes and sub-components.
DI caches provided objects with: weak/soft/strong references.
This allows you to more flexibly configure scopes, or completely ignore them.

## Import libary 

The library is supplied through the `jitpack` repository.

```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

The library itself can be imported by the generic version:

```gradle
dependencies {
    //stone
    implementation 'com.github.klee0kai.stone:stone_lib:0.0.13'
    annotationProcessor 'com.github.klee0kai.stone:stone_processor:0.0.13'
}
```

If you want to use the Android version of the library (with support for the android component lifecycle), then you can add the import of the Android library


```gradle
dependencies {
    //stone
    implementation 'com.github.klee0kai.stone:android_lib:0.0.13'
}
```

To support working with kotlin delegates, and with extended functionality of provider wrappers, you can also use the library:

```gradle
dependencies {
    //stone
    implementation 'com.github.klee0kai.stone:kotlin_lib:0.0.13'
}
```

## Quick start

As in any library, DI begins with a description of the provision objects.
All providing objects in Stone are described in modules.
Each module is declared with the `@Module` annotation and the class contains methods for generating the provided objects.

```java 
@Module
public class SevenPlanetModule {

    public Earth earth(){
        return new Earth();
    }

}
```

Next, add the module to the component.

```java
@Component
public interface SevenPlanetComponent {

    SevenPlanetModule planets();

}
```

And we use:

```java 
class App {

    static SevenPlanetComponent DI = Stone.createComponent(SevenPlanetComponent.class);
    
    public static void main(String[] args) {
        Earth earth = DI.planets().earth();
    }
    
}
```

The Stone library will generate code for you to cache your provided objects.
So, you can use the same `earth` object a second time by simply calling
`DI.planets().earth()`.
By default, Stone caches the object with a soft reference, however, if this can be changed using the `@Provide` annotation.

```java 
@Module
public class SevenPlanetModule {

    @Provide(cache = Provide.CacheType.Weak)
    public Earth earth(){
        return new Earth();
    }

}
```

So the following methods of object caching are available:
  - Factory - do not cache at all. Create a new object on every call
  - Weak - cache a weak link. As soon as the object is released by the last holder, when the GC is called, the object will be destroyed. A new call to `DI.planets().earth()` will create a new
  - Soft - cache a soft link. The object will be destroyed only when there is an immediate lack of memory and only if it is not being used by anyone.
  - Strong - strong link caching. The object will not be destroyed, its life cycle is equal to the life cycle of the DI component. Behavior similar to `Singleton`.

Note that the `Stone.createComponent(SevenPlanetComponent.class)` method is executed via reflection at runtime.
If you are using code obfuscation, you should directly use the generated component by adding `StoneComponent` to the class name.
In our case, using the library will look like this.


```java 
class App {

    static SevenPlanetComponent component = new SevenPlanetComponentStoneComponent();
    
    public static void main(String[] args) {
        Earth earth = DI.planets().earth();
    }
    
}
```