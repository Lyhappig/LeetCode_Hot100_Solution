## 搜索二维矩阵II

### 问题

编写一个高效的算法来搜索 $m \times n$ 矩阵 `matrix` 中的一个目标值 `target` 。该矩阵具有以下特性：

- 每行的元素从左到右升序排列。
- 每列的元素从上到下升序排列。

提示：

- `m == matrix.length`
- `n == matrix[i].length`
- `1 <= n, m <= 300`
- $-10^9 \leq$ `matrix[i][j]` $\leq 10^9$
- 每行的所有元素从左到右升序排列
- 每列的所有元素从上到下升序排列
- $-10^9 \leq$ `target` $\leq 10^9$

图示：

<img src="assets/LC240-searchgrid2.jpg" alt="img" style="zoom:67%;" />

### 思路一（二分查找）

遍历所有的行，每行都是单调递增的序列，对每行进行二分查找。

#### 时空复杂度

时间复杂度 $O(n \times \log m)$

空间复杂度 $O(1)$​

#### 代码

```c++
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int n = matrix.size(), m = matrix[0].size();
        for (int i = 0; i < n; i++) {
            int l = 0, r = m - 1;
            while (l < r) {
                int mid = (l + r) >> 1;
                if (matrix[i][mid] < target) l = mid + 1;
                else r = mid;
            }
            if (matrix[i][l] == target) return true;
        }
        return false;
    }
};
```

### 思路二（分治）

可以观察到矩阵左上角为最小值，右下角为最大值。考虑对一个子矩阵寻找目标值，若目标值**大于等于子矩阵最小值**且**小于等于子矩阵最大值**，则需要在该矩阵中搜索。

将矩阵划分为**四等份子矩阵**，采用同样的方式递归划分子矩阵，判断 target 是否在每个子矩阵中。

**时间复杂度证明**

对每一行定义**阶梯函数**，约定不存在时 $c_i = -1$：
$$
c_i = \max\{j \mid \text{mat}[i][j] \le \text{target}\}
$$
由列的升序性，序列 $c$ 单调不增：
$$
c_0 \ge c_1 \ge \cdots \ge c_{n-1}
$$
阶梯线 $c$ 就是 "$\leq \text{target}$ 的区域 " 和 "$> \text{target}$ 的区域 " 之间的分界线，长度不超过 $n+m$。

**引理**：子矩阵 $S = [x_1,x_2]\times[y_1,y_2]$ 未被剪枝，当且仅当 $y_1 \le c_{x_1} \mathbin{\texttt{\&\&}} y_2 > c_{x_2}$

**证明**：剪枝条件是 $\text{mat}[x_1][y_1]\le\text{target}$ 且 $\text{mat}[x_2][y_2]\ge\text{target}$。

- 前者：由于第 $x_1$ 行升序、$c_{x_1}$ 是最后一个 $\leq \text{target}$ 的下标，$\text{mat}[x_1][y_1]\le\text{target} \iff y_1 \le c_{x_1}$
- 后者：同理 $\text{mat}[x_2][y_2]\le\text{target} \iff y_2 \le c_{x_2}$，取反得 $\text{mat}[x_2][y_2] > \text{target} \iff y_2 > c_{x_2}$

直观地说：**一个子矩阵需要递归搜索，当且仅当阶梯线在它的行区间上 "穿过" 了它的列区间**。即最坏情况是阶梯线斜穿矩阵，如下图所示：

<img src="assets/LC240-dc-levels.png" alt="img" style="zoom: 33%;" />

#### 时空复杂度

时间复杂度 $O(n + m)$

空间复杂度 $O(\log n + \log m)$​

#### 代码

```c++
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int n = matrix.size(), m = matrix[0].size();
        function<bool(int, int, int, int)> dfs = [&](int x1, int y1, int x2, int y2) -> bool {
            if (x1 > x2 || y1 > y2) return false;
            if (x1 == x2 && y1 == y2) {
                return matrix[x1][y1] == target;
            }
            if (target < matrix[x1][y1] || target > matrix[x2][y2]) return false;
            int midX = (x1 + x2) >> 1;
            int midY = (y1 + y2) >> 1;
            return dfs(x1, y1, midX, midY) || dfs(x1, midY + 1, midX, y2) ||    
                    dfs(midX + 1, y1, x2, midY) || dfs(midX + 1, midY + 1, x2, y2);
        };
        return dfs(0, 0, n - 1, m - 1);
    }
};
```

### 思路三（思维）

有序数组里二分，每次比较把候选区间**砍掉一半**，所以时间复杂度为 $O(\log)$。同样的方法二维矩阵做不到，因为矩阵的单调性只提供 "行内" 和 "列内" 两种信息，**能剔除的解空间最多是 "一整行" 或 "一整列"**—— 不可能剔除 "矩阵一半的行" 或 "矩阵一半的列"。

考虑在 $(i,j)$ 和目标值比较​，由行、列都升序：

- 若 $\text{mat}[i][j] < \text{target}$，则它**左边**和**上边**的所有元素都 $< \text{target}$；
- 若 $\text{mat}[i][j] > \text{target}$，则它**右边**和**下边**的所有元素都 $> \text{target}$。

从矩阵左下角或右上角的位置出发，一次比较可以排除一整行/一整列，排除后的矩阵同样满足原有矩阵的行/列单调性，同时没有漏掉任何可能的解。

从另一个视角来看，将矩阵逆时针旋转 45° ，并将其转化为图形式，其类似于**二叉搜索树**，即对于每个元素，其左分支元素更小、右分支元素更大。因此，通过从 “根节点” 开始搜索，遇到比 `target` 大的元素就向左，反之向右，即可找到目标值。

<img src="assets/LC240-Picture1.png" alt="Picture1.png" style="zoom:50%;" />

在从右上角逐步移动指针的过程中，逐个比较的最坏时间复杂度为 $O(n + m)$。如下图所示，每一步只能排除**一格宽**的一条线，所以只能贴着阶梯线逐个比较：

<img src="assets/LC240-zpath.png" alt="img" style="zoom: 33%;" />

#### 时空复杂度

时间复杂度 $O(n + m)$

空间复杂度 $O(1)$

#### 代码

```c++
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int n = matrix.size(), m = matrix[0].size();
        int i = 0, j = m - 1;
        while (i >= 0 && i < n && j >= 0 && j < m) {
            if (matrix[i][j] == target)
                return true;
            else if (matrix[i][j] < target) {
                i++;
            } else {
                j--;
            }
        }
        return false;
    }
};
```
