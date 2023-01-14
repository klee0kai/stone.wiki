# Quick start 

## Dependencies

Add it in your root build.gradle at the end of repositories:

``` groovy
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

Step 2. Add the dependency

``` groovy
dependencies {
    implementation 'com.github.klee0kai.stone:stone_lib:TAG'
    annotationProcessor 'com.github.klee0kai.stone:stone_processor:TAG'
}
```

## Simple code example 

Create component and module, to provide you own object. 

```java 
@Component
public interface TechFactoryComponent  {

    TechFactoryModule factory();

}

@Module
public interface TechFactoryModule {

    @Provide
    Ram ram();

}
```

Use you're object everywhere.

```java 
public class Main {

    static TechFactoryComponent component = Stone.createComponent(TechFactoryComponent.class);

    public static void main(String[] args) {
        Ram ram = component.factory().ram();
        System.out.printf("Ram created %b", ram != null);
    }
}
```





