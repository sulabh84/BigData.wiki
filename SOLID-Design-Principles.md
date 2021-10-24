## SOLID Principles
  - Single Responsibility Principle
  - Open Closed Principle
  - Liskov Substitution Principle
  - Interface Segregation Principle
  - Dependency Inversion Principle

### Single Responsibility Principle
  - There should never be more than one reason for a class to change
  - focused, single functionality
  - addresses a specific concern
  - Exp: UserController: it has conversion of user object, validation, store
    - Solution: we can create UserValidation, UserPersistence classes and use in UserController
### Open Closed Principle
  - Software entities(Classes, Modules, Methods etc.) should be open for extension, but closed for modification
  - Open for Extension - Extend existing behavior
    - can drive from base class and override methods
  - Closed for Modification - Existing code remains unchanged
    - avoid modifying the base class
  - Exp: PhoneSubscriber and ISPSubscriber classes has common code
    - Solution: Create a base abstract class called Subscriber and put common in Subscriber class so no need to test Subscriber class
### Liskov Substitution Principle
  - We should be able to substitute base class objects with child class objects and this should not alter behavior/characteristics of program
  - 
### Interface Segregation Principle
### Dependency Inversion Principle