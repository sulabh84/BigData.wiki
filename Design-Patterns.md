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
  - Simple Factory
  - Factory Method
  - Prototype
  - Singleton
  - Abstract Factory
  - Object Pool

