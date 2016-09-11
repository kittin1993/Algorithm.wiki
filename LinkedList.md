### Remove Duplica### tes from Sorted List II:
所有重复的节点都要去掉！！
trick: 在所给的list前面加一个node， 题目被简化
（head也可能被删除）

### Intersection of Two Linked Lists:
一个节点先遍历A再遍历B， 另一个节点先便利B再便利A， 两个节点碰到一起则为所求节点

### Insertion Sort List:
(Insertion Sort)
在最前面加一个dummy node

** 如果要对head进行操作，移动或者删除，考虑最前面加一个dummy节点（不然没办法对head进行操作）

### Sort List:
(Merge Sort)


### LinkedList find Middle (Using tortoise and hare algorithm):

private ListNode findMiddle(ListNode head) {
        ListNode slow = head, fast = head.next;
        while (fast != null && fast.next != null) {
            fast = fast.next.next;
            slow = slow.next;
        }
        return slow;
    }  

当题目要求in place 的时候，不要束缚于只对原List进行操作， 可以建立一个dummy的head然后重新建立list