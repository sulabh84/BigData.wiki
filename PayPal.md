PayPal interview:
```
First round :
1st: Merge two sorted list
2nd: Find any duplicate from character arrays

Second round:
1st - locker allocation
      Locker is of different sizes
Ans- use stack with non occupied keys
         Map keeps the record of occupied  keys

2nd - search a number from a list which has number increasing then decrising

3rd - generate a unique number with a service which is scalable

Third round:

1st:
  How will you write connection manager - attribute you consider
                     Idle time
                     Number of conn
     Looking for design patterns - singleton
2nd:
        How is application thread maps to Kernal thread
3rd:
        What is persistent/NonPersis process
4th:
        There is a list of Numbers from a range of 1-N but there is one number is missing.. Find out the missing number 
5th:
        CAP theoram
6th:
        Sharding concept for searching a value
```

### 10-May-22
```
Q1:

T1 , <T2, T3>
T2, <T4, T5>
T4, <T5, T6>
T6, <T7>

T8, <T7, T9>

Soln: T7, T6, T5, T4, T2, T1

1: T1
Stack : T1,T2,T3
Queue: 
2: T2
Stack: T1,T2,T4,T5,T3
Queue: 
3: T4
Stack: T1,T2,T4,T5,T6,T3,T5
Queue: 
4:T6
Stack:  T1,T2,T4,T5,T6,T7,T5,T3
Queue: 
5: T8
Stack:  T1,T2,T4,T5,T6,T7,T5,T3,T8,T7,T9
Queue: 

Q2: Tiny Url with 5 character length
  - more of read like 10 Mil 24 hours
  - less create
  - parallel generation of Tiny Url
```