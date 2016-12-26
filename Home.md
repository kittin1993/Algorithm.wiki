****Floyd's cycle-finding algorithm****
https://en.wikipedia.org/wiki/Cycle_detection#Tortoise_and_hare

****In java, the difference of string == NULL and string == ""****
http://stackoverflow.com/questions/4802015/difference-between-null-and-empty-java-string     

Input is string, consider the string == null

### KMP algorithm:
Search whether a substring existing in one string
brutal force: two for loop -> complexity O(mn)
KMP -> time complexity O(m+n)    
       space complexity O(n)                  
https://www.youtube.com/watch?v=GTJr8OvyEVQ

key point:看是否substring 内部有重复(abcdaby, ab and ab) 如果内部有重复则不再重复对比（假设y is not matching, 因为前面已经有一个ab, 即使suffix也是prefix，说明原string里一定有一个ab了，那再从c开始重新比较），如果遇到不match的，从不重复的那一位开始比较

### Reservoir_sampling or Knuth's shuffle
http://www.geeksforgeeks.org/reservoir-sampling/       
when to use reservoir sampling:
each item has the equal chance to be returned, do not consume a lot of memory          

Linked List Random Node -> do not have to have fixed length

### Fisher–Yates shuffle

Shuffle an Array           
To shuffle an array a of n elements (indices 0..n-1):          
  for i from n - 1 downto 1 do                  
       j = random integer with 0 <= j <= i  (random.nextInt(i+1))                 
       exchange a[j] and a[i]          

### minimax
Minimax (sometimes MinMax or MM[1]) is a decision rule used in decision theory, game theory, statistics and philosophy for minimizing the possible loss for a worst case (maximum loss) scenario.

Guess Number Higher or Lower II ???                        

https://en.wikipedia.org/wiki/Minimax

Questions:
Shortest Palindrome ??             
https://discuss.leetcode.com/topic/21068/my-7-lines-recursive-java-solution

word frequency
bash script

