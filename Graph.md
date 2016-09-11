Two important things:
Clone Graph     

Topological sorting (bfs)
        
Clone Graph:   
graph/tree/list 都是点边结构     
clone时先克隆点再克隆边

solution:
1. hashTable : 记录映射关系 1 -> 1' 2 -> 2' .....      
2. linkedlist  next 表示所映射的node， next.next 表示实际连接的node （weakness -> 破坏list结构 advantage: save O(n) space
