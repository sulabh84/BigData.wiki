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
  - Example: Square extends Rectangle class, where Rectangle has height and width where as square has side where height and width set to side
   - Issue: whenever we set height=20 and width=30, square give height=30 and width=30 which is wrong
     - Because child class should substitute the parent class which here not happening
   - Solution: Rectangle and Square should extend class Shape which has method calculate area
     - Now Rectangle has height and width and calculate area
     - Square has only side and calculate area 
### Interface Segregation Principle
  - Clients should not be forced to depend upon interfaces that they do not use
  - Interface pollution
    - Large Interfaces
    - Unrelated Methods
    - Indication:
      - Classes have empty method implementation
      - method implementation throw UnSupportedOperationException
      - Method implementation return null or default/dummy values
  - Write Highly Cohesive Interface
  - Example:
    - Entity interface has method like add, remove, findById, findByName
    - User Implements Entity interface and it is fine
    - Order Implements Entity interface and findByName is not possible
    - Solution:
      - Break your interface
      - implement findByName in User class only and remove it from Entity class
### Dependency Inversion Principle
  - First Part: High level Modules should not depend upon low level modules, Both should depend upon abstractions
  - Second Part: Abstractions should not depend upon details, details should depends upon abstractions
  - Example:
    - writeReport method which take a report object, convert it using JsonFormatter, write on Disk using FileWriter
    - Problem: writeReport method create objects of JsonFormatter and FileWriter which makes it dependent on it
      - if tomorrow somebody says 
        - we need to change formatter to HTML then we need to change code
        - we need to change writer to DB writer then we need to change code
    - Solution: write two interfaces Writer and Formatter
      - Pass these to writeReport method
