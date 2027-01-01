## 前K个高频元素

### 问题

给你一个整数数组 `nums` 和一个整数 `k` ，请你返回其中出现频率前 `k` 高的元素。你可以按 **任意顺序** 返回答案。

提示：

- $1\leq$ `nums.length` $\leq 10^5$
- `k` 的取值范围是 `[1, 数组中不相同的元素的个数]`
- 题目数据保证答案唯一，换句话说，数组中前 `k` 个高频元素的集合是唯一的

### 思路一（堆）

遍历数组，使用哈希表记录每种数字的出现次数，问题转化为：找出哈希表中出现次数前 $k$ 大的键。

建立一个小顶堆，保存键值对 `(数字, 出现次数)`，遍历哈希表，设当前元素为 $(x,y)$：

- 如果堆的元素个数小于 $k$，则直接插入堆中；
- 如果堆的元素个数等于 $k$，则检查堆顶与当前元素出现次数的大小：如果堆顶的出现次数不小于 $y$，说明已经有 $k$ 个数字的出现次数不小于 $y$，故舍弃当前元素；否则弹出堆顶，并将当前元素插入堆中。

最后堆中保存了前 $k$ 个高频数字及出现次数。

#### 时空复杂度

时间复杂度 $O(n \log n)$

空间复杂度 $O(n)$

#### 代码

```C++
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> mp;
        for (auto x: nums) {
            mp[x]++;
        }
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> q;
        for (auto &p: mp) {
            if (q.size() == k) {
                if (q.top().first < p.second) {
                    q.pop();
                    q.push({p.second, p.first});
                } 
            } else {
                q.push({p.second, p.first});
            }
        }
        vector<int> ans;
        while (!q.empty()) {
            ans.push_back(q.top().second);
            q.pop();
        }
        return ans;
    }
};
```

### 思路二（快速排序）

在使用哈希表去重计数后，问题变成了求「数组中的前 $k$ 个最大元素」，类似于「数组中的第 $k$ 个最大元素」，使用三向切分的快速选择算法：以随机选择基准数的**出现次数 $x$** 把目标区间划分为「出现次数大于 $x$、出现次数等于 $x$、出现次数小于 $x$」的三段区间，当目标下标 $k-1$ 落在相等段时结束，否则进入左半段或者右半段处理。 终止时下标 $0\sim k-1$ 上的元素恰好就是出现次数前 $k$ 大的元素集合。

#### 时空复杂度

时间复杂度 $O(n \log n)$

空间复杂度 $O(n)$

#### 代码

```c++
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> mp;
        for (auto x : nums) mp[x]++;
        // (出现次数, 元素值)
        vector<pair<int, int>> v;
        for (auto &p : mp) {
            v.push_back({p.second, p.first});
        }
        // 三向切分的快速选择：让下标 k-1 落在「出现次数相等」的那一段里
        int l = 0, r = (int)v.size() - 1, kth = k - 1;
        while (true) {
            int pos = rand() % (r - l + 1) + l;
            swap(v[l], v[pos]);
            pair<int, int> pivot = v[l];
            int i = l, j = r, p = l + 1;
            while (p <= j) {
                if (v[p].first > pivot.first) {        // 次数更大，归左段
                    swap(v[p], v[i]);
                    i++;
                    p++;
                } else if (v[p].first < pivot.first) {  // 次数更小，归右段
                    swap(v[p], v[j]);
                    j--;
                } else {                               // 次数相等，留在中段
                    p++;
                }
            }
            if (kth < i) {
                r = i - 1;
            } else if (kth > j) {
                l = j + 1;
            } else {
                break;
            }
        }
        vector<int> ans;
        for (int i = 0; i < k; i++) {
            ans.push_back(v[i].second);
        }
        return ans;
    }
};
```

