无数种可能性的题，或者后面的结果取决于前面的结果，而前面的结果不同组合又会产生不同结果：    
Recursion; Divide and Conquer; DP 
### Different Ways to Add Parentheses
-> Divide and Conquer


如果题目中要求查找repeated string 或 repeated integer之类的：    
1）如果是letter 可以建立一个size 为26 的数组，letter 出现一次，相应位置加一或减一    
2）可以用hashmap 用key 来存储已经出现过的，判断是否containsKey来判断    
3）Bit manipulation: i xor 如果出现过两次可以被消除，因此可以把出现单词的找出来    
                    ii 相应位置的bit 相加然后取相应的模 sum%3 sum%4 (3,4 repeat 的次数）  

### How to choose data structure:
1) Key value pair -> hash map
2) find the smallest and can also be added more elements -> heap
  
