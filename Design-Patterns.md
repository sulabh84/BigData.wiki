## Design Patterns
  - Creational
    - deal with process of creation of objects of classes.
  - Structural
    - deal with how classes and objects are arranged or composed
  - Behavioral
    - deal with how classes and objects interact and communicate with each other
### Creational
  #### Builder
  -
    - Instances are immutable, exp: String class
    - Problem: Class constructor require lot of information
    - What it solves: Objects that need other objects or "parts" to construct them
      - Exp: User object needs Address/List<Roles> in consturctor
    - We have complex process to construct an object involving multiple steps, then builder design pattern can help us
    - In builder we remove the logic related to object construction from "client" code and abstract it in separate classes
    - ![BuilderUML](https://user-images.githubusercontent.com/31788288/139557596-81f811c7-e039-4e06-891e-494f48a25aa4.png)
    - We start by creating a builder
      - Identify the "parts" of the product and provide methods to create those parts
      - it should provide a method to "assemble" or build the product/object
      - it must provide a way/method to get fully built object out. Optionally builder can keep reference to an product it has built so the same can be returned again in future.
    - A director cab be separate class or client can play the role of director
    - Example UML:
    - ![exampleUMLBuilderPattern](https://user-images.githubusercontent.com/31788288/139557802-00026154-229d-4374-b88c-af0c05c91bda.png)
      - UserDTO class will have public getters and private setters and public static builderclass.
    - Implementation considerations:
      - you can easily create an immutable class by implementing builder as an inner static class. you will find this type of implementation used quite frequently even if immutability is not main concern. 
    - Design considerations
      - the director role is rarely implemented as separate class, typically consumer of the object instance or the client handles that role.
      - Abstract builder is also not required if "product" is not a part of any inheritance hierarchy. you can directly create concrete builder.
      - if you are running into a "too many constructor arguments" problem then it's a good indication that builder patter may help.
    - Real world examples:
      - java.lang.StringBuilder class as well as various buffer classes in java.nio package like ByteBuffer, CharBuffer, are often given as example of builder pattern.
      - java.util.Calendar.Builder is builder class example.
    - Difference Between Builder and Prototype Design Pattern
![Diff between Builder and Prototype](https://user-images.githubusercontent.com/31788288/139599765-d1b4b788-b268-4cb5-b3cb-2b37482ccc2c.png)
    - Pitfalls:
      - Complex for new comers like "method chaning"
      - Possibility of partially initialized object, like user set only few fields and call build method.
  #### Simple Factory
  - 
    - Here we simply move the instantiation logic to a seperate class and most commonly to a static method of this class
    - Some do not consider Simple Factory as design pattern, as it simply encapsulate object instantiation. 
    - often confused with factory method pattern
    - Typically we want to use this if we have more than one option when instantiating object and simple logic is used to choose correct 
class.
    - UML of Simple Factory Pattern
![UML Simple Factory Pattern](https://user-images.githubusercontent.com/31788288/139600206-4c66565f-6c70-4c23-abe3-b58d8dae25d8.png)
    - Implementation
      - we start by creating separate class for our simple factory
        - Add a method which returns desired object instance
          - This method is typically static and will accept some argument to decide which class to instantiate 
          - additional arguments can be provided for object instantiation
    - Example: PostFactory which decide which Post interface object to return like NewsPost, BlogPost, ProductPost
    - Design Consideration:
      - this can use builder pattern to instantiate objects
      - In case you want to specialize your simple factory in sub classes, you need factory method design pattern instead.
    - Real world example:
      - java.text.NumberFormat class has getInstance method, which is an example of simple factory
    - Difference b/t Simple Factory and Factory Method
![Diff Simple Factory and Factory Method](https://user-images.githubusercontent.com/31788288/139600642-721d03fd-d691-4e87-adda-4ad351357e7f.png)
    - Pitfalls:
      - criteria used by simple factory to decide which object to instantiate can get more convoluted/complex over time. if you find yourself in such situation then use factory method design pattern.
  #### Factory Method
  - 
    - we want to move the object creation logic from our code to a separate class.
    - we use this pattern when we do not know in advance which class we may need to instantiate before hand and also to allow new classes to be added to system and handle their creation without effecting client code.
    - we let subclasses decide which object to instantiate by overriding the factory method
    - ![UML of Factory Method](https://user-images.githubusercontent.com/31788288/139600972-d467f13d-a22a-4edd-9075-59337dda8364.png)
    - Implement a Factory Method
      - We start by creating a class of our creator
        - Creator itself can be concrete if it can provide a default object or it can be abstract
        - Implementation will override the method and return an object
    - Example UML:
![](https://user-images.githubusercontent.com/31788288/139601057-f7fbfe84-ec7c-4ede-91f5-3b29cf382a9e.png)
    - Implementation Considerations
      - The creator can be concrete class & provide a default implementation for the factory method. In such cases you will create some "default" object in base creator.
      - you can also use the simple factory way of accepting additional arguments to choose between different object types. Subclasses can then override factory method to selectively create different object for some criteria.
    - Design Considerations
      - Creator hierarchy in factory method pattern reflects the product hierarchy. We typically end up with a concrete creator per object type.
      - Template method design pattern often makes use of factory methods.
      - Another creational design pattern called "abstract factory" makes use of factory method pattern
    - Examples:
      - java.util.Collection (or java.util.AbstractCollection) has an abstract method called iterator(). This method is an example of factory method.
        - Remember, the most defining characteristic of factory method pattern is "subclasses providing the actual instance"
    - Pitfalls
      - More complex to implement. More classes involved and need unit testing
      - you have to start with factory method design pattern from the beginning. its not easy to refactor existing code into factory method pattern.
      - Sometimes this pattern forces you to subclass just to create appropriate instance.
      -
  #### Prototype
  - 
    - We have a complex object that is costly to create. To create instances of such class, we use an existing instance as our prototype
    - Prototype will allows us to make copies of existing object & save us from having to recreate objects from scratch.
![](https://user-images.githubusercontent.com/31788288/140995804-9f0247be-42d2-45ff-b128-0104396e82c9.png)
    - Implement a Prototype
      - We start by creating a class which will be a prototype
        - The class must implement cloneable interface
        - Class should override clone method and return copy of itself
        - The method should declare CloneNotSupportedException in throws clause to give subclasses chance to decide on whether to support cloning
        - clone method implementation should consider the deep & shallow copy and choose whichever is applicable
![](https://user-images.githubusercontent.com/31788288/140996328-54110226-d4f0-4028-90c5-87b3093de49f.png)
     - Implementation Considerations
       - Pay attention to the deep copy and shallow copy of references. Immutable fields on clones save the trouble of deep copy.
       - Make sure to reset the mutable state of object before returning the prototype. its a good idea to implement this in method to allow subclasses to initialize themselves.
       - clone() method is protected in Object class and must be overridden to be public to be callable from outside the class.
       - cloneable is a "marker" interface, an indication that the class supports cloning
    - Design Considerations
      - Prototypes are useful when you have large objects where majority of state is unchanged between instances and you can easily identify that state
      - A prototype registry is a class where in you can register various prototypes which other code can access to clone out instances. This solves the issue of getting access to initial instance.
      - Prototypes are useful when working with Composite and Decorator Patterns
    - Examples of Prototype
      - Object.clone() is an example of prototype
      - This method is provided by java and can clone an existing object, thus allowing any object to act as a prototype. Classes still need to be Cloneable but the method does the job of cloning object
    - Compare with Singleton 
![](https://user-images.githubusercontent.com/31788288/141657648-15abb567-f4b6-4eb4-9b08-99cb195fd979.png)
    - Pitfalls
      - Usability depends upon the number of properties in state that are immutable or can be shallow copied. An object where state is compromised of large number of mutable objects is complicated to clone.
      - In java the default clone operation will only perform the shallow copy so if you need a deep copy you have to implement it.
      - Subclasses may not be able to support clone and so the code becomes complicated as you have to code for situations where an implementation may not support clone
  #### Abstract Factory
  - 
    - Abstract factory is used when we have two or more objects which work together forming a kit or a set and there can be multiple sets or kits that can be created by the client code
    - So we separate client code from concrete objects forming such a set and also from the code which creates these sets.
![](https://user-images.githubusercontent.com/31788288/141658035-9fe51c4b-33ad-412c-9c36-2c9ba9fc77ca.png)
![](https://user-images.githubusercontent.com/31788288/141658155-4e9f362b-f6bf-4d71-9611-04b6cc44e410.png)
    - Implement Abstract Factory
      - We start by studying the product "sets"
        - Create abstract factory as an abstract class or an interface
        - Abstract factory defines abstract methods for creating products
        - Provide concrete implementation of factory for each set of products
      - Abstract factory makes use of factory method pattern. you can think of abstract factory as an object with multiple factory methods
![](https://user-images.githubusercontent.com/31788288/141658335-2111db3f-c815-4438-b3b6-b498bfe21f1a.png)
    - Implement Considerations
      - Factories can be implemented as singleton, we typically ever need only one instance of it anyway
      - Adding new product type  require changes to the base factory as well as all implementation of factory
      - we provide client code with concrete factory so that it can create objects
    - Design Considerations
      - When you want to constrain object creations so that they all work together then abstract factory is good design pattern
      - abstract factory uses factory method pattern
      - if objects are expensive to create then you can transparently switch factory implementation to use prototype design pattern to create objects
    - Example of Abstract Factory
      - javax.xml.parsers.DocumentBuilderFactory is a good example of an abstract factory pattern
    - Compare Factory and Abstract Factory
![](https://user-images.githubusercontent.com/31788288/168553885-d8340608-f900-4f28-8aca-81ebd9c29d3a.png)
    - Pitfalls
      - a lot more complex to implement than factory method.
      - adding a new product required changes to base factory as well as ALL implementations of factory
      - Difficult to visualize the need at start of development and usually start out as a factory method
      - abstract factory design pattern is very specific to problem of "product families"
  #### Singleton  
  - 
    - A singleton class has only one instance, accessible globally through a single point (via method/field)
    - Main problem this pattern solves is to ensure that only a single instance of this class exists
    - any state you add in your singleton becomes part of "global state" of your application
    - UML
![image](https://user-images.githubusercontent.com/31788288/168579622-6a4a2b6a-d112-41e5-9d7a-db24903345e8.png)
    - Implement a Singleton
      - Controlling instance creation
        - Class constructor must not be accessible globally
        - subclassing / inheritance must not be allowed
      - keeping track of instance
        - Class itself is a good place to track the instance
      - giving access to the singleton instance
        - A public static method is a good choice
        - can expose instance as final public static but it wont work for all singleton implementations
    - Two options for implementing a singleton
      - Early initialization - eager singleton
        - create singleton as soon as class is loaded
      - Lazy initialization - Lazy singleton
        - singleton is created when it is first required
![image](https://user-images.githubusercontent.com/31788288/168649298-c92cd331-fe3a-41a4-8abd-e078a7332c1e.png)
![image](https://user-images.githubusercontent.com/31788288/168649961-f7dd9ce3-78d0-42c1-953f-cb89c115fe65.png)
    - Implementation considerations
      - Early/Eager initialization is simplest & preferred way, always try to use it first
      - the classic singleton pattern implementation uses double check locking and volatile field
      - the lazy initialization holder idiom provides best of both worlds, you dont deal with synchronization issues directly and is easy to implement
      - you can also implement singletons using enums, however due to pre-conceptions about what an enum is, it may be hard sell during code review especially if singleton has mutable fields
      - if the simple solution works then use it
    - Design considerations
      - Singleton creation does not need any parameters, if you find yourself in the need of support of constructor arguments, you need a simple factory or factory method pattern instead
      - Make sure that your singletons are not carrying a lot of mutable global state
    - Example of singleton pattern
      - java.lang.Runtime is a singleton class
![image](https://user-images.githubusercontent.com/31788288/168654181-e200d9aa-be83-4b11-9c00-58951876c604.png)
    - Pitfalls
      - Singleton pattern can deceive you about true dependencies, since they are globally accessible its easy to miss dependencies
      - 
  - Object Pool

