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