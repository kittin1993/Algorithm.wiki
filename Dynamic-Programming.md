## Introduction
利用已知的小规模的／子问题的结果 求得最后的问题的结果。       

每一步都要是最优解
最最一开始的最优解就是初始化～～

4 elements：      
1. 状态 state      
2. 方程 function  （状态之间的联系 ： 怎么通过已经得到的小状态算得大状态）(加和，取最大取最小）     
3. 初始化  Initialization (最极限的小状态）    
4. 答案 Answer（最大的状态是什么）    

如何想到利用DP：
1. 不能 sort, 元素之间的顺序不能打乱，只能利用原始顺序    
2. find the minimum/maximum result    
3. decide whether something is possible or not     
4. count all possible solutions( Count!! not list!!!)    
(如果是要求list， 那肯定是search， 因为DP 在处理小问题时只保留一个最优解， 所以不可能list 所有的解）         

DP 本质是 Memorize Search，不用重复计算已经获得的结果，将已经获得的结果记录下来 

Types of DP:
1. Matrix DP (矩阵） （Example： Triangle)     
2. Sequence／Two Sequence DP        
3. Inteval DP（给一个序列，并且给一个区间）         
4. Tree DP         
5. States Compressing DP

## Example:
### 1) Matrix DP:    
Triangle       
从上往下
void dfs(int x, int y, int sum){     
    if(x == n){
       answer = min(answer, sum);          
       return;
    }
}

为了优化可以进行 可行性剪枝和最优性剪枝
//  dfs 代表从当前点 x, y 到最底层的距离
int dfs(int x, int y){        
   if(x == n)       
       return 0;

   if(hash[x][y] != -1){     
       return hash[x][y];
    }
   hash[x][y] = min(dfs(x+1, y+1), dfs(x+1, y)) + tri[x][y];      
   return hash[x][y];    
}

dfs(0,0)是最后的

Unique Paths & Unique Paths II          
state： 从00 到ij有几条路
initialization： 初始化第一行和第一列    

Minimum Path Sum        

### 2) Sequence DP