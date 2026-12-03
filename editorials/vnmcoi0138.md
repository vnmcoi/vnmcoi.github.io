Để tính nhanh được số lượng chữ số $0$ ở cuối cùng của $N!$ ta chỉ cần đếm số lượng lũy thừa của $5$ trong $N$ tương ứng. Tham khảo bài [Trailing Zeros](../editorials/vnmcoi0007.md).

```cpp
#include <bits/stdc++.h>
using namespace std;

void solve(void)
{
    int N;
    cin >> N;
    int ans = 0;
    for (int i = 5; i <= N; i *= 5)
    {
        ans += N / i;
    }
    cout << ans << '\n';
}

int main(void)
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    freopen("FCTRL.INP", "r", stdin);
    freopen("FCTRL.OUT", "w", stdout);

    int t;
    cin >> t;
    for (int i = 1; i <= t; ++i)
    {
        solve();
    }
    return 0;
}
```
