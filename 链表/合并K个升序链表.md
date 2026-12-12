## 合并 K 个升序链表

### 问题

给你一个链表数组，每个链表都已经按升序排列。

请你将所有链表合并到一个升序链表中，返回合并后的链表。

提示：

- `k == lists.length`
- $0\leq$ `k` $\leq 10^4$
- `0 <= lists[i].length <= 500`
- $-10^4\leq$ `lists[i][j]` $\leq 10^4$
- `lists[i]` 按 **升序** 排列
- `lists[i].length` 的总和不超过 $10^4$

### 思路一（分治）

设单条链表的长度为 $n$，在合并两个有序链表问题的基础上逐步合并链表，共需要合并 $k - 1$ 次，时间复杂度为 $O(k^2 n)$

使用分治法优化合并过程：

- 在 $k$ 个链表的集合中，相邻链表两两配对并合并，合并后 $k$ 个链表被合并成了 $k / 2$ 个链表，单条链表长度为 $2\cdot n$
- 同样对大小为 $k/2$ 链表集合两两合并，得到 $k/4$ 个链表，单条链表长度为 $4\cdot n$；重复这一过程，直到得到了最终的有序链表。

<img src="images/LC-23.assets/image1.png" style="zoom: 80%;" />

#### 时空复杂度

时间复杂度 $O(kn \times \log k)$

空间复杂度 $O(\log k)$​

#### 代码

```C++
class Solution {
public:
    ListNode* mergeTwoLists(ListNode *a, ListNode *b) {
        if ((!a) || (!b)) return a ? a : b;
        ListNode head, *tail = &head, *aPtr = a, *bPtr = b;
        while (aPtr && bPtr) {
            if (aPtr->val < bPtr->val) {
                tail->next = aPtr; aPtr = aPtr->next;
            } else {
                tail->next = bPtr; bPtr = bPtr->next;
            }
            tail = tail->next;
        }
        tail->next = (aPtr ? aPtr : bPtr);
        return head.next;
    }

    ListNode* merge(vector <ListNode*> &lists, int l, int r) {
        if (l == r) return lists[l];
        if (l > r) return nullptr;
        int mid = (l + r) >> 1;
        return mergeTwoLists(merge(lists, l, mid), merge(lists, mid + 1, r));
    }

    ListNode* mergeKLists(vector<ListNode*>& lists) {
        return merge(lists, 0, lists.size() - 1);
    }
};
```

### 思路二（堆）

维护 $k$ 个指针，每个指针初始指向 $k$ 个链表的头部：

- 对于当前所有 $k$ 个指针的最小值，一定是合并后链表的下一个元素。因为每个链表都是有序的，所以最小值指针向后移动一步
- 重复上述过程直到不重不漏地合并完所有链表

朴素算法每次寻找最小值指针的时间复杂度为 $O(k)$，总体时间复杂度为 $O(k^2 n)$。使用最小堆可以在 $O(\log k)$ 的时间内动态求出 $k$ 个数的最小值。

#### 时空复杂度

时间复杂度 $O(k n \times \log k)$

空间复杂度 $O(k)$​

#### 代码

```C++
class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        auto cmp = [](ListNode* x, ListNode *y) {
            return x->val > y->val;
        };

        priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq;
        int n = lists.size();
        for(int i = 0; i < n; i++) {
            if(lists[i] != nullptr)
                pq.push(lists[i]);
        }

        ListNode *head = new ListNode();
        ListNode *now = head;
        
        while(!pq.empty()) {
            auto cur = pq.top();
            pq.pop();
            if(cur->next != nullptr) {
                pq.push(cur->next);
            }
            now->next = new ListNode(cur->val);
            now = now->next;
        }
        head = head->next;
        return head;
    }
};
```

