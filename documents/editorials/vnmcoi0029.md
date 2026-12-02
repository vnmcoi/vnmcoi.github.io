## Ý tưởng

Đây là bài toán mở rộng của bài toán **Collecting Numbers** mà chúng ta đã giải trước đó. Điểm khác biệt của bài toán này là ngoài việc tính số lượt cần thiết để thu thập các số theo thứ tự tăng dần, chúng ta còn phải thực hiện thêm $m$ truy vấn, mỗi truy vấn yêu cầu hoán đổi hai phần tử trong mảng và cập nhật lại kết quả sau khi hoán đổi.

Đầu tiên, hãy nhắc lại nhận xét quan trọng của bài toán ban đầu.

Gọi $p[x]$ là vị trí xuất hiện của số $x$ trong mảng. Để thu thập các số theo thứ tự tăng dần, nếu số $x+1$ nằm trước số $x$, chúng ta bắt buộc phải bắt đầu một lượt mới để thu thập số $x+1$.

Do đó, số lượt cần thiết được tính bằng công thức:

$$
ans = 1 + \sum_{i=2}^{n} [p[i-1] > p[i]]
$$

Trong đó, $[P]$ có giá trị bằng $1$ nếu điều kiện $P$ đúng và bằng $0$ nếu điều kiện đó sai.

Với cách làm của bài toán ban đầu, mỗi khi có một truy vấn hoán đổi hai phần tử, chúng ta có thể tính lại toàn bộ đáp án bằng cách duyệt qua $n-1$ cặp số liên tiếp.

Tuy nhiên, nếu áp dụng trực tiếp cách này cho bài toán hiện tại, chúng ta cần thực hiện lại quá trình tính toán sau mỗi truy vấn.

**Độ phức tạp:**

- Thời gian: $\mathcal{O}(n \times m)$.
- Bộ nhớ: $\mathcal{O}(n)$.

Với $n,m \leq 2 \cdot 10^5$, độ phức tạp này không thể đáp ứng được giới hạn thời gian. Vì vậy, chúng ta cần tìm cách cập nhật đáp án mà không phải duyệt lại toàn bộ mảng sau mỗi lần hoán đổi.

## Tối ưu bằng cách cập nhật cục bộ

Quan sát công thức tính đáp án:

$$
ans = 1 + \sum_{i=2}^{n} [p[i-1] > p[i]]
$$

Ta nhận thấy đáp án không phụ thuộc trực tiếp vào thứ tự của tất cả các phần tử trong mảng, mà chỉ phụ thuộc vào mối quan hệ vị trí giữa từng cặp số có giá trị liên tiếp:

$$
(1,2), (2,3), (3,4), \ldots, (n-1,n)
$$

Điều này dẫn đến một nhận xét quan trọng: **Khi hoán đổi hai phần tử, chúng ta không cần kiểm tra lại tất cả các cặp số, mà chỉ cần cập nhật những cặp có liên quan đến hai phần tử được hoán đổi.**

Cụ thể, giả sử truy vấn yêu cầu hoán đổi hai phần tử tại vị trí $a$ và $b$. Gọi:

- $x = v[a]$: giá trị ban đầu tại vị trí $a$.
- $y = v[b]$: giá trị ban đầu tại vị trí $b$.

Sau khi hoán đổi, chỉ có vị trí xuất hiện của hai số $x$ và $y$ thay đổi. Vì vậy, những cặp số không chứa $x$ hoặc $y$ sẽ không bị ảnh hưởng đến kết quả.

Mỗi số $x$ chỉ xuất hiện trong tối đa hai cặp số liên tiếp:

- Cặp $(x-1,x)$.
- Cặp $(x,x+1)$.

Tương tự, số $y$ cũng chỉ xuất hiện trong hai cặp:

- Cặp $(y-1,y)$.
- Cặp $(y,y+1)$.

Như vậy, sau mỗi truy vấn, chúng ta chỉ cần xem xét tối đa bốn cặp số thay vì phải duyệt qua toàn bộ mảng.

## Xử lý trường hợp hai cặp bị trùng nhau

Có một trường hợp đặc biệt cần lưu ý: hai số được hoán đổi có thể có giá trị liền kề nhau.

Ví dụ, nếu $x=3$ và $y=4$, các cặp cần kiểm tra là:

- Liên quan đến số $3$: $(2,3)$ và $(3,4)$.
- Liên quan đến số $4$: $(3,4)$ và $(4,5)$.

Như vậy, cặp $(3,4)$ xuất hiện ở cả hai nhóm.

Nếu chúng ta kiểm tra và cập nhật cặp này hai lần, đáp án sẽ bị sai do đóng góp của cùng một cặp bị trừ hoặc cộng nhiều lần.

Để tránh điều đó, khi kiểm tra các cặp liên quan đến $y$, chúng ta cần bỏ qua cặp chứa số $x$. Cụ thể:

- Khi kiểm tra $(y-1,y)$, chỉ thực hiện nếu $y-1 \neq x$.
- Khi kiểm tra $(y,y+1)$, chỉ thực hiện nếu $y+1 \neq x$.

Nhờ điều kiện này, mỗi cặp bị ảnh hưởng chỉ được cập nhật đúng một lần, kể cả khi hai số được hoán đổi là hai số liên tiếp.

Ngoài ra, với các cặp nằm ngoài phạm vi hợp lệ, chúng ta cần bỏ qua việc kiểm tra. Ví dụ, không tồn tại cặp $(0,1)$ hoặc $(n,n+1)$, vì vậy cần xử lý riêng các giá trị ở biên để tránh truy cập ngoài mảng.

## Độ phức tạp

- Thời gian: $\mathcal{O}(n+m)$.
- Bộ nhớ: $\mathcal{O}(n)$.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int mxN = 2e5 + 5;

int N, Q;
int v[mxN];
int p[mxN];

void solve(void)
{
    cin >> N >> Q;
    for (int i = 1; i <= N; ++i)
    {
        cin >> v[i];
        p[v[i]] = i;
    }
    int ans = 1;
    for (int i = 2; i <= N; ++i)
    {
        if (p[i - 1] > p[i])
        {
            ++ans;
        }
    }
    for (int i = 1; i <= Q; ++i)
    {
        int a, b;
        cin >> a >> b;
        if (p[v[a] - 1] > p[v[a]])
        {
            --ans;
        }
        if (p[v[a]] > p[v[a] + 1])
        {
            --ans;
        }
        if (p[v[b] - 1] > p[v[b]] && v[b] - 1 != v[a])
        {
            --ans;
        }
        if (p[v[b]] > p[v[b] + 1] && v[b] + 1 != v[a])
        {
            --ans;
        }
        swap(p[v[a]], p[v[b]]);
        swap(v[a], v[b]);
        if (p[v[a] - 1] > p[v[a]])
        {
            ++ans;
        }
        if (p[v[a]] > p[v[a] + 1])
        {
            ++ans;
        }
        if (p[v[b] - 1] > p[v[b]] && v[b] - 1 != v[a])
        {
            ++ans;
        }
        if (p[v[b]] > p[v[b] + 1] && v[b] + 1 != v[a])
        {
            ++ans;
        }
        cout << ans << '\n';
    }
}

int main(void)
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    solve();
    return 0;
}
```
