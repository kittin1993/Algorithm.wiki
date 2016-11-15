### Forward and Backward problem
从前往后扫一遍数组， 再从后往前扫一遍数组

Product of Array Except Self:
Improved Algorithm -> http://blog.csdn.net/wzy_1988/article/details/46916179

Best Time to Buy and Sell Stock III：         
找到一个切点，找他前面最大的profit， 找他后面最大的profit， 两者相加就是最大值
从前面往后traverse一遍， 找第i个点前面最大的profit
从后面往前traverse一遍， 找第i个点后面最大的profit

maximum subarray difference(lintcode):

### Majority Element I/II/III:

Using Boyer-Moore Vote Algorithm ->
The Boyer-Moore Vote Algorithm solves the majority vote problem in linear time O(n) and logarithmic space O(log n)

https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_majority_vote_algorithm
实际上是一个抵消的思想， 如果一样就留着，如果不一样就消除

III:      
using hashmap to store (k-1) candidates


### Combination Sum I/II/III
DFS(Depth first Search)
Recursion  --->> Very Important
Sum 减去第一个数，剩下的 n-1个数是否能凑到 sum - num[1]...

Sort Array can help to remove duplicates

### Search for a Range
Binary Search: Average Complexity (O(logn))
当题目出现复杂度要求为(O(logn)) 而且要search 什么东西时，想到为BS

mid = left + (right - left)/2

Two pointers:
当要求一个范围，可以想到two pointers
Example:
Minimum Size Subarray Sum;
Container With Most Water;

### Rotate Array:
k may be larger than array's length, so k = k % nums.length

### Maximum Subarray:
sum[i] = a[1] + a[2] + a[3] + ......+ a[i]
sum[i.....j] = sum[j] - sum[i-1]

calculate the sum array, it because the maximum value of sum[j] - sum[i]
like buy stock and sell

### Kth Smallest Element in a Sorted Matrix(Matrix binary search)
### Find the Duplicate Number
find the duplicate number & kth smaller element in a sorted matrix belongs to the same type of problem
两道题都是利用binary search，找到mid之后遍历得到比mid小的个数，根据个数决定是 low = mid + 1 or high = mid


### Trapping rain water
从左边扫一遍， 右边扫一遍 找左边最大和右边最大，只要两边都比current大， 就可以trap水

Questions:
Next Permutation
