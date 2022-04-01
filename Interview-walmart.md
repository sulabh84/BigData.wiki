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
     