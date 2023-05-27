# Signatures 

The entire library works on the principle of code generation, an annotation processor.
In order for the program to assemble correctly, it is necessary to correctly create DI components, as well as adhere to certain signatures for various methods and classes.

The stone library appertains the main entities
   - DI component
   - Module
   - Addiction


## Module 

A class that describes the rules for creating objects in DI, as well as caching rules, without the need for direct caching control.
Denoted by the annotation `@Module`
All methods in a mod must return some object.

There can be 2 types of methods in a module

- Provider of objects. These are regular methods, or annotated with the `@Provide` annotation.
   The method must have arguments of only qualifiers described in the component. For example, `@Component(qualifiers = {RamSize.class})`, or objects already provided in the component.

- Object binding. Methods annotated with `@BindInstance`. The methods describe the binding and caching of objects in the DI component.
    Be sure to return an object. And they can also have one argument, the type of which is equal to the type of the returned object.


## Dependencies 

Classes describing the dependencies used in the DI component.
Contains provider methods.
Annotated with `@Dependencies` annotation
All methods must return some object.


## Component 

A generic DI class, denoted by the `@Component` annotation.
May contain methods

- Providing a module or dependency. A simple method with no arguments or annotations that returns an object marked with the `@Module` or `@Dependencies` annotation.

- Initialization method. A method marked with the `@Init` annotation. Returns nothing and must have module or dependency type arguments.
   There should be no other method annotations.

- Extension method. A method marked with the `@ExtendOf` annotation. Must have only one parent component argument and return nothing.
   There should be no other method annotations.

- Object provider. An unannotated method that returns an object provided in one of the component's modules or dependencies.
   In arguments, it can accept the specified qualifiers `@Component(qualifiers = {RamSize.class})`.
   The return type must not be a primitive, an object implementation of a primitive, and also a qualifier.


- Binding method. Method with `@BindInstance` annotation. The method must have only one argument of the binding object, and also return it. If the method returns nothing, then the method will try to bind the object in one of the modules where this binding is described.
   The return type must not be a primitive, an object implementation of a primitive, and also a qualifier.

- GC method. A method denoted by one of the GC scope annotations, such as `@GcAllScope`. The method must not have any other annotations other than specifying GC scopes. Also return nothing and have no arguments.

- Method of changing cache type. A method denoted by one of the GC scope annotations as well as the `@SwitchCache` annotation. The method must not contain any other annotations, and must not return anything or have any arguments.

- Injection method. A method that returns nothing and has an object to inject in its arguments. It can also take in arguments a child object from `IStoneLifeCycleOwner` and qualifiers.

- Method for protecting injection variables. A method with the `@ProtectInjected` annotation and no other annotations. Must have only one argument and also return nothing.
