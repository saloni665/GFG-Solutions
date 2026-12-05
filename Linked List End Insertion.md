## 01. Linked List End Insertion

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/linked-list-insertion-1587115620/1)

### Problem Description

**Task:** You are given the head of a Singly Linked List and a value x, insert that value x at the end of the LinkedList and return the head of the modified Linked List.Examples :Input: x = 6, Output: 1 - > 2 - > 3 - > 4 - > 5 - > 6

#### Examples

##### Example 1

- **Explanation:** We can see that 6 is inserted at the end of the linkedlist.

##### Example 2

- **Input:**
```text
x = 1, Output: 4 - > 5 - > 1Explanation: We can see that 1 is inserted at the end of the linked list.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 23:04:09
- **Status:** Correct
- **Marks:** 1

```python
'''    
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
'''

class Solution:
    def insertAtEnd(self, head, x):
        #code here
        new_node = Node(x)
        
        if head is None:
            return new_node
            
        current = head
        
        while current.next is not None:
            current = current.next
            
        current.next = new_node
        
        return head
```

*Generated on: 05/12/2026, 23:04:42*