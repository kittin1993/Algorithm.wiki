Problems to solve: 

Given an array arr[], size is n
1. get the sum of first i elements
2. update the value arr[i] = x

time complexity as o(logn) (Both update and sum)
space complexiy is o(n)
time takes to construct the BIT is o(nlogn)

compared with segment tree, BIT can save space since for segment tree the worst case will use o(n) space

Implement BIT:
BItree[] is n+1 elements ( one more than original array)
parent[i] = i - (i & -i)   其实就是flip最右边的1(right most set bit)，将其变成0 ( i & -i后，最右边的1左边都变成了0）

child    parent
2(10) -> 0(00)
8(1000) -> 0(0000)
11(1011) -> 10(1010)

### Construct BItree:             
1. initialize all elements in BItree to 0              
2 index traverse from 0 to n                
  a)  get the i = index + 1, BItree[i] += arr[index]
  b)  when i <= n 
      i = next(i)        // next(i) = i + (i & -i)              
      BItree[i] += arr[index]             

### Get Sum:
BItree 每一个node都是部分element 的和， construct 之后， 
getSum(0, index)           
1. start from i = index+1, sum+=BItree[i]             
2. when i >= 0              
   i = parent(i)           
   sum += BItree[i]                   


update(index, value)  -> update 所有会被影响的node          
1. i = index + 1, BIT                 

 
