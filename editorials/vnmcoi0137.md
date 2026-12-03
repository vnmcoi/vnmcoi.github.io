Bổ đề Bézout phát biểu rằng:

Với hai số nguyên $a,b$, không đồng thời bằng $0$, luôn tồn tại hai số nguyên $x,y$ sao cho:

$$
\boxed{ax+by=\gcd(a,b)}
$$

Hai số nguyên $x,y$ được gọi là các hệ số Bézout của $a,b$.

Ngoài ra, mọi tổ hợp tuyến tính nguyên của $a,b$ đều là bội của ước chung lớn nhất.

Vậy thì điều kiện tồn tại được cặp $(x, y)$ là ta thực hiện tính $(a, b)$ rồi kiểm tra nó với $c$.

```cpp
#include <bits/stdc++.h>
using namespace std;

int gcd(int a, int b)
{
    if (b == 0)
    {
        return a;
    }
    return gcd(b, a % b);
}

bool solve(int a, int b, int c)
{
    return (c % gcd(a, b)) == 0;
}

int main(void)
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    freopen("CEQU.INP", "r", stdin);
    freopen("CEQU.OUT", "w", stdout);

    int t;
    cin >> t;
    for (int i = 1; i <= t; ++i)
    {
        int a, b, c;
        cin >> a >> b >> c;
        if (solve(a, b, c) == true)
        {
            cout << "YES\n";
        }
        else
        {
            cout << "NO\n";
        }
    }
    return 0;
}
```
