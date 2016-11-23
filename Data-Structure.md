A way to organize data and provides some methods to support operation to data stream.

Linear Data Structure
* Queue
* Stack
* Hash

Tree Data Structure
* Heap
* Interval Tree

### Queue        
O(1) push O(1) pop O(1) top  always used for BFS      

### Stack      
O(1) push O(1) pop O(1) top

Largest Rectangle in Histogram
能够枚举实现O(n^2) 则一定不是DP （DP一般都是情况太多没办法枚举，DP过后才能达到O(n^2)的复杂度）
brutal force: 两层循环一个起点一个终点遍历一遍        

找到左边第一个比他大的或第一个比他小的 -> 用stack来实现      
找到左边第一个比他大的：
要push之前，先与stack里面的比较判断，if cur >= stack.peek()/ cur >= arr[stack.peek()], 就pop那么一直到循环停止，
那么栈顶的为左边第一个比他大的
找到左边第一个比他小的：
则利用cur <= (), 就pop()
                 
该种情况下，如果起点为1 那么就浪费了， 因为左边2 比他大，所以他一定没办法得到最大的结果，所以要进行优化  

**Mini Parser**
**Flatten Nested List Iterator**
### Hash    
When we want to find 一个value是否存在于一组数之间或者是否有两个数相等，用Hashtable

Insert o(1) Delete o(1) Find o(1)

What is the difference between HashTable, HashSet, HashMap?              
HashSet only has key, no value (inherited from hashMap)       
HashMap has key/value, uses hash table to implement Map interface. Permits null value and one null key.      
Map interface maps keys to values(instead of dictionary classes)       

HashTable is thread-safe! -> synchronization increases overhead      
HashMap has higher efficiency         

_联想到数据库：_
_no relation: key value  -> complexity o(1)_
_relation: B- tree   -> complexity o(logn) _
_因此 no relation 更快_ 

Hash function
key -> hash function (尽量随机， 减少冲突）-> map to a memory address
md5 % hashSize
APR func : magic number 33 ( 33 进制）

Solution to solve collision:
Open hashing:
using a linkedlist -> if collision, add node at the end
Close hashing:
if collision, store in the next empty space

Rehash:
一般情况下， 实际元素的个数与哈希表的大小是1/10的比例时，冲突可以接受，再大冲突就会很多，复杂度就不能保持在o(1)

LRU cache:
LinkedHashMap = DoublyLinkedList + hashMap
HashMap<Key, DoulyLinkedList> 
用hashMap<key, DoulyLinkednode>
linkedlist is used to keep track of order

Longest consecutive sequence

`如果想在Table/Set/Map 里维持放入的顺序， 用LinkedHashSet/LinkedHashMap            `          
`如果想维持lexicographic order, 用TreeMap/TreeSet   `                


### Heap
add o(logn)
remove o(logn)
min/max o(1)

use priority queue to implement, 
PriorityQueue <> queue = new PriorityQueue<>();
如果不implement comparator， 是从小到大排列， 因此poll时， 为最小值，

PriorityQueue <> queue = new PriorityQueue<>(Collections.reverseOrder());
此时为从大到小排列

Implementation: Dynamic Array
Binary tree

Find Median from Data Stream

Interval Tree:

