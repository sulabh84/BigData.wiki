23-Feb-2019 
--------------------------
Written:
1) Merge two sorted list in sorted order keep the same number once
2) Rotate 90 degree n*n matrix 
```
Input:
1	2	3
4	5	6
7	8	9

Output:
7	4	1
8	5	2
9	6	3

00/02	01/12	02/22
10/01	11/11	12/21
20/00	21/10	22/20
```
design:
1) Logger  
2) HttpUrl  

Java:  
1) Implement thread pool executor   
2) CacheThreadPoolExecuter  
3) How to make your object Immutable   
4) Hashmap comparable for tree  
5) String.Intern to convert from heap to string pool  
6) Concat hashmap   

9-mar-2019
----------------------
Second weekend :  
Written -)  
1) Find four integer whose sum is equal to given number from a list of integers. Complexity should not go beyond (N^2)
2) find minimum missing number from a list of integers where list is not sorted
Exp: 5,11,452,62,0,1,275,3,70,2
Ans: 4

F2F first:
1) check if tree is BST
2) max palindrome string In a string 
3) Springboot advantage over spring
4) singleton design pattern
5) Bean scope in spring?
what is prototype?

F2F second:
1) find emp name, dept, emp I'd for two highest salary for each department 
emp table: emp name,  dept I'd,  salary
Dept table: dept I'd,  dept name
2) tree of wine glasses as btree 
Function 1: pore a glass of wine from top it will spill and fill other glasses under tree
Question : find if Nth level of wine glasses are full or not


13-mar:
--------------------------
First round :
1) two list with meeting start time and end time..  
First list with start time is sorted
Find out how many meeting rooms needed??
2) list with stock price for each day
Find out max profit buying day and selling day
3) singly linked list where to find last Nth element from last

Second round:
Design patterns 
Java 8

Third round:
1) Rest Api design
Get,  put,  post,  patch,  delete 
2) query db write to csv files of millions of records
3) about project architecture 
Deployment architecture
4) how you do pagination in HTTP url
  OFFSET -> page number
  LIMIT ->  num of records each page
5) authentication and authorization - single signon

Fourth round: manager
1) Twitter design 
  Where to save images
  Followers
  Retweet
  Like
  Dislike
  Own tweets
  Followers tweet
  How to show celebrities dashboard which loads faster
   
2) Current project architecture
3) what technology stack you worked on
    Elastic search- difference between elastic search and mongo db
   How indexing works in elastic search



Walmart - 30 May
--------------------------------
First round Design round
------------------------------------------
1) Cache:
  Product price updated less frequently
  Each microservice has its own cache
  What will happen if product price is changed
  If we use distributed cache what is benefit

2) Reading files and drive the reports
   Threads are already reading - that part is done
   Design the solution to show the analysis 
   What will happen if error comes up

Second round Algo and DS round
-----------------------------------------------------
1) Max meeting can be attainded by a person where each meeting start time and end time is given
  And these meetings are not sorted
2) BST to Doubly linked list In order traversal
3) Kth largest element
4) Intersection point in two singly linked list
5) Mid point of singly linked list

Third round
----------------------
1) Find out max length of sub string with 1s with an array of 0s and 1s
Where there are m operation can be applied to flip 0 to 1

2) Singleton object in two apps in one tomcat instance
 Related to class loaders

3) write your own threadpool executor implementation



Walmart 23 dec 2020
Algo and DS:
----------------------
```
Q1: covert binary tree to right side tree. Like in order sort
                  11
                  /  \
              23     51
             /  \      /  \
           13    26  46    90
Output:
      11
        \
         23
            \
             13
                \
                 26
                    \   
                    51
                       \
                        46
                           \
                           90

Q2: sort list of integers In O(n)
       We know limited number in list 
       Duplicates should be available 
Input: 0112012110
```

22-dec-2021
-------------------------------------------------------
DS round:
------------------
1) find max seq in increasing order
Exp:  33345213
Result: 33345 , lenght=5

2) We have thread to sell based on meter and below is the price based on meter
```
meter | 1 | 2 | 3 | 4 | 5 |  6 |  7 |  8 |
price | 1 | 5 | 8 | 9 |10 | 17 | 17 | 20 |
```
find out the best combination of meter to cut the thread to get max profit:
```
Exp: Sell 8 meter
Comb: 1*8= 8 Rs
      2*4= 5*4 = 20 Rs
      2+3*2 = 5+8*2 = 21 Rs
      4*2= 9*2 = 18 Rs
      5+3 = 10+8 = 18 Rs
      6+2= 17+5 = 19 Rs
      7+1= 17+1 = 18 Rs
      8 = 20 = 20 Rs
Ans: 2+3*2= 21 Rs
```

## Prep
```
Rounds:
  1: DS algo
  2: java coding
  3: system design
  4: HM round
  5: director round
```

### Interview prep guide
```
Interview Rounds Types
    1. Coding Round (DS/Algo), Java/Scala
    2. Project and Tech fundamentals Round
    3. Design & Architecture Round
    4. Design & Architecture Round
    5. Hiring Manager Round
    6. Leadership/Panel Round
    7. HR Round


1. DS/Algorithms – Coding Round/Problem Solving
What we want to judge in this round is whether the candidate has the right frame of mind to solve problems, while
building up logically. It's not necessary that the candidate solves the question. His approach, clarity of thought is what
is more important.
    • Understanding space and Time complexities of the solution and seeing room for? improvements.
    • Evolution of solution - starts with a workable naive solution and then optimizes it.
    • Understanding of trade-offs.
    • Understands proper use of data structures, able to combine two or more data structures to achieve complex
functionality. It's a rejection if the candidate doesn't even present a working naive solution.
    • Handling edge cases and bug free quality code.
    • Able to write most optimal code/solution for given problem.
    • Strong fundaments – Java, Concurrency, Multithreading, Spring-Boot, Collections…etc.
    Sample questions:
        a. Type Forward suggestions algorithm. Now after a basic dictionary based solution, the problem can be
extended to include Marketing, Trends, Demographic etc signals to rank the suggestions.?
        b. Write a program to find all pairs of an integer array whose sum is equal to a given number.
        c. Write a program to find duplicate numbers in an array if it contains multiple duplicates.
        d. Write a program to find the Kth smallest number in a Binary Search Tree.

2. Project deep dive & Tech fundamentals
    • Whether candidate has clear understanding and deep insight of the project end to end or he/she is just
working on his/her module. We want to judge if the candidate has a broader view of the project , its tech
choices and the fundamentals of the tech used in the project
    • End to end understanding of the project?
    • Why certain technology choices are made? what are its pros and cons.?
    • Deep dive on the module he/she has worked (designed and implemented)
    • Major production issues and how he/she took care of. Scale of the project and ask if what he needs to do if
we further want to scale the project.?
    • How deep he/she have gone to understand the technology choices they have made e.g. (Big Data
Ecosystems, Kafka, NOSQL, MapReduce, Spark, Storm, Hadoop, ELK….)

3. Software/Systems Design & Architecture
LLD - Low-level design
    • Clear modules to separate concerns.?
    • Proper data flow and interaction.?
    • Use of OOP design principles - Clear abstractions, Extensibility and ease of maintenance, Interfaces
properly defined. The final code of the component should be syntactically correct and bug-free.?
    • All edge-cases should be handled.?
    • Clear exception handling (define these in contracts also)
    • TFD (Test first design) - Is a plus /?Is code testable? Are test cased written??

HLD – High Low Design
    • Clarification of requirements - resolving ambiguity before starting solution ?Listing use cases - scalability,
reliability, DR, latencies, sizing, focus areas.
    • Optimal use of big data/Open-stack technologies - right tech + right schema/Data partition strategy
?Examples: knows where to use ES and where to use Cassandra.
    • Handling data skew/data volume / Data partition strategy changing - based on sizing Design extendible to
out of scope requirements.
    • Clear design diagram.
    • System evolution from MVP to full-fledged.?
    • Talk about trade-offs, challenges, error handling ( DR)

Some Key Questions:
    • How would you scale your solution for a 10X increase in traffic?
    • Are there any single point of failures in your design?
    • Open ended Software/System Design from Scratch – (Design an online Multiplayer Chess game, Design a
fraud detection system, Design a Message Broker OR Twitter, Booking systems, Hotstar, Design the
monitoring system for Order tracking at Walmart, Uber or something similar).
    • Design Instagram (focussing on user relationship store with an emphasis on data skew in case of celebrities)
    • Strong fundamental around Distributed System design, Fault tolerance, Failover design pattern, SOLID
Principles, Modelling at transport and persistence layer.

HM & Leadership Round
    Deliver Results - Tell me about a time where you overcame an obstacle and delivered results.
    Ownership - Give an example of when you took a risk and it failed.
    Going Beyond - Tell me about a time when you could have stopped working but persisted.
    Innovate - Tell me about a time when you proposed a new idea.
    Data Driven - Tell me about a time when you had to dive deep into the data and the results you achieved.
    Decision Making - Tell me about the most difficult decision you had to make at work.
    Cost Consciousness - Tell me about a time where you thought of a clever new way to reduce costs for your product
    Adding Value - Tell me a time when you worked on an innovative project. How do you find the time to acquire new
knowledge, and continue innovating in your work?
```

## Random Problems
```
[8:39 PM, 3/31/2022] +91 97754 04209: Implement ExecutorService in 2nd round
[8:39 PM, 3/31/2022] +91 97754 04209: 1st round: currency exchange problem
[8:39 PM, 3/31/2022] +91 97754 04209: Right view of BT
Median of 2 sorted arrays
[8:39 PM, 3/31/2022] +91 97754 04209: 2nd round design round
Design recommendation engine
[8:39 PM, 3/31/2022] +91 97754 04209: Find if the given subtree is part of a binary tree
[8:39 PM, 3/31/2022] +91 97754 04209: Right view of a binary tree
[8:39 PM, 3/31/2022] +91 97754 04209: Find the all sub-arrays Who’s sum is zero
[8:39 PM, 3/31/2022] +91 97754 04209: Ok sure 
System design for item price match with different categorization which is highly scalable
[8:39 PM, 3/31/2022] +91 97754 04209: design Bookmyshow app
[8:39 PM, 3/31/2022] +91 97754 04209: Design a marketplace application like Flipkart or Snapdeal
Focus on creating reactive services
[8:39 PM, 3/31/2022] +91 97754 04209: Hld
[8:39 PM, 3/31/2022] +91 97754 04209: Process compute engine
[8:39 PM, 3/31/2022] +91 97754 04209: Order management system
[8:39 PM, 3/31/2022] +91 97754 04209: Design Notification service
[8:39 PM, 3/31/2022] +91 97754 04209: Music shuffling
[8:39 PM, 3/31/2022] +91 97754 04209: Remove repeating characters from string
[8:39 PM, 3/31/2022] +91 97754 04209: How will u debug when there are 40 microservices
[8:39 PM, 3/31/2022] +91 97754 04209: Today's round it was very general discussion. How will u improve Kafka performance, how will build high availability, resilient, fault tolerance system.
[8:39 PM, 3/31/2022] +91 97754 04209: What complex problems you have solved
[8:39 PM, 3/31/2022] +91 97754 04209: Design discussion about Facebook, some scaling problems and my project
[8:39 PM, 3/31/2022] +91 97754 04209: They asked about user behaviour analysis on e-commerce site
[8:39 PM, 3/31/2022] +91 97754 04209: Right view of a binary tree
[8:39 PM, 3/31/2022] +91 97754 04209: Find if the given subtree is part of a binary tree
[8:39 PM, 3/31/2022] +91 97754 04209: lengthOf largest substring with unique chars'
[8:39 PM, 3/31/2022] +91 97754 04209: Find the all sub-arrays Who’s sum is zero

[8:45 PM, 3/31/2022] +91 97754 04209: How will u improve Kafka performance, how will build high availability, resilient, fault tolerance system.
[8:45 PM, 3/31/2022] +91 97754 04209: What complex problems you have solved
[8:45 PM, 3/31/2022] +91 97754 04209: How will u debug when there are 40 microservices
[8:45 PM, 3/31/2022] +91 97754 04209: General discussion - what r u looking for next role, current project architecture,  proposal for improving, how do u design systems

```