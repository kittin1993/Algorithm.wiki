### Comparison Sort: (No better than o(nlogn))
Insertion Sort:        
best case: O(n)
worst case: O(n^2)

Merge Sort:        
Worst case: O(nlogn)
缺点：需要额外的空间
优点：稳定 -> 原数组相等的数能保证排序后的顺序与原数组相同

Quick Sort:       
O(n)
优点：不需要额外的空间, 因此更快
缺点：不稳定 -> 原数组相等的数不能保证排序后的顺序与原数组相同    

Counting Sort:      
http://www.geeksforgeeks.org/counting-sort/

### Not Comparison Sort:
Bucket Sort:
Complexity: o(n)                   
****Top K Frequent Elements ****
using frequent as index for bucket array