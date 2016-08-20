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