### Linked List Cycle II:
Basic Idea:

       /* assume that before entering cycle, there r m nodes;    
        *  the cycle length is len;     
        *  when slow meets fast, slow has go x step;    
        *  So the equation is  
        *   2 * slow = fast  
        *   2(m + x) = m + x + len   
        *         x  = len - m    
        *  so when slow stops, it always stops at the position -> len - m 
        *  so when slow.next meets head, it is the start of cycle  
        */

### Partition List:
为什么 Memory Limit Exceed？

### 2 sum/3 sum/4 sum/k sum
2 sum:   o(n)
3 sum:   o(n^2)
// remove duplication             
  while (lo < hi && nums[lo] == nums[lo+1]) lo++;            
  while (lo < hi && nums[hi] == nums[hi-1]) hi--;             

4 sum:       
1) 枚举两个数，剩下两个数用2sum
2) 通过枚举，将两个数的和存到hashtable里；再遍历，看剩下两个数的和有没有存在hashtable里（o(n^2))
   如果有多个数和相同怎么办？
