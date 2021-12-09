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
       - 


