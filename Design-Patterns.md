## Design Patterns
  - Creational
    - deal with process of creation of objects of classes.
  - Structural
    - deal with how classes and objects are arranged or composed
  - Behavioral
    - deal with how classes and objects interact and communicate with each other
### Creational
  - Builder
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
  - Simple Factory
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
  - Factory Method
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
  - Prototype
  - Singleton
  - Abstract Factory
  - Object Pool

