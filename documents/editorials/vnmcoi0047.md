## Phân tích ban đầu

Chúng ta sẽ phân tích bài toán và có thể thấy rằng việc thử mọi trường hợp có thể của việc phân nhóm có thể nhiều nhất là $n^k$ nhóm vậy nên chắc chắn không thể nào chạy được trong thời gian là một giây.

Và ta thấy rằng kết quả của nghiệm có thể là rất lớn trong trường hợp tệ nhất là $[1; 2 \times 10^{14}]$ vậy thì có thể chiến thuật của chúng ta sẽ sử dụng là tìm kiếm nhị phân kết quả (vì miền nghiệm lớn một cách bất thường).

## Ý tưởng tìm kiếm nhị phân

Trước hết muốn biết được một kỹ thuật tìm kiếm nhị phân hoạt động hay khong thì chúng ta phải thực hiện phân tích bài toán và tìm điều kiện để thực hiện tìm kiếm nhị phân:

- Đầu tiên là miền tìm kiếm phải tịnh tiến.
- Thứ hai là chúng ta phân tích được yêu cầu để tìm kiếm được kết quả.

Ví dụ gọi $x$ là tổng của một nhóm vậy thì nếu $x$ quá lớn thì số lượng nhóm sẽ ít hơn hoặc bằng $k$. Nếu $x$ quá bé thì chắc chắn số lượng nhóm phân được sẽ nhiều hơn yêu cầu $k$.

Vậy chúng ta cần tìm kiếm $x$ nhỏ nhất mà tại đó số lượng nhóm bằng hoặc ít hơn $k$ (vậy cần tìm $r$ (trái nhất) và điều kiện là số lượng nhóm chia được là ít hơn hoặc bằng $k$ nhóm yêu cầu).

```cpp
#include <bits/stdc++.h>
using namespace std;

const int mxN = 2e5 + 5;

int N, K;
int X[mxN];

bool check(long long x)
{
    int cnt = 1;
    long long s = 0;
    for (int i = 1; i <= N; ++i)
    {
        if (X[i] > x)
        {
            return false;
        }
        else if (s + X[i] > x)
        {
            ++cnt;
            s = X[i];
        }
        else
        {
            s += X[i];
        }
    }
    return cnt <= K;
}

void solve(void)
{
    cin >> N >> K;
    for (int i = 1; i <= N; ++i)
    {
        cin >> X[i];
    }
    long long l = 0;
    long long r = 1e18 + 1;
    while (r - l > 1)
    {
        long long m = (l + r) >> 1;
        if (check(m) == true)
        {
            r = m;
        }
        else
        {
            l = m;
        }
    }
    cout << r;
}

int main(void)
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    solve();
    return 0;
}
```
