### Design Twitter:
follow/ unfollow -> check (followeeId != followerId)

final result -> while loop result < 10 not result <= 10

Hash table; Hash Set; PriorityQueue

### H-Index:
my solution: O(nlogn)
Using hash table: O(n)

### Longest substring without repeating characters:
using hash table O(n) -> exceed time limit
Using a boolean table, set true/false to character. what is the complexity?

### K-Sum:
DP: (return the number, not list all combination)
http://www.cnblogs.com/yuzhangcmu/p/4279676.html
General solution:
Sort it first(Arrays.sort())

2-Sum:
HashSet to remove duplication
当题目要求no duplicate的时候，要想到可以用Hash Set 因为Set 不允许有duplication存在
4-Sum:
//complexity is O(n^3)
find two numbers and use 2-sum to get the left two.
