如果想让复杂度从O(n) -> O(logn), 需要想到是不是需要每次去掉一半。

一开始复杂度是O(n) 如果想要improve 算法，继续往下想就是O(logn), 然后就是切一半, 保留一定有解的一半，因此要判断哪一半有解。      
For example:
Find a peek:
find mid 看左边右边哪边有解，然后扔掉另一边

## 在Binary Tree上求什么，要想到用divide & conquer，求左子树，求右子数然后再求整体!
## 对Binary Search Tree进行inorder遍历， 就可以得到排序后的结果


### BST traversal:
前序中序后序 Recursion/non Recursion 两种方法都要掌握
http://noalgo.info/832.html

### BST reconstruction:
preorder/inorder/postorder reconstruction (list -> BST; array -> BST)都要掌握

Convert Sorted List to Binary Search Tree (inorder reconstruction)      
Construct Binary Tree from Inorder and Postorder Traversal
Construct Binary Tree from Preorder and Inorder Traversal

***

DFS:

BFS:         
Typical BFS question:
Binary Tree Level Order Traversal (BFS template!!!! Must know!)
Binary Tree Zigzag Level Order Traversal (Collections.reverse() to reverse a list)


### Validate Binary Search Tree
Solution 1:
using inorder traversal ->     
后面那个一定要大于前面那个，如果小于等于 return false

Solution 2:
Divide and Conquer ->      
左边是否valid， 右边是否valid， 左边最大的是否小于root， 右边最小的是否大于root      
class ResultType{     
    int min, max;      
    boolean isBST;       
}

### Search a range in BST
given a range x->y, print all nodes in this range     
search the node which equals to x, then use inorder traversal until node equals to y.

### Binary Search Tree Iterator
其实就是从小到大输出，用inorder traversal 解决从小到大输出问题

### Count Complete Tree Nodes    
因为是complete tree，只有最后一行个数左右可能不同，所以只要算一半就行
判断右边有没有leaves，如果没有，那么右边node数是固定的，少一level，结果为1<<h-1 + countNodes(root.left)
如果有，那么左边数是固定的，最后一行都是满的，结果为1<<h + countNodes(root.right)


考点：
insert/delete a node

Delete node ->      
可以改值，也可以进行指针操作    
建立一个dummy node 使 dummyNode.left = root, 使root变成普通的node 不需要再take care cornor cases      

将binary tree输出成一个序列，BFS更加节省空间，preorder更占用空间