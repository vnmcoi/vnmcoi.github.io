## Phân tích bài toán

Điểm quan trọng của bài toán là chúng ta phải thu thập các số theo thứ tự tăng dần, bắt đầu từ $1$ đến $n$. Trong mỗi lượt, chúng ta duyệt mảng từ trái sang phải và thu thập được nhiều số nhất có thể.

Từ yêu cầu này, ta có thể đưa ra một nhận xét: **Nếu số $i+1$ xuất hiện trước số $i$ trong mảng, chúng ta bắt buộc phải bắt đầu một lượt mới để thu thập số $i+1$.**

Ngược lại, nếu số $i+1$ xuất hiện sau số $i$, chúng ta có thể thu thập cả hai số trong cùng một lượt.

Ví dụ, xét mảng:

```text
5
4 2 1 5 3
```

Ta có thể phân tích thứ tự xuất hiện của các số liên tiếp:

- Số $2$ xuất hiện trước số $1$, vì vậy sau khi thu thập được số $1$, chúng ta không thể tiếp tục thu thập số $2$ trong cùng lượt đó.
- Số $3$ xuất hiện sau số $2$, vì vậy hai số này có thể được thu thập trong cùng một lượt.
- Số $4$ xuất hiện trước số $3$, do đó cần bắt đầu một lượt mới để thu thập số $4$.
- Số $5$ xuất hiện sau số $4$, vì vậy chúng ta có thể thu thập cả hai số trong cùng một lượt.

Như vậy, số lượt cần thiết chính là số lần thứ tự xuất hiện của hai số liên tiếp bị đảo ngược, cộng thêm lượt đầu tiên để thu thập số $1$.

## Tối ưu bằng mảng vị trí

Để kiểm tra thứ tự xuất hiện của hai số liên tiếp, chúng ta cần biết vị trí của từng giá trị trong mảng.

Ta có thể sử dụng một mảng `p`, trong đó `p[x]` lưu vị trí xuất hiện của số $x$.

Khi đã có thông tin vị trí, việc kiểm tra hai số liên tiếp trở nên đơn giản. Với mỗi $i$ từ $2$ đến $n$, nếu:

$$
p[i-1] > p[i]
$$

thì số $i$ xuất hiện trước số $i-1$. Điều này đồng nghĩa với việc chúng ta cần thêm một lượt mới để tiếp tục thu thập các số theo thứ tự tăng dần.

Do đó, công thức tính đáp án là:

$$
\boxed{ans = 1 + \sum_{i=2}^{n} [p[i-1] > p[i]]}
$$

Trong đó, $[P]$ bằng $1$ nếu điều kiện $P$ đúng và bằng $0$ nếu điều kiện đó sai.

## Độ phức tạp

- Thời gian: $\mathcal{O}(n)$. Chúng ta duyệt mảng một lần để lưu vị trí các phần tử và duyệt thêm một lần để tính số lượt cần thiết.
- Bộ nhớ: $\mathcal{O}(n)$ để lưu vị trí xuất hiện của từng số.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int mxN = 2e5 + 5;

int N;
int p[mxN];

void solve(void)
{
    cin >> N;
    for (int i = 1; i <= N; ++i)
    {
        int x;
        cin >> x;
        p[x] = i;
    }
    int ans = 1;
    for (int i = 2; i <= N; ++i)
    {
        if (p[i - 1] > p[i])
        {
            ++ans;
        }
    }
    cout << ans;
}

int main(void)
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    solve();
    return 0;
}
```
