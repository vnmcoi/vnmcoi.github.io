# Phân tích

Dễ thấy rằng mỗi khi thêm một cột đèn tại vị trí $p_i$, chỉ có đoạn đang chứa vị trí $p_i$ bị thay đổi. Cụ thể, đoạn này sẽ được chia thành hai đoạn nhỏ hơn bởi cột đèn mới.

Vì vậy, để tìm độ dài đoạn đường dài nhất sau mỗi lần thêm cột đèn, chúng ta cần quản lý hai thông tin:
- Các vị trí cột đèn đã được thêm vào, để tìm nhanh hai cột đèn gần nhất nằm bên trái và bên phải vị trí $p_i$.
- Độ dài của tất cả các đoạn đường hiện tại, để nhanh chóng tìm ra đoạn có độ dài lớn nhất.

## Chứng minh

Giả sử trước khi thêm cột đèn tại vị trí $p_i$, hai cột đèn gần nhất nằm bên trái và bên phải lần lượt ở vị trí $p_j$ và $p_k$.

Khi đó, đoạn đường $[p_j; p_k]$ là đoạn duy nhất bị ảnh hưởng bởi thao tác thêm cột đèn mới. Đoạn này sẽ được chia thành hai đoạn:

- $[p_j; p_i]$ có độ dài $p_i - p_j$.
- $[p_i; p_k]$ có độ dài $p_k - p_i$.

Các đoạn đường còn lại không thay đổi, vì vậy chúng ta chỉ cần xóa độ dài của đoạn cũ và thêm độ dài của hai đoạn mới vào cấu trúc dữ liệu quản lý độ dài.

## Cách triển khai

Để quản lý hai thông tin trên, chúng ta có thể sử dụng hai cấu trúc dữ liệu STL:

- `set<int> st`: Lưu vị trí của tất cả các cột đèn đã được thêm vào. Nhờ `set`, chúng ta có thể sử dụng `upper_bound()` và `lower_bound()` để tìm nhanh hai vị trí gần nhất nằm bên trái và bên phải vị trí $p_i$.

- `multiset<int> l`: Lưu độ dài của tất cả các đoạn đường hiện tại. Chúng ta sử dụng `multiset` thay vì `set` vì nhiều đoạn đường có thể có cùng độ dài nhưng vẫn là những đoạn khác nhau.

Chẳng hạn, hai đoạn $[3; 5]$ và $[5; 7]$ đều có độ dài bằng $2$. Nếu chỉ sử dụng `set`, hai giá trị này sẽ bị gộp thành một phần tử. Khi thêm cột đèn tại vị trí $4$, đoạn $[3; 5]$ sẽ bị chia thành hai đoạn có độ dài $1$, nhưng đoạn $[5; 7]$ vẫn còn nguyên. Nếu không quản lý được các giá trị trùng lặp, chúng ta có thể vô tình xóa mất độ dài của một đoạn vẫn còn tồn tại.

Với `multiset`, các giá trị trùng lặp được lưu riêng biệt, giúp việc thêm và xóa độ dài các đoạn luôn chính xác.

Ngoài ra, phần tử lớn nhất trong `multiset` luôn nằm ở vị trí cuối cùng, do đó chúng ta có thể sử dụng `*l.rbegin()` để lấy đáp án sau mỗi thao tác.

Ban đầu, chưa có cột đèn nào trên đường, nên chúng ta chỉ cần thêm hai vị trí biên $0$ và $x$ vào `set`, đồng thời thêm độ dài $x$ vào `multiset`.

## Độ phức tạp

Với mỗi lần thêm một cột đèn:
- Tìm hai cột đèn gần nhất bằng `set` mất $\mathcal{O}(\log n)$.
- Xóa và thêm các độ dài đoạn đường bằng `multiset` mất $\mathcal{O}(\log n)$.
- Lấy độ dài lớn nhất bằng `rbegin()` mất $\mathcal{O}(1)$.

Vì có tổng cộng $n$ thao tác, độ phức tạp của thuật toán là:

- **Thời gian:** $\mathcal{O}(n \log n)$.
- **Bộ nhớ:** $\mathcal{O}(n)$.

```cpp
#include <bits/stdc++.h>
using namespace std;

int x, n;
set<int> st;
multiset<int> l;

void solve(void)
{
    cin >> x >> n;
    st.insert(0);
    st.insert(x);
    l.insert(x);
    for (int i = 1; i <= n; ++i)
    {
        int p;
        cin >> p;
        auto bef = st.upper_bound(p);
        auto aft = st.lower_bound(p);
        int be = *(bef);
        int af = 0;
        if (aft != st.begin())
        {
            af = *(--aft);
        }
        auto itr = l.find(be - af);
        l.erase(itr);
        l.insert(be - p);
        l.insert(p - af);
        st.insert(p);
        cout << *l.rbegin() << ' ';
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
