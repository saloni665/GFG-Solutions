## 01. Search in Linked List

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-in-linked-list-1664434326/1)

### Problem Description

**Task:** Given the head of a singly linked list and an integer key, check if the key is present in the linked list or not.Example:Input: key = 3, Output: true Explanation: 3 is present in Linked List.Input: key = 4, Output: falseExplanation: 4 is not present in Linked List.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-08 23:57:19
- **Status:** Correct
- **Marks:** 1

```python
'''Structure of Linked List Node
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
'''

class Solution:
    def searchKey(self, head, key):
        # Code here
        
        curr = head
        
        while curr is not None:
            if curr.data == key:
                return True
            
            curr = curr.next
        return False
```

*Generated on: 08/12/2026, 23:57:50*