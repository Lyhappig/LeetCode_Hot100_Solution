## 环形链表 II

### 问题

给定一个链表的头节点  `head` ，返回链表开始入环的第一个节点。 如果链表无环，则返回 `null`。

如果链表中有某个节点，可以通过连续跟踪 `next` 指针再次到达，则链表中存在环。 为了表示给定链表中的环，评测系统内部使用整数 `pos` 来表示链表尾连接到链表中的位置（**索引从 0 开始**）。如果 `pos` 是 `-1`，则在该链表中没有环。**注意：`pos` 不作为参数进行传递**，仅仅是为了标识链表的实际情况。

**不允许修改** 链表。

**注意：**

<img src="images/LC-142.assets/circularlinkedlist.png" alt="img" style="zoom:80%;" />

提示：

- 链表中节点的数目范围在范围 $[0,10^4]$ 内
- $-10^5 \leq$ `Node.val` $\leq 10^5$
- `pos` 的值为 `-1` 或者链表中的一个有效索引

### 思路一（哈希表）

使用哈希表记录节点是否已经访问，第一次访问到哈希表中已存在的节点时，代表绕着环走了一圈并再次回到起点。

#### 时空复杂度

时间复杂度 $O(n)$

空间复杂度 $O(n)$​

#### 代码

```C++
class Solution {
public:
    ListNode *detectCycle(ListNode *head) {
        unordered_map<ListNode*, bool> mp;
        while (head != nullptr) {
            if (mp.count(head)) {
                return head;
            }
            mp[head] = true;
            head = head->next;
        }
        return nullptr;
    }
};
```

### 思路二（双指针）

龟兔赛跑算法又称 Floyd 判环法，其核心思想是：设置两个指针初始均指向链表的头部，每次移动时，快指针向前走 $2$ 步，慢指针向前走 $1$ 步。重复移动过程，当两个指针**第一次相会**时，代表链表存在环；若无环，快指针必定先到达链表结尾。

<img src="images/LC-142.assets/学习笔记-XCPC-算法-线性算法-双指针-pic2.png" style="zoom:67%;" />

如上图所示，设链表头节点到环的起点 $S$ 为 $x$，从 $S$ 开始走 $y$ 步到达快慢指针相会点 $T$ ，从 $T$ 开始走 $z$ 步到达 $S$，即环的长度 $n = y + z$。

#### 当 $x=0$ 时

若 $x=0$，两指针的起点即为环的起点 $S$，两指针第一次相会点 $T=S$。

**证明**：环上的位置用相对于起点的偏移描述，慢指针每次走 1 步，偏移为 $t \bmod{n}$，快指针每次走 2 步，偏移为 $2 \cdot t \bmod{n}$，相会等价于偏移相同，即 $t \equiv 2t \pmod n \iff t \equiv 0 \pmod n$，因此第一次相会点即为环的起点。

#### 当 $x > 0$ 时

快慢指针第一次相会时，慢指针的位置距离环的起点为 $y(0 \leq y < n)$，快指针绕着环已经走了 $y + k \cdot n(k > 0)$ 步。从链表头节点算起，慢指针走过的距离为 $s_1 = x + y$，快指针走过的距离为 $s_2 = x + k \cdot n + y$，又因为快指针速度是慢指针的两倍，则 $s_2 = 2 \times s_1$，即：
$$
2(x + y) = x + k \cdot n + y \\
x + y = k \cdot n
$$
又因为 $y + z = n$，则：
$$
x = (k - 1) \cdot n + z
$$
以 $S$ 为原点给环上每个节点标一个偏移量，偏移只在模 $n$ 下有意义。设 $p_1$ 从链表头节点出发，$p_2$ 从相会点 $T$ 出发，每次各走一步，走 $t$ 步后：

- $p_1$ 的前 $x$ 步都在环外，$t<x$ 时它不在环上；$t \geq x$ 时已在环内，环上偏移为 $(t-x) \bmod{n}$

- $p_2$ 自始自终都在环上，走 $t$ 步后的偏移为 $(y+t) \bmod{n}$

取 $t = x$，并带入 $x = (k - 1) \cdot n + z$，得：
$$
\begin{cases}
p_1:\  (x-x)\bmod n = 0 \\[4pt]
p_2:\  (y+x)\bmod n = \left(y+(k-1)n+z\right)\bmod n = (y+z)\bmod n = 0
\end{cases}
$$
两者偏移同为 0，即同时停在环的起点 $S$。而 $t<x$ 的每一步，$p_1$ 都还在环外的链尾上，不可能与任何环节点重合，所以 $t=x$ 就是两个指针第一次相遇的时刻，相遇点就是环的起点。

综上，再设置一个指针从相遇点开始走，一个指针从链表头节点开始走，二者均一次走 $1$ 步。当两个指针再次相遇时，相遇点就是环的起点。

#### 时空复杂度

时间复杂度 $O(n)$

空间复杂度 $O(1)$

#### 代码

```C++
class Solution {
public:
    ListNode *detectCycle(ListNode *head) {
        if (!head) return nullptr;
        ListNode *l = head, *r = head;
        bool hasCycle = false;
        while (r->next != nullptr && r->next->next != nullptr) {
            l = l->next;
            r = r->next->next;
            if (l == r) {
                hasCycle = true;
                break;
            }
        }
        if (!hasCycle) {
            return nullptr;
        }
        r = head;
        while (l != r) {
            l = l->next;
            r = r->next;
        }
        return l;
    }
};
```

