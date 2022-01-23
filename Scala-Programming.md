## Sample Code:
https://github.com/rockthejvm/udemy-scala-beginners

## Scala Basics
### Values, Variables and Types
 ### VALs
   - val x: Int = 42
   - x=2 will give error since VALs are immutables
   - datatype of vals can be ignored since scala can infer it like "val x=42"
   - semicolon is not required to terminate statement
   - Int, Boolean, String, Char, Short, Long, Float, 
 ### VARs
   - VARs are mutable
 ### Expressions
   - val x = 1+2
   - Instructions vs Expressions
     - Instructions are executed(think java), expressions are evaluated(Scala)
     - If is an expression ex: println(if(true) 5 else 3) will return 5
     - discourage to write loops in scala
     - Everything in scala is an expression!
     - Unit -- void
       - val aWeirdValue = (aVariable = 3) // Unit
       - println(aWeirdValue), this will print "()" which is Unit
     - Code Blocks
       - code written within curly braces like val aCodeBlock = {}
 ### Functions:
   - def aFunction(a: String, b: Int): String = a + " " + b
   - we can also write a block -->  
       - def aFunction(a: String, b: Int): String = { a + " " + b }
   - parameter less functions can be called with out round brackets 
   - return type is not important, Compiler will figure out by its own
      - but for recursive function we need to define return type since compiler can not find out 
   - when you need loops, use recursion.
![Recursion](https://user-images.githubusercontent.com/31788288/146328938-9c98305f-1999-46b9-bf8b-82175bb12a38.png)
   - function with side effect
     - def aFunctionWithSideEffects(aString: String): Unit = println(aString)
   - you can define auxiliary function inside a function
![AuxiliaryFunction](https://user-images.githubusercontent.com/31788288/146329728-1a65ab96-3893-495b-bef7-596252f30d79.png)
   - Exercise:
![Exercise](https://user-images.githubusercontent.com/31788288/146330419-90a0b021-f20f-4abf-aa42-28846edd6996.png)
![ExerciseAns](https://user-images.githubusercontent.com/31788288/147491265-a2d07b01-a8c4-415f-a043-f8f88b477f49.png)
   - Tail Recursion: Recursion without stack overflow
     - if not sure then we can add @tailrec so that compiler will raise error if function is not tail recursion
     - when you need loops use tail recursion
![TailRecursion](https://user-images.githubusercontent.com/31788288/147493695-5d932ac1-edb6-4602-8827-0154b97bee65.png)
   - Tail Recursion Exercise:
![TailRecursionExercise](https://user-images.githubusercontent.com/31788288/147493870-1239b6d2-0a07-46e7-af18-27c2e00c09af.png)
![TailRecursionExerciseSol](https://user-images.githubusercontent.com/31788288/147870382-c95f2c81-2087-4386-b4c9-47b95fc0d940.png)
![TailRecursionExerciseSol2](https://user-images.githubusercontent.com/31788288/147870457-de1e0493-706b-486b-939b-91c0dcec36c7.png)

### Call by name and Call by value
![callbynameValue](https://user-images.githubusercontent.com/31788288/147870584-d35727e9-e4bd-4fde-b724-025265c4d1e0.png)
![callbynameValue1](https://user-images.githubusercontent.com/31788288/147870668-e1fa9a24-bcf5-4a41-8162-e1d41b0499d3.png)
![callbynameValue2](https://user-images.githubusercontent.com/31788288/147870734-a8b4fd52-019a-4684-a3e2-25d6dff14a81.png)

### Default and Named Arguments
![DefaulandNamedArguments](https://user-images.githubusercontent.com/31788288/147870905-13005be9-4b10-4b81-8bc3-2ce4bbc3dd93.png)


### Smart Operations on Strings
![SmartOperationsOnStrings](https://user-images.githubusercontent.com/31788288/147871069-35d0e8f9-3d4b-4c27-a32e-49485ed246bf.png)
![SmartOperationsOnStrings1](https://user-images.githubusercontent.com/31788288/147871119-9a0a0fb4-0802-41e8-827a-c1a766fd1b7c.png)
![SmartOperationsOnStrings2](https://user-images.githubusercontent.com/31788288/147871157-a30b2ae0-04b0-4b30-a61c-fd5c849a91a5.png)
![SmartOperationsOnStrings3](https://user-images.githubusercontent.com/31788288/147871199-c71b89e0-0bfa-4955-94a3-aee8652ec770.png)
![SmartOperationsOnStrings4](https://user-images.githubusercontent.com/31788288/147871248-658156ec-29f1-4735-a2d4-8d4c30bae57f.png)


## Object oriented programming in Scala
![OO1](https://user-images.githubusercontent.com/31788288/147871512-e74420ec-3f55-4391-a471-01ea6237fc92.png)
![OO2](https://user-images.githubusercontent.com/31788288/147871574-f8d2c266-6496-4d82-9451-0f611ac24462.png)

### Excercise
![Excercise1](https://user-images.githubusercontent.com/31788288/147871769-96872a53-3895-4166-b211-2c05ae5a2a73.png)
![ExcerciseAns](https://user-images.githubusercontent.com/31788288/148643586-97879359-0fb7-4914-bd38-de354f6aa032.png)


### Method notations
 - Operator notation (Infix notation) : method can be used as operator if it has single argument
![OperatorNotation](https://user-images.githubusercontent.com/31788288/148644121-41371375-70db-4b83-b1eb-f857dd3af9c5.png)
 - All operators are methods
![OperatorNotation1](https://user-images.githubusercontent.com/31788288/148644173-ee98eacd-7dfd-46a9-b9cb-57323386c5a6.png)
 - prefix annotation
   - (-1 = 1.unary_-)
     - unary_ prefix works only with - + ~ !
 - posfix annotation
   - only available with method with no arguments
     - println(mary.isAlive) == println(mary isAlive)
 - apply method - object() will call object.apply() by default by compiler
   - it can be parameterized  
![ApplyMethod](https://user-images.githubusercontent.com/31788288/148645467-d43e5907-9ed6-445f-8f40-fcb1b27e83cf.png)
![ApplyMethod1](https://user-images.githubusercontent.com/31788288/148645510-c5b9653e-83a2-4e16-9132-5f47b3d69ac9.png)
 - Exercise 
![Exercise](https://user-images.githubusercontent.com/31788288/148645689-13eb9a45-710f-4a1b-92cb-4aa9f9c6b77a.png)
![takeaway](https://user-images.githubusercontent.com/31788288/148645967-2a24f2cb-a33b-4882-8470-095dfc707e35.png)

### Objects
  - scala does not have class level functionality means static in terms of java
  - object has class level functionality
  - scala object is a singleton object
![object](https://user-images.githubusercontent.com/31788288/148683463-f1c74fef-8183-41ed-a763-2940bb7d92eb.png)
  - Companions - object and class usually written together with same name
![Companions](https://user-images.githubusercontent.com/31788288/148683552-93fcf440-9fc6-4ec6-ae80-e676aea717f8.png)
![takeaways](https://user-images.githubusercontent.com/31788288/148683781-28f0b0cf-e27b-4222-9f18-d49b6a384067.png)

### Inheritance
  - access modifiers - private, protected, default (public)
  - constructors
![constructors](https://user-images.githubusercontent.com/31788288/148683992-b2dbf7ef-a1bb-4429-9efb-f6f1ba1e1dc0.png)
  - overriding
![overriding](https://user-images.githubusercontent.com/31788288/148684066-48022432-3b09-45eb-9d96-58993594b681.png)
  - type substitution (polymorphism)
  - super
  - preventing overrides 
    - use final on members
    - use final on class
    - seal the class: extend classes in this file, prevent extension in other files
![sealed](https://user-images.githubusercontent.com/31788288/148684369-d1f5eef2-94f2-4f14-aabf-40ec3b7c3c22.png)

### Abstract 
  - traits can have implementation and non-implementation both
  - can not be instantiated  
![Abstract](https://user-images.githubusercontent.com/31788288/148684610-5492cdf3-bc23-4b86-a04f-19f1c9be645b.png)

### traits (Interface)
  - traits can be extended along with Abstract class
  - traits can have implementation and non-implementation both
![traits](https://user-images.githubusercontent.com/31788288/148684718-f43a7a8b-b28f-4864-a0c0-d074d2efc068.png)
  - difference between Abstract and traits
![absVstraits](https://user-images.githubusercontent.com/31788288/148684899-217f5a79-3a01-4e2f-be2d-8829c1966056.png)

#### Type hierarchy in Scala
![typeHeararchyInScala](https://user-images.githubusercontent.com/31788288/148685077-b729087a-267e-4cdc-9ef2-d543cb1c5242.png)

#### Exercise
![Exercise](https://user-images.githubusercontent.com/31788288/148685167-93b62e9b-30b5-4680-8f1e-43e8c4d2b094.png)
![ExerciseAns](https://user-images.githubusercontent.com/31788288/148685374-494262ba-ef27-4039-9406-ad7ecc88fb71.png)

#### Takeaway
![Takeaway](https://user-images.githubusercontent.com/31788288/148685694-a4a9ba0c-65b1-4c74-a064-d313f061428a.png)

### Generics
  - class can be type parameterized
  - object can not be type parameterized
![Generics](https://user-images.githubusercontent.com/31788288/148694894-7bb9791b-50b8-4be0-9ed1-91916c2a3d78.png)
  - variance problem
    - Covariance : parent can have child
    - InVariance : only same type can be used
    - Contravariance : child can have parent
![variance](https://user-images.githubusercontent.com/31788288/148695198-0a9d51ea-acb3-4006-856f-75b340ceef34.png)
  - bounded types
    - upper bounded type : can extend subtype of parent
![upperBoundedType](https://user-images.githubusercontent.com/31788288/148695274-0a22833a-01e8-4c91-a6d4-1b7949a0690b.png)
    - lower bounded type : can extend super type of parent
![lowerBoundedType](https://user-images.githubusercontent.com/31788288/148695446-107d237b-4107-404c-b41b-d577bfd12fdd.png)
  - Advanced problem
![AdvancedProblem](https://user-images.githubusercontent.com/31788288/148695614-ab2ac32e-6f3a-4019-aa40-c5e3f42cff34.png)
![takeaway1](https://user-images.githubusercontent.com/31788288/148696212-449ae464-515d-4a78-89e9-6aca0abc90e4.png)
![takeaway2](https://user-images.githubusercontent.com/31788288/148696243-b46bc006-b303-4d88-bcbc-0fc051deadd8.png)

### Anonymous classes
  - class with inline implementation
![AnonymousClasses](https://user-images.githubusercontent.com/31788288/148696442-b4bf14be-5400-4f91-bc42-697dec431c14.png)
  - anonymous class works for both abstract and non-abstract classes
![AnonymousClasses1](https://user-images.githubusercontent.com/31788288/148696578-bc175299-3fb9-4fef-9e8b-ffbe1aa093d6.png)
![takeaway](https://user-images.githubusercontent.com/31788288/148696636-5f9e202a-9cb7-4dd9-b448-de31f8375308.png)
![exercise](https://user-images.githubusercontent.com/31788288/148696787-4c16fdb4-4a76-40f8-b6a3-49f06c9e1149.png)

### Case Classes
  - case classes implements equals, hasCode, toString bydefault, copy methods
![CaseClasses](https://user-images.githubusercontent.com/31788288/149675221-7a89bd44-0290-42be-9783-e1a5f7382c34.png)
![CaseClasses1](https://user-images.githubusercontent.com/31788288/149675313-a6c42b23-c2c5-4a99-801b-468631f6eebe.png)
![CaseClasses2](https://user-images.githubusercontent.com/31788288/149675401-9e394c49-e518-4ba4-b8f1-bdd82de57c72.png)

### Enums
![Enums](https://user-images.githubusercontent.com/31788288/149675646-c77a7b49-6599-45b3-b4b0-d2579e93aea9.png)
![Enums1](https://user-images.githubusercontent.com/31788288/149675808-efc847b6-ff89-4f1d-92f6-78169d29c6be.png)

### Exceptions
![Exceptions](https://user-images.githubusercontent.com/31788288/149676008-dee5359a-c873-4abd-9183-2d124d0b6aae.png)
![ExceptionsExercise](https://user-images.githubusercontent.com/31788288/149676225-660f12bc-a3f3-4d81-9e0f-9314cb115617.png)
![ExceptionsExerciseSol](https://user-images.githubusercontent.com/31788288/149676300-12aa87c2-62ef-492e-91e6-7bffdfe190bf.png)
![ExceptionsExerciseSol1](https://user-images.githubusercontent.com/31788288/149676448-45a896f5-1414-45a3-a46e-603a73a232f5.png)
![ExceptionsTakeaway](https://user-images.githubusercontent.com/31788288/149676600-2639e9d5-5de7-4d48-9752-caa2c10a950d.png)

### Packaging and imports
  - Package Object: are one package object per package and its value/methods can be used in other classes in same package
![packageObject](https://user-images.githubusercontent.com/31788288/149677094-04567f71-9795-460c-9c4e-fc3724c8cdb0.png)
  - import more than one class from other package: `import playground.{PrinceCharming, Cinderella}`
  - import all classes of a package: `import playground._`
  - change name of the class at import: `import playground.{PrinceCharming, Cinderella => Princess}`
  - default imports:
![defaultImports](https://user-images.githubusercontent.com/31788288/149677323-3a98f01d-7df3-4486-94fd-23fa5f3c715c.png)
![takeaway](https://user-images.githubusercontent.com/31788288/149677377-69281ce9-d22e-444a-b48e-30ac477cf3b3.png)

## Functional Programming
  - all scala functions are objects
  - higher order functions: either receive function as parameter or return function as a result
  - Use function as first class elements
![function](https://user-images.githubusercontent.com/31788288/149677527-f48d3714-19c2-4af4-93cd-a05f189de2fa.png)
  - Function types: scala support maximum 22 parameter as function type
![functionType](https://user-images.githubusercontent.com/31788288/149677617-3d1e4830-e9ce-4835-a395-41e74c3283ac.png)
![Exercise](https://user-images.githubusercontent.com/31788288/149677736-fb084cfa-f817-4812-b1d9-762fd338f546.png)
![Exercise1](https://user-images.githubusercontent.com/31788288/149705148-9274371c-d002-4cd9-966d-62be1576694a.png)
![Exercise2](https://user-images.githubusercontent.com/31788288/149706577-ad83b976-f839-41a1-b4ac-8cd97910e4a7.png)
![takeAways](https://user-images.githubusercontent.com/31788288/149706750-bfa34415-52f3-4119-b532-59f9d63695d8.png)

### Anonymous Functions
![AnonymousFunctions](https://user-images.githubusercontent.com/31788288/149706984-bd107f59-821f-48a9-893f-1eed9cc53bad.png)
![AnonymousFunctions1](https://user-images.githubusercontent.com/31788288/149707866-639b7f61-285c-4aab-9bec-54f03c325d3d.png)
![AnonymousFunctions2](https://user-images.githubusercontent.com/31788288/149708074-3a932944-ef6b-473f-8aac-395fd8f2bbcc.png)
![AnonymousFunctions3](https://user-images.githubusercontent.com/31788288/149708452-c46a2bf1-8c95-4000-8034-c529a09ef307.png)
![AnonymousFunctions4](https://user-images.githubusercontent.com/31788288/149708607-5bddf539-012b-40b1-82df-6aa56bc5547b.png)
![takeAways](https://user-images.githubusercontent.com/31788288/149708992-9f9d6ef0-86ad-4386-9ce6-c264c2843481.png)


### Higher order functions
![HOF1](https://user-images.githubusercontent.com/31788288/149709700-8df8df58-9cd6-41ff-95d3-89394e0ca89f.png)
![HOF2](https://user-images.githubusercontent.com/31788288/149711243-24f9fbb1-becf-4019-8667-9c4bf5b473c0.png)

#### Curried function
![CurriedFunction](https://user-images.githubusercontent.com/31788288/149712444-75ab3e94-da6f-4479-80c9-c116fd4972fc.png)
![CurriedFunction1](https://user-images.githubusercontent.com/31788288/149712884-91cf5d92-276d-4db5-a162-3eb581ae8e54.png)
![Takeaway](https://user-images.githubusercontent.com/31788288/149713205-3a1ddd91-bb3a-4ccb-b8c0-f434c06aab1a.png)

#### Exercise 
![Exercise](https://user-images.githubusercontent.com/31788288/149714288-0ad91f82-5897-4293-bbae-899eb30d3e99.png)

### map, flatmap, for-comprehensions
![listmap](https://user-images.githubusercontent.com/31788288/150530249-3122efe7-f4b0-4b36-aa24-1a9a5ec9c09b.png)
![listmap1](https://user-images.githubusercontent.com/31788288/150530704-45af7942-4994-4d86-b8bd-ec10861ecc23.png)
#### for-comprehensions
![forComprehensions](https://user-images.githubusercontent.com/31788288/150531787-a53bb49e-8f22-44e2-85e4-770cbbe1bcc1.png)
![forComprehensions1](https://user-images.githubusercontent.com/31788288/150532039-fa708de4-97c5-4dcb-bdbb-e5be52e5068b.png)

### Collections
![Collections](https://user-images.githubusercontent.com/31788288/150534420-81b6bf1a-2590-4253-b8fc-869b50b7197d.png)
#### Immutable Collections
![immutableCollections](https://user-images.githubusercontent.com/31788288/150540943-c159a0ff-6c1d-499c-8acb-e4a5e64c6c17.png)
#### Mutable Collections
![MutableCollections](https://user-images.githubusercontent.com/31788288/150601286-c7a79dbe-bca8-46ef-8746-da4f0d691d0b.png)
![Collections](https://user-images.githubusercontent.com/31788288/150601407-637f952d-0b94-4170-a4fa-c161aae37d02.png)

### Sequences: List, Array, Vector
![Sequences](https://user-images.githubusercontent.com/31788288/150601859-6a18d1a5-203c-427e-a3fa-efbb56b08506.png)
![Sequences1](https://user-images.githubusercontent.com/31788288/150602162-31e4897e-cc89-4b84-9c14-624419429a64.png)

#### List
![List](https://user-images.githubusercontent.com/31788288/150602581-846e29ab-7c4f-400c-90f7-aed6af210a0d.png)
![List1](https://user-images.githubusercontent.com/31788288/150602837-68cd24ba-6966-4f2b-87ec-fd8dccff7ef5.png)
![List2](https://user-images.githubusercontent.com/31788288/150602916-7d1a2bea-15c7-4aca-a475-a6812d9c010f.png)
![List3](https://user-images.githubusercontent.com/31788288/150603095-11c876d8-286b-4aa1-8105-2d3fdd82d0aa.png)

#### Array
![Array](https://user-images.githubusercontent.com/31788288/150603247-2630b603-c7a1-4911-83ec-88ba58917897.png)
![Array1](https://user-images.githubusercontent.com/31788288/150603442-6779ac99-4b11-4210-90df-c300886144f5.png)
![Array2](https://user-images.githubusercontent.com/31788288/150603660-a6a0fb0c-0732-4728-b753-748bd2e217d0.png)
![Array3](https://user-images.githubusercontent.com/31788288/150603822-4a3377bc-26b4-4896-bf95-0e77d9a0c533.png)

#### Vector
![Vector](https://user-images.githubusercontent.com/31788288/150604145-cfb00034-4ad3-4219-9698-ae70d0d88039.png)
![VectorVsList](https://user-images.githubusercontent.com/31788288/150652137-32504de1-33a9-459c-a144-f43a8fb73bdd.png)
![VectorVsList1](https://user-images.githubusercontent.com/31788288/150652175-89a25441-f5b1-4a2a-abd7-440e510dd948.png)

### Tuples and Maps
![Tuples](https://user-images.githubusercontent.com/31788288/150652305-e21e8f6e-4ec0-493d-b9dd-b39934670057.png)
![Maps](https://user-images.githubusercontent.com/31788288/150652491-fdff8976-2e69-43ea-9879-2cdbb5dcecc1.png)
![Maps1](https://user-images.githubusercontent.com/31788288/150652573-aff787b9-a8ec-4957-9677-ca3b1f0c584e.png)
![Maps2](https://user-images.githubusercontent.com/31788288/150652719-500ccde4-c49b-4fbc-a798-949968fb9f0c.png)
![Takeaways](https://user-images.githubusercontent.com/31788288/150652813-4917ba23-a883-4269-9e44-0f1f2dc92529.png)
![Exercises](https://user-images.githubusercontent.com/31788288/150652915-8883419b-5e9b-4705-8ade-11a85837abef.png)
![Exercises1](https://user-images.githubusercontent.com/31788288/150654237-7991c1ab-2c9a-4794-af5f-3aabadd23147.png)
![Exercises2](https://user-images.githubusercontent.com/31788288/150654511-ea5975b3-b316-437f-850b-9f2a84730218.png)
![Exercises3](https://user-images.githubusercontent.com/31788288/150654606-51541df0-7717-40a6-920a-2edafd90aed0.png)
![Exercises4](https://user-images.githubusercontent.com/31788288/150654749-97595fc6-a531-40ba-9ee3-2ea824718d20.png)
![Exercises5](https://user-images.githubusercontent.com/31788288/150654917-6f934a78-8791-4a55-b8c3-0585340c6400.png)
![Exercises6](https://user-images.githubusercontent.com/31788288/150655123-529bf9fb-b365-4fe2-b33c-245e295a3f58.png)

### Options
  - prevention for NullPointerException
![Options](https://user-images.githubusercontent.com/31788288/150655447-30b96478-f4ec-4e2f-bdb8-3300e2d5656c.png)
![Options1](https://user-images.githubusercontent.com/31788288/150655552-430eb9f8-592c-4836-b45d-63fd2760ffb4.png)
![Options2](https://user-images.githubusercontent.com/31788288/150655605-e2cd17ae-0a94-4a47-9cbc-06d5e8cc8c46.png)
![Options3](https://user-images.githubusercontent.com/31788288/150655659-cb635b5c-c787-458c-9678-e2e0cb071963.png)
![Options4](https://user-images.githubusercontent.com/31788288/150655777-94973f53-fb68-4d8a-bca9-0a89db87d358.png)
![Options5](https://user-images.githubusercontent.com/31788288/150655930-64fbf39a-a24b-45e2-9048-f32c90c21fb9.png)
![Options6](https://user-images.githubusercontent.com/31788288/150656003-3bf448fb-e496-41fe-982b-ffbfaea80176.png)
![Options7](https://user-images.githubusercontent.com/31788288/150656160-ae2b6768-5492-4a9b-968a-dfbb44d74f47.png)
![takeaway](https://user-images.githubusercontent.com/31788288/150656223-39e7bda2-be0b-45ab-8efa-372e1f37bc3a.png)

### handling failures
![handlingFailures](https://user-images.githubusercontent.com/31788288/150656299-3ed9dd09-b086-4877-9749-82f52e337d6a.png)
![handlingFailures1](https://user-images.githubusercontent.com/31788288/150656416-0f43c701-1f34-4a80-8609-0edfa1f8b087.png)
![handlingFailures2](https://user-images.githubusercontent.com/31788288/150693609-1d95519a-bced-4ae5-9824-4d887ebfdf90.png)
![handlingFailures3](https://user-images.githubusercontent.com/31788288/150693732-3531c757-8618-4454-8f1a-0243567390b7.png)
![exercise](https://user-images.githubusercontent.com/31788288/150693920-0fd3ce96-3cc8-4637-a5e0-4299254c9222.png)
![exercise1](https://user-images.githubusercontent.com/31788288/150694170-40265a2f-7c86-4dfe-a852-02eb91a6327f.png)
![exercise2](https://user-images.githubusercontent.com/31788288/150694249-4b3afacc-af0f-4dda-a6ea-34f396a7a12e.png)
![takeaway](https://user-images.githubusercontent.com/31788288/150694374-41747e6a-3205-4786-a30d-9e0e494d7d6b.png)

## Pattern Matching









