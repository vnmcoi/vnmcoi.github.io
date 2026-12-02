## Ý tưởng

Điểm mấu chốt của bài toán nằm ở điều kiện kích thước các khối lập phương phải **giảm nghiêm ngặt từ dưới lên trên**. Nói cách khác, khi đặt một khối có kích thước $x$ lên một tháp đã tồn tại, khối ở dưới nó phải có kích thước lớn hơn $x$.

Ta có thể mô hình hóa mỗi tháp bằng kích thước của khối nằm dưới cùng. Khi xử lý các khối theo thứ tự đề bài, ta cần tìm một tháp có khối dưới cùng đủ lớn để nhận khối hiện tại.

## Nhận xét quan trọng

Giả sử ta luôn chọn **tháp đầu tiên có thể nhận khối hiện tại**, tức là tháp có khối dưới cùng nhỏ nhất nhưng vẫn lớn hơn kích thước khối đang xét.

Ta nhận thấy rằng, nếu các tháp được sắp xếp theo thứ tự tăng dần của kích thước khối dưới cùng, thì dãy kích thước này luôn **tăng nghiêm ngặt**.

Thật vậy, khi đặt một khối có kích thước $x$ lên một tháp có khối dưới cùng kích thước $y$, điều kiện hợp lệ là:

$$
y>x.
$$

Sau thao tác, kích thước khối dưới cùng của tháp không thay đổi. Nếu không có tháp nào thỏa mãn điều kiện trên, ta phải tạo một tháp mới với khối dưới cùng có kích thước $x$. Do đó, kích thước $x$ lớn hơn tất cả các kích thước khối dưới cùng hiện có, nên tháp mới được thêm vào cuối dãy.

Vì dãy kích thước khối dưới cùng luôn được duy trì theo thứ tự tăng nghiêm ngặt, ta có thể sử dụng **Binary Search** để tìm tháp phù hợp trong $\mathcal{O}(\log n)$.

## Tư tưởng tham lam

Khi có nhiều tháp có thể nhận khối hiện tại, ta nên chọn tháp có khối dưới cùng nhỏ nhất trong số các tháp hợp lệ.

Lựa chọn này giúp giữ lại những tháp có khối dưới cùng lớn hơn cho các khối lớn hơn xuất hiện về sau. Nếu chọn một tháp có khối dưới cùng lớn hơn trong khi vẫn tồn tại một tháp nhỏ hơn có thể nhận khối, ta có thể làm mất đi một lựa chọn hữu ích cho những khối tiếp theo.

Xét ví dụ:

$$
n=4,\qquad [8,9,5,8].
$$

- Khối $8$ tạo tháp thứ nhất.
- Khối $9$ không thể đặt lên tháp hiện tại, nên tạo tháp thứ hai.
- Khối $5$ có thể đặt lên cả hai tháp. Nếu chọn tháp có khối dưới cùng $8$, tháp có khối dưới cùng $9$ vẫn được giữ lại.
- Khối $8$ tiếp theo có thể đặt lên tháp có khối dưới cùng $9$.

Ngược lại, nếu đặt khối $5$ lên tháp có khối dưới cùng $9$, thì khối $8$ cuối cùng không thể đặt lên tháp có khối dưới cùng $8$, vì điều kiện yêu cầu phải lớn hơn nghiêm ngặt. Khi đó ta phải tạo thêm một tháp.

Vì vậy, việc luôn chọn tháp hợp lệ đầu tiên là lựa chọn tham lam phù hợp.

## Thuật toán

Gọi $h[i]$ là kích thước khối dưới cùng của tháp thứ $i$, với các tháp được sắp xếp theo thứ tự tăng dần:

$$
h[1]<h[2]<\cdots<h[m].
$$

Trong đó, $m$ là số tháp hiện tại.

Với mỗi khối có kích thước $x$, ta cần tìm vị trí đầu tiên $p$ sao cho:

$$
h[p]>x.
$$

Có hai trường hợp:

- **Tìm thấy vị trí $p$:** Đặt khối $x$ lên tháp thứ $p$. Kích thước khối dưới cùng của tháp này không thay đổi.
- **Không tìm thấy vị trí phù hợp:** Mọi tháp hiện tại đều có khối dưới cùng nhỏ hơn $x$. Ta phải tạo một tháp mới, đưa $x$ vào cuối dãy.

Do dãy $h$ luôn tăng nghiêm ngặt, vị trí cần tìm có thể được xác định bằng Binary Search trong $\mathcal{O}(\log n)$.

## Độ phức tạp

Với mỗi khối, ta thực hiện một lần tìm kiếm nhị phân trên dãy kích thước khối dưới cùng của các tháp.

- **Thời gian:** $\mathcal{O}(n\log n)$.
- **Bộ nhớ:** $\mathcal{O}(n)$, để lưu kích thước khối dưới cùng của các tháp.



```cpp
#include <bits/stdc++.h>
using namespace std;

const int mxN = 2e5 + 5;

int N;
int k[mxN];
int h[mxN];

int bs(int x, int l, int r)
{
    while (r - l > 1)
    {
        int m = (l + r) >> 1;
        if (h[m] <= x)
        {
            l = m;
        }
        else
        {
            r = m;
        }
    }
    return l;
}

void solve(void)
{
    cin >> N;
    for (int i = 1; i <= N; ++i)
    {
        cin >> k[i];
    }
    int mx = 0;
    for (int i = 1; i <= N; ++i)
    {
        int p = bs(k[i], 0, mx + 1);
        mx = max(mx, p + 1);
        h[p + 1] = k[i];
    }
    cout << mx;
}

int main(void)
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    solve();
    return 0;
}
```
