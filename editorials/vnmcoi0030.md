## Ý tưởng

Bài toán yêu cầu tìm đoạn con liên tiếp dài nhất mà tất cả các phần tử trong đoạn đều khác nhau.

Đây là một bài toán điển hình có thể giải quyết bằng **Two Pointers (Sliding Window)** kết hợp với cấu trúc dữ liệu hỗ trợ kiểm tra sự tồn tại của một phần tử.

Thay vì xét tất cả các đoạn con có thể có, chúng ta duy trì một đoạn $[l,r]$ luôn thỏa mãn điều kiện các phần tử bên trong đều phân biệt.

Khi mở rộng đoạn bằng cách tăng $r$, nếu phần tử mới chưa xuất hiện trong đoạn hiện tại, chúng ta có thể tiếp tục mở rộng. Ngược lại, nếu phần tử này đã tồn tại, chúng ta cần dịch chuyển đầu trái $l$ cho đến khi phần tử trùng lặp được loại bỏ khỏi đoạn.

Nhờ đó, tại mỗi thời điểm, đoạn đang xét luôn là một đoạn hợp lệ và chúng ta có thể cập nhật độ dài lớn nhất:

$$
ans = \max(ans, r-l+1)
$$

Điểm quan trọng của phương pháp Two Pointers là mỗi con trỏ chỉ di chuyển theo một chiều. Vì vậy, mặc dù có hai vòng lặp lồng nhau, tổng số lần dịch chuyển của hai con trỏ không vượt quá $2n$.

## Cách lưu trữ và kiểm tra phần tử

Để kiểm tra một phần tử đã xuất hiện trong đoạn hiện tại hay chưa, chúng ta cần sử dụng một cấu trúc dữ liệu hỗ trợ thao tác thêm, xóa và kiểm tra sự tồn tại của phần tử một cách hiệu quả.

Có hai cách tiếp cận phổ biến:

**Cách 1: Nén tọa độ kết hợp với mảng đánh dấu**

Theo giới hạn đề bài, giá trị của mỗi phần tử có thể lên đến $10^9$, vì vậy chúng ta không thể sử dụng trực tiếp giá trị của phần tử làm chỉ số cho mảng đánh dấu.

Thay vào đó, chúng ta có thể sử dụng **Coordinate Compression (Nén tọa độ)** để chuyển các giá trị ban đầu thành những giá trị mới nằm trong khoảng từ $1$ đến số lượng giá trị phân biệt.

Sau khi nén tọa độ, chúng ta sử dụng một mảng đánh dấu để xác định một giá trị đã xuất hiện trong đoạn hiện tại hay chưa.

Cách này có ưu điểm là các thao tác kiểm tra, thêm và xóa phần tử đều thực hiện trong $\mathcal{O}(1)$. Tuy nhiên, chúng ta cần thực hiện thêm bước sắp xếp và nén tọa độ ban đầu.

**Cách 2: Sử dụng các cấu trúc dữ liệu STL**

Ngoài cách sử dụng mảng đánh dấu, chúng ta cũng có thể sử dụng trực tiếp các cấu trúc dữ liệu như `set` hoặc `map` để lưu trữ những phần tử đang xuất hiện trong đoạn hiện tại.

Các cấu trúc dữ liệu này hỗ trợ kiểm tra sự tồn tại, thêm và xóa phần tử mà không cần thực hiện nén tọa độ.

Tuy nhiên, những thao tác trên `set` và `map` đều có độ phức tạp $\mathcal{O}(\log n)$, do đó tổng thời gian thực hiện thuật toán sẽ cao hơn so với cách sử dụng mảng đánh dấu kết hợp nén tọa độ.

## Độ phức tạp

**Cách 1: Nén tọa độ và mảng đánh dấu**

- Thời gian: $\mathcal{O}(n \log n)$. Việc sắp xếp và nén tọa độ có độ phức tạp $\mathcal{O}(n \log n)$, trong khi quá trình sử dụng Two Pointers chỉ cần $\mathcal{O}(n)$.
- Bộ nhớ: $\mathcal{O}(n)$ để lưu mảng ban đầu, các giá trị sau khi nén và mảng đánh dấu.

**Cách 2: Sử dụng `set` hoặc `map`**

- Thời gian: $\mathcal{O}(n \log n)$. Mỗi phần tử được thêm và xóa khỏi cấu trúc dữ liệu tối đa một lần, mỗi thao tác có độ phức tạp $\mathcal{O}(\log n)$.
- Bộ nhớ: $\mathcal{O}(n)$ để lưu trữ các phần tử trong cấu trúc dữ liệu.

Mặc dù cả hai cách đều có cùng độ phức tạp tiệm cận, cách sử dụng nén tọa độ và mảng đánh dấu thường có hằng số thời gian nhỏ hơn. Ngoài ra, `set` và `map` thường tiêu tốn nhiều bộ nhớ hơn do phải lưu trữ thêm thông tin quản lý các nút của cấu trúc dữ liệu.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int mxN = 2e5 + 5;

int N;
int k[mxN];
int p[mxN];

int get(int x, const vector<int> &v)
{
    return upper_bound(v.begin(), v.end(), x) - v.begin();
}

void solve(void)
{
    cin >> N;
    vector<int> v;
    for (int i = 1; i <= N; ++i)
    {
        cin >> k[i];
        v.push_back(k[i]);
    }
    sort(v.begin(), v.end());
    v.erase(unique(v.begin(), v.end()), v.end());
    int j = 1;
    int ans = 0;
    for (int i = 1; i <= N; ++i)
    {
        int x = get(k[j], v);
        while (j <= N && p[x] == 0)
        {
            ++j;
            p[x] = 1;
            x = get(k[j], v);
        }
        int y = get(k[i], v);
        ans = max(ans, j - i);
        p[y] = 0;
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
