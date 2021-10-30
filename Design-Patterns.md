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
    - 
  - Simple Factory
  - Factory Method
  - Prototype
  - Singleton
  - Abstract Factory
  - Object Pool

