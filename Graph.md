Two important things:
Clone Graph     

Topological sorting (bfs)
        
Clone Graph:   
graph/tree/list 都是点边结构     
clone时先克隆点再克隆边

solution:
1. hashTable : 记录映射关系 1 -> 1' 2 -> 2' .....      
2. linkedlist  next 表示所映射的node， next.next 表示实际连接的node （weakness -> 破坏list结构 advantage: save O(n) space

两道题：
### Copy List with Random Pointer (directed Graph)
### Clone Graph (Undirected Graph)

3 steps:
1. get all nodes (BFS -> queue to implement)          
2. copy nodes (using hashMap to contain relation)         
3. copy relationship       

Topological Sorting

A->B->C->A 该种情况不能排序 （循环）

A -> B A的出度是1， B的入度是1
2 steps：
1. using a hashtable and calculate the in-degree of each node, store in the table
2. find all nodes 入度是 0， 放入队列
3. 取出一个node，放入最终的arraylist， 所有它block的点的入度都减1， 如果此时有点的入度变成了0， 将其放入队列
   直到队列变empty
（类似BFS）
4. 返回最终的arraylist

Example:
Course Schedule

### DFS
permutation
subsets
＝> 既是backtrack又是DFS

DFS 其实就是用recursion的方式实现n重循环

### BFS
典型问题：string transformation 从一个状态到另一个状态， 并且每一次都是1的变换代价， 找一个从起点到终点的最短距离
        => 一般都是BFS的问题              

其实本题就是一个无向图的最短路问题，从起点到终点的最短路径， 中间的每条路径都为1
BFS complexity: M个vertex N条edge
time o(n+m) since m is much larger than n, equals o(m)
space o(n) every vertex will go into the queue once and get out of the queue once

Word Ladder  -> BFS level order traverse  **Very Important!!!**

### Summary

DFS : o(n^2) o(n!) 
1. find all possible solutions
2. permutation / subsets

BFS:  o(m) o(n)
1. graph traverse (每个node只经历一遍）
2. find the shortest path in a simple graph

BFS + DFS :    
Word Ladder ii