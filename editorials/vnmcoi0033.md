# Phân tích

Để tính được số lượng dãy con liên tục thỏa mãn thì ta phải phân tách các đoạn thành nhiều đoạn con liên tiếp không trùng lặp.

Chúng ta có thể tính nhanh được số lượng của số lượng của dãy con liên tiếp trong trường hợp đó là tổng $1 + 2 + \ldots + k$ với $k$ là độ dài của đoạn con liên tiếp hiện tại đang xét.

# Vấn đề phải giải quyết

Vấn đề chính là hai dãy con khác nhau có thể trùng nhau tại một số vị trí.

Ví dụ đề bài:

```
4
1 2 1 3
```

Dễ thấy hai dãy con liên tiếp không trùng lần lượt là:
- `1 2`: Tại đây thì số lượng dãy con liên tiếp hợp lệ là $1 + 2 = 3$ dãy.
- `2 1 3`: Tại đây thì số lượng dãy con liên tiếp hợp lệ là $1 + 2 + 3 = 6$ dãy.

Nhưng vấn đề là chúng ta đang cùng đếm lại số $[2]$ hai lần nên dư ra một lần vậy để loại trường hợp này chúng ta có thể sử dụng thêm một con trỏ để cho biết vị trí cuối cùng mà dãy trước đó đang xét rồi chúng ta không cần tính phần này chỉ cần tính từ phía sau.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int mxN = 2e5 + 5;

int n;
int x[mxN];
int p[mxN];

int get(int x, const vector<int> &v)
{
    return lower_bound(v.begin(), v.end(), x) - v.begin() + 1;
}

void solve(void)
{
    cin >> n;
    vector<int> v;
    for (int i = 1; i <= n; ++i)
    {
        cin >> x[i];
        v.push_back(x[i]);
    }
    sort(v.begin(), v.end());
    v.erase(unique(v.begin(), v.end()), v.end());
    int maxL = 1;
    long long ans = 0;
    for (int i = 1; i <= n; ++i)
    {
        int a = get(x[i], v);
        maxL = max(maxL, p[a] + 1);
        ans += i - maxL + 1;
        p[a] = i;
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
