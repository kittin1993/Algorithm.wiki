## Introduction
利用已知的小规模的／子问题的结果 求得最后的问题的结果。       

每一步都要是最优解
最最一开始的最优解就是初始化～～

4 elements：
1. 状态 state
2. 方程 function  （状态之间的联系 ： 怎么通过已经得到的小状态算得大状态）
3. 初始化  Initialization (最极限的小状态）
4. 答案 Answer（最大的状态是什么）


## Example:
### Triangle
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