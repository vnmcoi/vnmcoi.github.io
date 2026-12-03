# Tìm kiếm nhị phân

## 1. Bài toán ban đầu

### 1.1. Đặt vấn đề

Hãy tưởng tượng chúng ta đang xây dựng một hệ thống quản lý thông tin, trong đó mỗi người được lưu trữ dưới dạng một bản ghi.

Một bản ghi có thể chứa nhiều thông tin khác nhau, chẳng hạn:

- Họ và tên.
- Ngày sinh.
- Quê quán.
- Các thông tin định danh khác.

Giả sử chúng ta cần tìm thông tin của một người theo yêu cầu. Thay vì phải sử dụng nhiều thuộc tính khác nhau để xác định một người, chúng ta có thể gán cho mỗi người một mã định danh duy nhất.

Khi đó, việc tìm kiếm trở nên đơn giản hơn vì chúng ta chỉ cần sử dụng mã định danh để xác định bản ghi cần tìm.

Tuy nhiên, một vấn đề khác xuất hiện:

**Nếu có hàng triệu bản ghi được lưu trữ, làm thế nào để tìm nhanh một mã định danh cụ thể?**

Chúng ta có thể lần lượt kiểm tra từng bản ghi cho đến khi tìm thấy kết quả. Nhưng nếu dữ liệu quá lớn và số lượng yêu cầu tìm kiếm liên tục tăng, cách làm này sẽ trở nên tốn kém.

Vì vậy, chúng ta cần một phương pháp tìm kiếm hiệu quả hơn.

Đây chính là bài toán mà **tìm kiếm nhị phân** có thể giải quyết.

### 1.2. Một số khái niệm cần biết

Trước khi tìm hiểu thuật toán, chúng ta cần thống nhất một số ký hiệu.

Giả sử dữ liệu được lưu trữ trong một dãy:

$$
a_1,a_2,\ldots,a_n
$$

Trong đó:

- $n$ là số lượng phần tử.
- $a_i$ là giá trị của phần tử tại vị trí $i$.
- $x$ là giá trị mà chúng ta cần tìm kiếm.

Một lần tìm kiếm được gọi là một truy vấn.

Nếu hệ thống cần thực hiện $q$ truy vấn khác nhau, chúng ta phải tìm cách tối ưu tổng thời gian xử lý thay vì chỉ quan tâm đến một lần tìm kiếm riêng lẻ.

---

## 2. Tìm kiếm tuần tự

### 2.1. Ý tưởng

Cách đơn giản nhất để tìm kiếm một giá trị là duyệt lần lượt từng phần tử trong dãy.

Với mỗi phần tử, chúng ta kiểm tra xem giá trị của nó có bằng giá trị cần tìm hay không.

Nếu tìm thấy, chúng ta trả về vị trí tương ứng.

Nếu đã duyệt hết dãy mà vẫn không tìm thấy, chúng ta kết luận rằng giá trị đó không tồn tại.

Ví dụ, xét dãy:

$$
9,\ 6,\ 8,\ 3,\ 1
$$

Giả sử chúng ta cần tìm giá trị:

$$
x=3
$$

Quá trình tìm kiếm sẽ diễn ra như sau:

| Vị trí | Giá trị | Kết quả kiểm tra |
|---:|---:|---|
| 1 | 9 | Không bằng 3 |
| 2 | 6 | Không bằng 3 |
| 3 | 8 | Không bằng 3 |
| 4 | 3 | Tìm thấy |

Như vậy, chúng ta tìm thấy giá trị $3$ tại vị trí thứ $4$.

Phương pháp này không yêu cầu dữ liệu phải được sắp xếp. Chúng ta có thể sử dụng nó với bất kỳ dãy phần tử nào.

### 2.2. Phân tích độ phức tạp

Trong trường hợp tốt nhất, giá trị cần tìm nằm ngay ở vị trí đầu tiên.

Khi đó, chúng ta chỉ cần một phép so sánh:

$$
\mathcal{O}(1)
$$

Tuy nhiên, trong trường hợp xấu nhất, giá trị cần tìm nằm ở cuối dãy hoặc không tồn tại.

Khi đó, chúng ta phải kiểm tra toàn bộ $n$ phần tử.

Vì vậy, độ phức tạp thời gian trong trường hợp xấu nhất là:

$$
\boxed{\mathcal{O}(n)}
$$

Nếu có $q$ truy vấn độc lập và mỗi truy vấn đều phải duyệt toàn bộ dữ liệu trong trường hợp xấu nhất, tổng độ phức tạp là:

$$
\boxed{\mathcal{O}(qn)}
$$

Khi $n$ và $q$ đều lớn, phương pháp này có thể không đáp ứng được giới hạn thời gian.

Chẳng hạn, nếu có $n=10^6$ bản ghi và $q=10^5$ truy vấn, số lần kiểm tra trong trường hợp xấu nhất có thể lên đến:

$$
10^6\times10^5=10^{11}
$$

Đây là một lượng phép toán rất lớn.

Vậy có cách nào giảm số lượng phần tử cần kiểm tra trong mỗi truy vấn hay không?

---

## 3. Tư tưởng tìm kiếm nhị phân

### 3.1. Khai thác thứ tự của dữ liệu

Một trong những cách giúp việc tìm kiếm trở nên hiệu quả hơn là sắp xếp dữ liệu theo một tiêu chí nhất định.

Giả sử chúng ta sắp xếp các phần tử theo thứ tự tăng dần.

Ví dụ, dãy ban đầu:

$$
9,\ 6,\ 8,\ 3,\ 1
$$

Sau khi sắp xếp, chúng ta nhận được:

$$
1,\ 3,\ 6,\ 8,\ 9
$$

Khi dữ liệu đã được sắp xếp, chúng ta có thêm một thông tin rất quan trọng:

$$
a_1\le a_2\le\cdots\le a_n
$$

Điều này có nghĩa là khi di chuyển từ trái sang phải, giá trị của các phần tử không giảm.

Chính tính chất đó cho phép chúng ta loại bỏ một phần dữ liệu mà không cần kiểm tra từng phần tử.

### 3.2. Quan sát cách loại bỏ các phần tử

Giả sử chúng ta cần tìm giá trị:

$$
x=8
$$

Thay vì kiểm tra lần lượt từ trái sang phải, chúng ta chọn một phần tử ở giữa dãy.

Dãy hiện tại là:

$$
1,\ 3,\ 6,\ 8,\ 9
$$

Phần tử ở giữa có giá trị:

$$
6
$$

Chúng ta so sánh với giá trị cần tìm:

$$
6<8
$$

Vì dãy đã được sắp xếp tăng dần, mọi phần tử đứng bên trái hoặc tại vị trí vừa xét đều nhỏ hơn $8$.

Do đó, nếu $8$ tồn tại, nó chỉ có thể nằm ở phía bên phải.

Chúng ta có thể loại bỏ toàn bộ phần bên trái mà không cần kiểm tra từng phần tử.

Dãy cần xét tiếp theo chỉ còn:

$$
8,\ 9
$$

Tiếp tục chọn phần tử ở giữa của đoạn hiện tại, ta xét được giá trị $8$.

Vì:

$$
8=8
$$

nên chúng ta đã tìm thấy kết quả.

Điểm quan trọng là chúng ta không cần kiểm tra tất cả các phần tử. Chỉ bằng một phép so sánh, chúng ta đã loại bỏ được một phần lớn dữ liệu.

Đây chính là tư tưởng của tìm kiếm nhị phân.

### 3.3. Tìm kiếm nhị phân hoạt động như thế nào?

Thay vì duyệt tuần tự, tìm kiếm nhị phân liên tục chọn một phần tử ở giữa đoạn đang xét và sử dụng kết quả so sánh để quyết định phần nào cần được giữ lại.

Giả sử dãy đã được sắp xếp tăng dần và chúng ta cần tìm giá trị $x$.

Ở mỗi bước, xét phần tử nằm tại vị trí giữa $m$.

Có ba trường hợp:

**Trường hợp 1:**

$$
a_m=x
$$

Chúng ta đã tìm thấy giá trị cần tìm và có thể kết thúc thuật toán.

**Trường hợp 2:**

$$
a_m<x
$$

Do dãy tăng dần, mọi phần tử từ vị trí đầu tiên đến vị trí $m$ đều nhỏ hơn $x$.

Vì vậy, chúng ta loại bỏ đoạn bên trái và tiếp tục tìm kiếm trong đoạn:

$$
[m+1,r]
$$

**Trường hợp 3:**

$$
a_m>x
$$

Tương tự, mọi phần tử từ vị trí $m$ trở về sau đều lớn hơn $x$.

Do đó, chúng ta loại bỏ đoạn bên phải và tiếp tục tìm kiếm trong đoạn:

$$
[l,m-1]
$$

Sau mỗi lần so sánh, khoảng tìm kiếm được thu hẹp đáng kể.

Nếu tiếp tục thực hiện quá trình này, số lượng phần tử cần xét sẽ giảm rất nhanh.

---

## 4. Tại sao lại chọn phần tử ở chính giữa?

Đây là một câu hỏi quan trọng khi tìm hiểu tìm kiếm nhị phân.

Chúng ta biết rằng việc chọn một phần tử để so sánh giúp loại bỏ một phần dữ liệu. Tuy nhiên, tại sao chúng ta luôn chọn phần tử ở giữa mà không chọn một vị trí ngẫu nhiên hoặc một vị trí khác?

Để trả lời, chúng ta cần phân tích số lượng phần tử còn lại sau mỗi lần so sánh.

### 4.1. Mục tiêu của việc lựa chọn phần tử

Giả sử hiện tại chúng ta đang tìm kiếm trong một đoạn có $n$ phần tử.

Chúng ta chọn một phần tử tại vị trí $m$.

Sau khi so sánh phần tử đó với giá trị cần tìm, có hai khả năng:

- Giá trị cần tìm nằm bên trái $m$.
- Giá trị cần tìm nằm bên phải $m$.

Nếu phần tử tại $m$ chính là giá trị cần tìm, thuật toán kết thúc ngay.

Tuy nhiên, khi phân tích độ phức tạp, chúng ta cần quan tâm đến trường hợp chưa tìm thấy đáp án.

Khi đó, số lượng phần tử còn lại phụ thuộc vào vị trí mà chúng ta lựa chọn.

Mục tiêu của chúng ta là lựa chọn một vị trí sao cho **trong trường hợp xấu nhất, số lượng phần tử còn lại là nhỏ nhất có thể**.

Đây là cơ sở để lựa chọn phần tử ở chính giữa.

### 4.2. Nếu chọn phần tử ở chính giữa

Giả sử chúng ta có một đoạn gồm $n$ phần tử.

Khi chọn phần tử ở giữa, dữ liệu được chia thành hai phần có kích thước gần bằng nhau.

Cụ thể:

- Phần bên trái có khoảng $n/2$ phần tử.
- Phần bên phải có khoảng $n/2$ phần tử.

Sau khi so sánh, chúng ta chỉ cần tiếp tục xét một trong hai phần.

Vì vậy, số lượng phần tử còn lại tối đa xấp xỉ:

$$
\frac n2
$$

Ví dụ, nếu có $16$ phần tử:

| Lần xét | Số phần tử tối đa còn lại |
|---:|---:|
| Ban đầu | 16 |
| Lần 1 | 8 |
| Lần 2 | 4 |
| Lần 3 | 2 |
| Lần 4 | 1 |

Chỉ sau bốn lần thu hẹp, chúng ta đã giảm số lượng phần tử từ $16$ xuống còn $1$.

Đối với một dãy có kích thước $n$ bất kỳ, quá trình này có thể được biểu diễn gần đúng như sau:

$$
n,\quad\frac n2,\quad\frac n{2^2},\quad\frac n{2^3},\ldots
$$

Giả sử sau $k$ lần thu hẹp, số phần tử còn lại không quá $1$. Khi đó:

$$
\frac n{2^k}\le1
$$

Suy ra:

$$
n\le2^k
$$

Lấy logarit cơ số $2$ hai vế:

$$
\boxed{k\ge\log_2 n}
$$

Như vậy, số lần so sánh cần thiết có độ phức tạp:

$$
\boxed{\mathcal{O}(\log n)}
$$

### 4.3. Nếu chọn phần tử ngẫu nhiên

Bây giờ, thay vì luôn chọn phần tử ở giữa, chúng ta thử chọn một vị trí ngẫu nhiên trong đoạn hiện tại.

Cách làm này vẫn có thể tìm được kết quả.

Tuy nhiên, số lượng phần tử bị loại bỏ sau mỗi lần so sánh sẽ không còn được cân bằng.

Ví dụ, giả sử chúng ta có:

$$
1,\ 2,\ 3,\ 4,\ 5,\ 6,\ 7,\ 8
$$

Nếu chọn phần tử đầu tiên để so sánh, chúng ta chỉ loại bỏ được một phần tử.

Nếu giá trị cần tìm lớn hơn phần tử đó, chúng ta vẫn phải tiếp tục tìm kiếm trong bảy phần tử còn lại.

Nếu lần tiếp theo lại chọn một phần tử nằm gần đầu đoạn, chúng ta có thể tiếp tục chỉ loại bỏ được một vài phần tử.

Trong trường hợp xấu nhất, số lượng phần tử cần xét có thể giảm theo:

$$
n,\quad n-1,\quad n-2,\quad n-3,\ldots
$$

Tổng số lần kiểm tra có thể lên đến:

$$
\boxed{\mathcal{O}(n)}
$$

Tuy nhiên, cần phân biệt hai trường hợp.

**Trường hợp xấu nhất:**

$$
\mathcal{O}(n)
$$

Vì việc chọn ngẫu nhiên không đảm bảo mỗi lần đều loại bỏ được một nửa dữ liệu.

**Trường hợp kỳ vọng:**

Nếu mỗi lần đều chọn ngẫu nhiên đồng đều một vị trí trong đoạn hiện tại, số lần so sánh trung bình theo xác suất vẫn có độ phức tạp:

$$
\mathcal{O}(\log n)
$$

Nguyên nhân là các vị trí nằm gần giá trị cần tìm có xác suất được chọn làm điểm chia càng sớm càng lớn. Khi xét trên toàn bộ khả năng lựa chọn ngẫu nhiên, số lần so sánh trung bình vẫn tăng theo hàm logarit.

Tuy nhiên, đây chỉ là một bảo đảm về mặt kỳ vọng, không phải bảo đảm cho mọi lần thực hiện.

Trong lập trình thi đấu, chúng ta thường ưu tiên những thuật toán có giới hạn thời gian xấu nhất tốt và ổn định.

Vì vậy, việc lựa chọn ngẫu nhiên không đem lại lợi thế so với cách chọn chính giữa trong bài toán này.

### 4.4. Nếu chọn phần tử tại vị trí một phần tư

Một lựa chọn khác là chọn phần tử nằm tại vị trí khoảng một phần tư hoặc ba phần tư của đoạn hiện tại.

Ví dụ, giả sử chúng ta chọn phần tử tại vị trí một phần tư của đoạn.

Khi đó, dữ liệu sẽ được chia thành hai phần:

- Phần bên trái chiếm khoảng $1/4$ số phần tử.
- Phần bên phải chiếm khoảng $3/4$ số phần tử.

Sau khi so sánh, chúng ta phải tiếp tục tìm kiếm trong một trong hai phần.

Trong trường hợp xấu nhất, chúng ta sẽ phải giữ lại phần có kích thước $3n/4$.

Do đó, số lượng phần tử tối đa còn lại sau mỗi bước được biểu diễn gần đúng như sau:

$$
n,\quad\frac{3n}{4},\quad\left(\frac34\right)^2n,\quad\left(\frac34\right)^3n,\ldots
$$

Giả sử sau $k$ lần thu hẹp, số phần tử còn lại không quá $1$:

$$
n\left(\frac34\right)^k\le1
$$

Suy ra:

$$
n\le\left(\frac43\right)^k
$$

Do đó:

$$
\boxed{k\ge\log_{\frac43}n}
$$

Độ phức tạp thời gian vẫn là:

$$
\boxed{\mathcal{O}(\log n)}
$$

Tuy nhiên, số lần lặp lớn hơn so với việc chọn phần tử ở chính giữa.

### 4.5. So sánh ba cách lựa chọn

Giả sử chúng ta cần tìm kiếm trong một dãy có $10^6$ phần tử.

Ta có thể ước lượng số lần thu hẹp trong trường hợp xấu nhất như sau:

| Cách lựa chọn | Số phần tử tối đa còn lại sau mỗi bước | Số bước xấp xỉ |
|---|---:|---:|
| Chính giữa | $n/2$ | 20 |
| Vị trí một phần tư | $3n/4$ | 72 |
| Ngẫu nhiên | Không cố định | Có thể lên đến $n$ |

Đối với cách chọn chính giữa:

$$
\log_2(10^6)\approx19.93
$$

Vì vậy, cần khoảng 20 lần thu hẹp.

Đối với cách chọn tại vị trí một phần tư:

$$
\log_{\frac43}(10^6)\approx72.02
$$

Vì vậy, cần khoảng 73 lần thu hẹp trong trường hợp xấu nhất.

Đối với cách chọn ngẫu nhiên, số lần lặp không cố định. Mặc dù số lần so sánh kỳ vọng có độ phức tạp $\mathcal{O}(\log n)$, vẫn tồn tại trường hợp thuật toán phải thực hiện đến $\mathcal{O}(n)$ phép so sánh.

Có thể thấy rằng cả hai cách chọn chính giữa và một phần tư đều có độ phức tạp logarit, nhưng số lần lặp thực tế khác nhau đáng kể.

### 4.6. Kết luận: Vì sao chọn phần tử ở chính giữa?

Chúng ta có thể tổng quát hóa bài toán như sau.

Giả sử đoạn tìm kiếm hiện tại có $n$ phần tử và chúng ta chọn phần tử thứ $p$, tính từ vị trí đầu tiên có chỉ số bằng $0$.

Sau khi so sánh, số phần tử còn lại có thể là:

$$
p
$$

hoặc:

$$
n-p-1
$$

Trong trường hợp xấu nhất, chúng ta phải xét đến giá trị lớn hơn trong hai số này:

$$
\max(p,n-p-1)
$$

Muốn giảm số lượng phần tử tối đa còn lại, chúng ta cần lựa chọn $p$ sao cho biểu thức trên nhỏ nhất.

Điều này xảy ra khi hai phần gần bằng nhau, tức là khi chọn phần tử ở chính giữa.

Vì vậy, lựa chọn phần tử ở giữa có một ưu điểm quan trọng:

**Nó giúp giảm số lượng phần tử còn lại nhiều nhất có thể trong trường hợp xấu nhất.**

Đây chính là lý do chúng ta sử dụng vị trí giữa thay vì lựa chọn một vị trí ngẫu nhiên hoặc một vị trí lệch về một phía.

Nếu biết trước xác suất mục tiêu xuất hiện ở từng vị trí không đồng đều, đôi khi một điểm chia lệch có thể giúp giảm số lần so sánh trung bình. Tuy nhiên, trong các bài toán thông thường, chúng ta cần bảo đảm hiệu năng cho mọi vị trí có thể xảy ra.

Vì vậy, lựa chọn điểm giữa là phù hợp nhất.

---

## 5. Cài đặt tìm kiếm nhị phân

### 5.1. Sử dụng hai biến $l$ và $r$

Để thực hiện tìm kiếm nhị phân, chúng ta cần hai biến biểu diễn đoạn dữ liệu đang được xét:

- $l$: vị trí bên trái của đoạn tìm kiếm.
- $r$: vị trí bên phải của đoạn tìm kiếm.

Ở đây, chúng ta sử dụng đoạn đóng:

$$
[l,r]
$$

Điều này có nghĩa là cả hai vị trí $l$ và $r$ đều thuộc đoạn tìm kiếm hiện tại.

Vị trí ở giữa được xác định bằng:

$$
\boxed{m=l+\left\lfloor\frac{r-l}{2}\right\rfloor}
$$

Công thức này tương đương với việc lấy phần nguyên của trung bình hai đầu mút.

Chúng ta sử dụng công thức trên thay vì trực tiếp viết $(l+r)/2$ vì khi $l,r$ có giá trị lớn, phép cộng $l+r$ có thể gây tràn số nguyên.

### 5.2. Cách cập nhật đoạn tìm kiếm

Sau khi xác định vị trí $m$, chúng ta so sánh $a_m$ với giá trị cần tìm $x$.

Có ba trường hợp:

**Trường hợp 1:**

$$
a_m=x
$$

Trả về vị trí $m$.

**Trường hợp 2:**

$$
a_m<x
$$

Do dãy đã được sắp xếp tăng dần, tất cả các phần tử ở vị trí không lớn hơn $m$ đều nhỏ hơn $x$.

Vì vậy, chúng ta cập nhật:

$$
l=m+1
$$

**Trường hợp 3:**

$$
a_m>x
$$

Tất cả các phần tử ở vị trí không nhỏ hơn $m$ đều lớn hơn $x$.

Vì vậy, chúng ta cập nhật:

$$
r=m-1
$$

Nếu:

$$
l>r
$$

đoạn tìm kiếm đã rỗng và chúng ta kết luận rằng giá trị cần tìm không tồn tại.

### 5.3. Cài đặt mẫu

```cpp
int bs(int x, int l, int r)
{
    while (l <= r)
    {
        int m = l + (r - l) / 2;

        if (a[m] == x)
        {
            return m;
        }
        else if (a[m] < x)
        {
            l = m + 1;
        }
        else
        {
            r = m - 1;
        }
    }
    return -1;
}
```

**Lưu ý:**

- $x$ là giá trị cần tìm.
- $l,r$ là hai đầu mút của đoạn tìm kiếm, tính theo chỉ số của mảng.
- Kết quả trả về là vị trí tìm thấy, hoặc $-1$ nếu không tồn tại.
- Cách cài đặt này trả về một vị trí bất kỳ nếu giá trị $x$ xuất hiện nhiều lần. Nó không đảm bảo trả về lần xuất hiện đầu tiên hoặc cuối cùng.

Nếu sử dụng mảng đánh chỉ số từ $1$, chúng ta có thể gọi hàm với:

$$
l=1,\qquad r=n
$$

Nếu sử dụng mảng đánh chỉ số từ $0$, chúng ta cần sử dụng:

$$
l=0,\qquad r=n-1
$$

### 5.4. Phân tích độ phức tạp

Vì mỗi lần thực hiện, chúng ta loại bỏ khoảng một nửa đoạn tìm kiếm nên số lượng phần tử được xét giảm theo:

$$
n,\quad\frac n2,\quad\frac n4,\quad\frac n8,\ldots
$$

Số lần lặp tối đa có độ phức tạp:

$$
\boxed{\mathcal{O}(\log n)}
$$

Đối với $q$ truy vấn, nếu dữ liệu đã được sắp xếp từ trước, tổng độ phức tạp là:

$$
\boxed{\mathcal{O}(q\log n)}
$$

Tuy nhiên, cần chú ý rằng nếu dữ liệu ban đầu chưa được sắp xếp, chúng ta phải tính thêm chi phí sắp xếp.

Khi đó:

- Sắp xếp dữ liệu: $\mathcal{O}(n\log n)$.
- Thực hiện $q$ truy vấn: $\mathcal{O}(q\log n)$.

Tổng độ phức tạp là:

$$
\boxed{\mathcal{O}(n\log n+q\log n)}
$$

Việc sắp xếp một lần rồi thực hiện nhiều truy vấn thường đem lại hiệu quả tốt hơn so với việc duyệt toàn bộ dữ liệu trong từng truy vấn.

Ngược lại, nếu chỉ có một truy vấn trên một dãy chưa được sắp xếp, chi phí sắp xếp có thể khiến cách tìm kiếm tuần tự trở nên phù hợp hơn.

---

## 6. Mở rộng: Tìm kiếm vị trí biên

### 6.1. Một vấn đề khác

Ở phần trước, chúng ta đã biết cách tìm kiếm một giá trị cụ thể trong dãy.

Tuy nhiên, trong thực tế, không phải lúc nào chúng ta cũng cần tìm một giá trị chắc chắn tồn tại.

Đôi khi, đề bài yêu cầu tìm:

- Phần tử lớn nhất nhỏ hơn $x$.
- Phần tử nhỏ nhất lớn hơn hoặc bằng $x$.
- Phần tử đầu tiên lớn hơn $x$.
- Vị trí xuất hiện đầu tiên của một giá trị.
- Vị trí cuối cùng của một giá trị.

Những yêu cầu này có một điểm chung: chúng ta cần tìm **một vị trí nằm tại ranh giới giữa hai nhóm phần tử có tính chất khác nhau**.

Để giải quyết, chúng ta có thể tiếp tục sử dụng tìm kiếm nhị phân nhưng thay đổi cách duy trì hai biến $l,r$.

Trong phần này, chúng ta sẽ tìm hiểu cách tìm kiếm biên bằng hai mốc trái và phải.

### 6.2. Ví dụ: Tìm phần tử lớn nhất nhỏ hơn $6$

Cho dãy đã được sắp xếp:

$$
1,\ 3,\ 6,\ 8,\ 9
$$

Yêu cầu tìm phần tử lớn nhất nhỏ hơn $6$.

Cần phân biệt rằng chúng ta không tìm phần tử đầu tiên nhỏ hơn $6$, mà tìm phần tử nằm xa nhất về phía bên phải nhưng vẫn nhỏ hơn $6$.

Kết quả mong muốn là:

$$
3
$$

Nếu biểu diễn bằng vị trí:

| Vị trí | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| Giá trị | 1 | 3 | 6 | 8 | 9 |
| Trạng thái | Nhỏ hơn 6 | Nhỏ hơn 6 | Từ 6 trở lên | Từ 6 trở lên | Từ 6 trở lên |

Chúng ta nhận thấy dãy có thể được chia thành hai phần:

- Các phần tử nhỏ hơn $6$.
- Các phần tử lớn hơn hoặc bằng $6$.

Tất cả những phần tử thuộc nhóm thứ nhất đều nằm bên trái nhóm thứ hai.

Vì vậy, thay vì tìm kiếm trực tiếp giá trị $3$, chúng ta có thể tìm vị trí chuyển tiếp giữa hai nhóm.

### 6.3. Duy trì hai vị trí $l$ và $r$

Chúng ta sử dụng hai biến:

- $l$: vị trí cuối cùng đã biết có giá trị nhỏ hơn $x$.
- $r$: vị trí đầu tiên đã biết có giá trị lớn hơn hoặc bằng $x$.

Trong quá trình tìm kiếm, hai vị trí này luôn nằm ở hai phía của ranh giới cần tìm.

Ví dụ, với dãy:

$$
1,\ 3,\ 6,\ 8,\ 9
$$

và $x=6$, kết quả cuối cùng phải là:

| Giá trị | 1 | 3 | 6 | 8 | 9 |
|---|---:|---:|---:|---:|---:|
| Vị trí | 1 | $l$ | $r$ | 4 | 5 |

Khi đó:

$$
l=2,\qquad r=3
$$

Ta có:

$$
a_l=3<6
$$

và:

$$
a_r=6\ge6
$$

Như vậy, $l$ chính là vị trí của phần tử lớn nhất nhỏ hơn $6$.

Còn $r$ là vị trí của phần tử nhỏ nhất lớn hơn hoặc bằng $6$.

### 6.4. Khởi tạo hai vị trí như thế nào?

Đây là điểm quan trọng khi cài đặt cách tìm kiếm này.

Nếu chúng ta khởi tạo:

$$
l=1,\qquad r=n
$$

thì có thể xảy ra trường hợp không tồn tại phần tử nhỏ hơn $x$.

Ví dụ, xét dãy chỉ có một phần tử:

$$
6
$$

Chúng ta cần tìm phần tử lớn nhất nhỏ hơn $6$, nhưng trong dãy không có phần tử nào thỏa mãn.

Nếu mặc định vị trí $l$ là kết quả, chúng ta sẽ nhận được một kết quả không hợp lệ.

Vì vậy, chúng ta cần bổ sung hai vị trí giả lập:

$$
\boxed{l=0,\qquad r=n+1}
$$

Trong đó:

- Vị trí $0$ được xem như một phần tử có giá trị nhỏ hơn mọi giá trị cần tìm.
- Vị trí $n+1$ được xem như một phần tử có giá trị lớn hơn hoặc bằng mọi giá trị cần tìm.

Đây chỉ là hai mốc dùng trong lập luận, không phải những phần tử thực sự tồn tại trong mảng.

Chúng ta có thể hiểu rằng:

$$
l=0
$$

đảm bảo luôn có một mốc phía bên trái mang tính chất nhỏ hơn $x$, còn:

$$
r=n+1
$$

đảm bảo luôn có một mốc phía bên phải mang tính chất lớn hơn hoặc bằng $x$.

### 6.5. Quá trình cập nhật

Trong cách tìm kiếm này, chúng ta vẫn chọn phần tử ở giữa:

$$
m=l+\left\lfloor\frac{r-l}{2}\right\rfloor
$$

Sau đó, chỉ cần xét hai trường hợp.

**Trường hợp 1:**

$$
a_m<x
$$

Điều này có nghĩa là vị trí $m$ vẫn thuộc nhóm các phần tử nhỏ hơn $x$.

Do chúng ta cần tìm vị trí cuối cùng thuộc nhóm này, chúng ta có thể cập nhật:

$$
l=m
$$

**Trường hợp 2:**

$$
a_m\ge x
$$

Khi đó, vị trí $m$ thuộc nhóm các phần tử lớn hơn hoặc bằng $x$.

Chúng ta cập nhật:

$$
r=m
$$

Điểm khác biệt so với phần tìm kiếm chính xác là:

- $l$ không còn được cập nhật thành $m+1$.
- $r$ không còn được cập nhật thành $m-1$.

Thay vào đó, chúng ta giữ nguyên vị trí $m$ vào một trong hai mốc vì chính $m$ có thể là vị trí biên mà chúng ta cần tìm.

### 6.6. Khi nào kết thúc?

Chúng ta tiếp tục cập nhật cho đến khi:

$$
\boxed{r-l=1}
$$

Điều này có nghĩa là hai vị trí $l,r$ đã đứng cạnh nhau.

Không còn vị trí nào nằm giữa chúng, nên ranh giới cần tìm đã được xác định chính xác.

Khi đó:

- $l$ là vị trí cuối cùng thỏa mãn $a_l<x$.
- $r$ là vị trí đầu tiên thỏa mãn $a_r\ge x$.

Do đó, nếu yêu cầu tìm phần tử lớn nhất nhỏ hơn $x$, chúng ta trả về $l$.

### 6.7. Cài đặt mẫu

```cpp
int bs(int x, int l, int r)
{
    while (r - l > 1)
    {
        int m = l + (r - l) / 2;

        if (a[m] < x)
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
```

Với mảng được đánh chỉ số từ $1$ đến $n$, chúng ta khởi tạo:

```cpp
l = 0;
r = n + 1;
```

Khi sử dụng cách này, cần đảm bảo mảng đã được sắp xếp tăng dần.

Ngoài ra, hai vị trí $0$ và $n+1$ chỉ là mốc giả lập. Không được truy cập trực tiếp vào `a[0]` hoặc `a[n + 1]`.

Cách cài đặt trên không thực hiện việc tìm kiếm một phần tử cụ thể mà tìm vị trí biên giữa hai nhóm giá trị.

### 6.8. Xử lý trường hợp không tồn tại kết quả

Hãy xét lại ví dụ:

$$
a=[6]
$$

Chúng ta cần tìm phần tử lớn nhất nhỏ hơn $6$.

Khởi tạo:

$$
l=0,\qquad r=2
$$

Vì chỉ có một phần tử nên sau khi kết thúc:

$$
l=0,\qquad r=1
$$

Điều này có nghĩa là không có vị trí thực tế nào thỏa mãn điều kiện nhỏ hơn $6$.

Vì vậy, chúng ta cần kiểm tra:

$$
\boxed{l=0}
$$

Nếu $l=0$, không tồn tại phần tử nhỏ hơn $x$.

Tương tự, nếu tất cả phần tử đều nhỏ hơn $x$, kết quả sẽ là:

$$
l=n,\qquad r=n+1
$$

Khi đó, không tồn tại phần tử nào lớn hơn hoặc bằng $x$.

Do đó, việc kiểm tra kết quả cần dựa trên hai mốc giả lập, không phải dựa trên việc hai biến $l,r$ có thay đổi trong quá trình chạy hay không.

### 6.9. Mở rộng: Tìm phần tử đầu tiên lớn hơn hoặc bằng $x$

Sau khi đã hiểu cách tìm phần tử lớn nhất nhỏ hơn $x$, chúng ta có thể dễ dàng tìm phần tử đầu tiên lớn hơn hoặc bằng $x$.

Với cách khởi tạo:

$$
l=0,\qquad r=n+1
$$

và duy trì:

$$
a_l<x,\qquad a_r\ge x
$$

khi kết thúc:

$$
r-l=1
$$

thì $r$ chính là vị trí đầu tiên có giá trị lớn hơn hoặc bằng $x$.

Vì vậy, chúng ta chỉ cần trả về:

$$
\boxed{r}
$$

Nếu:

$$
r=n+1
$$

thì không tồn tại phần tử nào lớn hơn hoặc bằng $x$.

Tương tự, nếu muốn tìm phần tử đầu tiên lớn hơn $x$, chúng ta chỉ cần thay đổi điều kiện phân chia hai nhóm:

- Nhóm thứ nhất: $a_i\le x$.
- Nhóm thứ hai: $a_i>x$.

Điều này cho thấy tìm kiếm nhị phân không chỉ dùng để tìm một giá trị mà còn có thể tìm nhiều loại vị trí biên khác nhau.

---

## 7. Mở rộng: Tìm kiếm nhị phân trên đáp án

### 7.1. Một hướng ứng dụng khác

Ở những phần trước, chúng ta tìm kiếm một giá trị trong một dãy đã được sắp xếp.

Tuy nhiên, tìm kiếm nhị phân còn có thể được sử dụng trong những bài toán mà chúng ta không tìm kiếm trực tiếp trên dữ liệu.

Cụ thể, có những bài toán yêu cầu tìm một đáp án tối ưu, nhưng việc tính trực tiếp đáp án đó lại rất khó.

Trong khi đó, việc kiểm tra một giá trị có thể là đáp án hợp lệ hay không lại tương đối đơn giản.

Đây chính là cơ sở của kỹ thuật **tìm kiếm nhị phân trên đáp án**.

Ý tưởng chung là:

Thay vì cố gắng tìm trực tiếp đáp án tối ưu, chúng ta thử một giá trị $x$ và kiểm tra xem có thể xây dựng được một lời giải thỏa mãn điều kiện với giá trị đó hay không.

Nếu tính chất kiểm tra có một quy luật đơn điệu, chúng ta có thể sử dụng tìm kiếm nhị phân để tìm đáp án.

### 7.2. Tính chất đơn điệu

Đây là điều kiện quan trọng nhất để áp dụng kỹ thuật tìm kiếm nhị phân trên đáp án.

Giả sử chúng ta xây dựng một hàm kiểm tra:

$$
check(x)
$$

Trong đó:

- `check(x) = true` nếu giá trị $x$ thỏa mãn điều kiện.
- `check(x) = false` nếu giá trị $x$ không thỏa mãn điều kiện.

Để sử dụng tìm kiếm nhị phân, chúng ta cần tính chất đơn điệu.

Một trường hợp phổ biến là:

$$
\underbrace{false,\ false,\ldots,false}_{\text{Không thỏa mãn}},
\underbrace{true,\ true,\ldots,true}_{\text{Thỏa mãn}}
$$

Điều này có nghĩa là khi một giá trị đã thỏa mãn điều kiện, mọi giá trị lớn hơn nó cũng thỏa mãn.

Khi đó, đáp án cần tìm chính là giá trị `true` đầu tiên.

Chúng ta có thể sử dụng tìm kiếm nhị phân để xác định ranh giới giữa hai nhóm.

Một trường hợp khác có thể có dạng:

$$
true,\ true,\ldots,true,\ false,\ false,\ldots,false
$$

Khi đó, chúng ta tìm giá trị `true` cuối cùng.

Điểm quan trọng không phải là hàm kiểm tra phải tăng hay giảm theo một hướng cố định, mà là kết quả của nó phải có tính đơn điệu.

### 7.3. Ví dụ: CSES - Array Division

Đề bài: [CSES - Array Division](https://cses.fi/problemset/task/1085)

Lời giải mẫu: [Tại đây](../editorials/vnmcoi0047.md).

---

## 8. Tổng kết

### 8.1. Ba cách sử dụng tìm kiếm nhị phân

Qua các phần trên, chúng ta có thể thấy tìm kiếm nhị phân không chỉ giới hạn ở việc tìm kiếm một giá trị cụ thể trong một dãy đã sắp xếp.

Có ba hướng ứng dụng quan trọng:

**Thứ nhất: Tìm kiếm một giá trị cụ thể.**

Chúng ta so sánh phần tử ở giữa với giá trị cần tìm, sau đó loại bỏ một nửa đoạn không thể chứa kết quả.

**Thứ hai: Tìm kiếm vị trí biên.**

Thay vì tìm một giá trị cụ thể, chúng ta xác định vị trí chuyển tiếp giữa hai nhóm phần tử có tính chất khác nhau.

**Thứ ba: Tìm kiếm nhị phân trên đáp án.**

Chúng ta xây dựng một hàm kiểm tra tính hợp lệ của đáp án, sau đó khai thác tính đơn điệu của hàm đó để tìm giá trị tối ưu.

### 8.2. Điều kiện để sử dụng tìm kiếm nhị phân

Một trong những điều quan trọng nhất là phải xác định được tính chất đơn điệu mà thuật toán có thể khai thác.

Đối với tìm kiếm trên mảng, dữ liệu cần được sắp xếp theo thứ tự phù hợp với phép so sánh.

Đối với tìm kiếm trên đáp án, hàm kiểm tra phải có kết quả đơn điệu theo miền giá trị đang xét.

Chúng ta không thể áp dụng tìm kiếm nhị phân một cách tùy ý chỉ vì bài toán có một dãy số hoặc một tập hợp giá trị.

Nếu không tồn tại tính chất cho phép loại bỏ một phía sau mỗi lần kiểm tra, thuật toán có thể đưa ra kết quả sai.

### 8.3. Các câu hỏi cần đặt ra khi gặp một bài toán tìm kiếm nhị phân

Khi giải quyết một bài toán mới, hãy thử trả lời những câu hỏi sau:

1. **Miền tìm kiếm là gì?** Chúng ta đang tìm kiếm trên vị trí của một mảng hay trên miền giá trị của đáp án?
2. **Tính chất đơn điệu nằm ở đâu?** Điều gì cho phép chúng ta loại bỏ một phía sau mỗi lần kiểm tra?
3. **Cần tìm phần tử hay tìm vị trí biên?** Kết quả là một giá trị cụ thể, phần tử đầu tiên thỏa mãn hay phần tử cuối cùng thỏa mãn?
4. **Hai đầu mút có ý nghĩa gì?** Chúng đại diện cho những vị trí thực tế hay chỉ là các mốc dùng để duy trì tính chất cần thiết?
5. **Điều kiện dừng là gì?** Chúng ta dừng khi tìm thấy phần tử, khi đoạn tìm kiếm rỗng hay khi hai mốc biên đứng cạnh nhau?
6. **Độ phức tạp có đáp ứng giới hạn không?** Cần tính cả chi phí của hàm kiểm tra nếu sử dụng tìm kiếm nhị phân trên đáp án.

### 8.4. Kết luận

Tìm kiếm nhị phân là một kỹ thuật quan trọng trong lập trình thi đấu vì khả năng giảm nhanh miền tìm kiếm sau mỗi lần so sánh.

Tuy nhiên, điều quan trọng không chỉ nằm ở việc ghi nhớ công thức lấy phần tử ở giữa hay cách cập nhật hai biến $l,r$.

Chúng ta cần hiểu rõ tính chất nào cho phép loại bỏ một phần dữ liệu và tại sao phần bị loại bỏ chắc chắn không chứa đáp án.

Khi nắm được bản chất đó, chúng ta có thể mở rộng tìm kiếm nhị phân từ việc tìm kiếm một giá trị trong mảng sang tìm kiếm vị trí biên và giải quyết những bài toán tối ưu phức tạp hơn.

Đây chính là giá trị quan trọng nhất của kỹ thuật tìm kiếm nhị phân.

---

## Nguồn tham khảo

- [VNOI - Tìm kiếm nhị phân](https://wiki.vnoi.info/algo/basic/Binary-Search).
- [YugiHacker - Tìm kiếm nhị phân](https://youtu.be/i545BRUwisw?si=-qt4oLkb7UZaG-7u).
