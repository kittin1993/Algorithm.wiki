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

Longest Increasing Subsequence      
i. O(n^2)
state: f[i] 前i个数字中， 以第i个数结尾的最长的increasing subsequence的长度
function: f[i] = max{f[i], f[j]+1 , j < i && num[j] < num[i]}
initializaiton: f[0... n-1] = 1;
answer: max{f[0...n-1]}
ii.O(nlogn)
state: f[i] 长度为i的最大的数最小是多少
function： 找到第一个大于nums[i] 得数，然后更新成i
initilization: f[0...n-1] = Integer.MAX_VALUE (长度最长为n)
answer: 最后一个不为Integer.MAX_VALUE 的数

Jump Game:
State: f[i] 表示能否跳到第i个位置
Function： f[j] == true  并且 j能跳到i
initialization: f[0] = true, other are false
answer: f[n-1]

但DP time complexity is O(n^2) 超过了要求
可以用O(n) 解决

Jump Game II:
State: f[i] 表示前i个数，到第i个数的最小的jump是多少
function：min{f[j]} + 1
initialization: f[0] = 0
answer: f[n-1]

Word Break:
DP -> Time Complexity O(n^2)
Time Complexity can be improved 

Combination Sum IV:
Climbing Stairs:

### 3) Two sequence Dp
建立一个二维数组，对[i][0]以及[0][i]进行初始化

Edit Distance
Distinct Subsequences
Interleaving String

### 4) Tree Dp
Unique Binary Search Trees & II

### Largest Divisible Subset
Find set not consecutive set -> 因此不一定是紧跟前面的          
因此如果此时用DP要找前面所有最大的，因此还需要把前面再遍历一遍，此时complexity则变成了o(n^2)

很多题都是这样，如果只是找set，要不就是再遍历一遍，要不就是可能一个数组来记录DP的结果是不够的（e.g up and down 两个数组）

### Backpack 