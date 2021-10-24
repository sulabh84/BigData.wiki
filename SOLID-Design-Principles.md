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
    - we can create UserValidation, UserPersistence classes and use in UserController
### Open Closed Principle
  - Software entities(Classes, Modules, Methods etc.) should be open for extension, but closed for modification
  - Open for Extension - Extend existing behavior
    - can drive from base class and override methods
    - avoid modifying the base class
  - Closed for Modification - Existing code remains unchanged
    - 
### Liskov Substitution Principle
### Interface Segregation Principle
### Dependency Inversion Principle