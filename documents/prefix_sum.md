# Tổng tiền tố

## 1. Bài toán ban đầu

### 1.1. Đặt vấn đề

Giả sử chúng ta có một dãy gồm $n$ phần tử:

$$
a_1,a_2,\ldots,a_n
$$

Nhiệm vụ là trả lời $q$ truy vấn. Mỗi truy vấn có dạng:

$$
l,\ r
$$

Trong đó, chúng ta cần tính tổng các phần tử nằm trong đoạn từ vị trí $l$ đến vị trí $r$.

Nói cách khác, kết quả của mỗi truy vấn là:

$$
a_l+a_{l+1}+\cdots+a_r
$$

Đây là một dạng bài toán rất phổ biến trong lập trình thi đấu.

Điểm cần chú ý là chúng ta không chỉ cần tính tổng một đoạn duy nhất, mà phải trả lời nhiều truy vấn khác nhau trên cùng một dãy.

Vì vậy, nếu mỗi lần truy vấn chúng ta đều tính lại từ đầu, chương trình có thể thực hiện rất nhiều phép tính lặp lại không cần thiết.

### 1.2. Lời giải trực tiếp

Một cách tiếp cận đơn giản nhất là thực hiện đúng theo yêu cầu của đề bài.

Với mỗi truy vấn $(l,r)$, chúng ta duyệt tất cả các phần tử từ vị trí $l$ đến vị trí $r$, sau đó cộng chúng lại.

Ví dụ, xét dãy:

$$
2,\ 4,\ 1,\ 7,\ 3
$$

Nếu truy vấn yêu cầu tính tổng đoạn $[2,4]$, chúng ta thực hiện:

$$
4+1+7=12
$$

Cách làm này hoàn toàn chính xác và không cần xử lý dữ liệu trước.

Tuy nhiên, có một vấn đề xuất hiện.

Nếu mỗi truy vấn yêu cầu tính tổng của gần như toàn bộ dãy, chúng ta sẽ phải duyệt lại rất nhiều phần tử đã từng được tính ở những truy vấn trước đó.

### 1.3. Phân tích độ phức tạp

Với một truy vấn $(l,r)$, số lượng phần tử cần duyệt là:

$$
r-l+1
$$

Trong trường hợp xấu nhất, truy vấn có thể yêu cầu tính tổng toàn bộ dãy. Khi đó, chúng ta phải duyệt $n$ phần tử.

Vì có $q$ truy vấn, độ phức tạp thời gian trong trường hợp xấu nhất là:

$$
\boxed{O(qn)}
$$

Ví dụ, nếu:

$$
n=10^5,\qquad q=10^5
$$

thì số lượng phép cộng có thể lên đến:

$$
10^5\times10^5=10^{10}
$$

Đây là một lượng thao tác rất lớn và thường không thể đáp ứng giới hạn thời gian của bài toán.

Vấn đề ở đây là chúng ta đang tính toán lại những phần dữ liệu đã được xử lý trước đó.

Vậy có cách nào lưu trữ kết quả trung gian để những truy vấn sau có thể sử dụng lại hay không?

---

## 2. Tư tưởng tổng tiền tố

### 2.1. Quan sát một tính chất đặc biệt

Thay vì mỗi lần truy vấn đều tính lại tổng của đoạn $[l,r]$, chúng ta có thể tính trước tổng của một số đoạn đặc biệt.

Cụ thể, hãy xét những đoạn bắt đầu từ vị trí đầu tiên của dãy:

$$
[1,1],\ [1,2],\ [1,3],\ldots,[1,n]
$$

Chúng ta định nghĩa:

$$
pref[i]=a_1+a_2+\cdots+a_i
$$

Trong đó, $pref[i]$ là tổng của tất cả phần tử từ vị trí $1$ đến vị trí $i$.

Mảng này được gọi là **mảng tổng tiền tố**.

Ngoài ra, chúng ta quy ước:

$$
\boxed{pref[0]=0}
$$

Việc sử dụng giá trị ban đầu bằng $0$ giúp công thức tính tổng trở nên thống nhất, kể cả khi đoạn truy vấn bắt đầu từ vị trí $1$.

### 2.2. Cách xây dựng mảng tổng tiền tố

Từ định nghĩa:

$$
pref[i]=a_1+a_2+\cdots+a_i
$$

Chúng ta có thể tách tổng này thành hai phần:

$$
pref[i]=(a_1+a_2+\cdots+a_{i-1})+a_i
$$

Mà theo định nghĩa:

$$
a_1+a_2+\cdots+a_{i-1}=pref[i-1]
$$

Vậy chúng ta thu được công thức:

$$
\boxed{pref[i]=pref[i-1]+a[i]}
$$

Đây là công thức quan trọng nhất để xây dựng mảng tổng tiền tố.

Chúng ta chỉ cần duyệt từ trái sang phải. Mỗi phần tử mới được tính bằng tổng tiền tố trước đó cộng với giá trị tại vị trí hiện tại.

Ví dụ, xét dãy:

$$
a=[2,\ 4,\ 1,\ 7,\ 3]
$$

Ban đầu:

$$
pref[0]=0
$$

Lần lượt tính các giá trị:

$$
pref[1]=0+2=2
$$

$$
pref[2]=2+4=6
$$

$$
pref[3]=6+1=7
$$

$$
pref[4]=7+7=14
$$

$$
pref[5]=14+3=17
$$

Ta thu được:

| Vị trí | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| Giá trị $a[i]$ | - | 2 | 4 | 1 | 7 | 3 |
| Tổng tiền tố $pref[i]$ | 0 | 2 | 6 | 7 | 14 | 17 |

### 2.3. Tại sao tổng tiền tố giúp trả lời truy vấn nhanh hơn?

Đây là phần quan trọng nhất của kỹ thuật tổng tiền tố.

Giả sử đề bài yêu cầu tính tổng đoạn:

$$
[l,r]
$$

Theo định nghĩa, tổng cần tìm là:

$$
a_l+a_{l+1}+\cdots+a_r
$$

Chúng ta nhận thấy tổng tiền tố tại vị trí $r$ chứa tất cả các phần tử từ vị trí $1$ đến $r$:

$$
pref[r]=a_1+a_2+\cdots+a_{l-1}+a_l+\cdots+a_r
$$

Trong khi đó, tổng tiền tố tại vị trí $l-1$ chỉ chứa các phần tử nằm trước đoạn cần tìm:

$$
pref[l-1]=a_1+a_2+\cdots+a_{l-1}
$$

Nếu lấy tổng thứ nhất trừ đi tổng thứ hai, toàn bộ những phần tử nằm trước vị trí $l$ sẽ bị triệt tiêu.

Khi đó, chúng ta chỉ còn lại:

$$
a_l+a_{l+1}+\cdots+a_r
$$

Vì vậy, công thức tính tổng đoạn bất kỳ là:

$$
\boxed{sum(l,r)=pref[r]-pref[l-1]}
$$

Đây chính là tính chất giúp tổng tiền tố giải quyết bài toán hiệu quả.

Thay vì duyệt lại toàn bộ đoạn $[l,r]$, chúng ta chỉ cần thực hiện một phép trừ giữa hai giá trị đã được tính trước.

### 2.4. Minh họa truy vấn

Xét lại dãy:

$$
a=[2,\ 4,\ 1,\ 7,\ 3]
$$

Mảng tổng tiền tố tương ứng:

$$
pref=[0,\ 2,\ 6,\ 7,\ 14,\ 17]
$$

Giả sử chúng ta cần tính tổng đoạn:

$$
[2,4]
$$

Theo công thức:

$$
sum(2,4)=pref[4]-pref[1]
$$

Thay các giá trị đã tính:

$$
=14-2
$$

Do đó:

$$
\boxed{sum(2,4)=12}
$$

Kết quả này tương ứng với:

$$
4+1+7=12
$$

Như vậy, chúng ta không cần truy cập lại từng phần tử trong đoạn cần tính.

### 2.5. Cài đặt

Đầu tiên, chúng ta xây dựng mảng tổng tiền tố:

```cpp
pref[0] = 0;

for (int i = 1; i <= n; ++i) {
    pref[i] = pref[i - 1] + a[i];
}
```

Với `a[i]` là giá trị của phần tử tại vị trí $i$, còn `pref[i]` là tổng tiền tố từ vị trí $1$ đến $i$.

Sau đó, khi thực hiện truy vấn:

```cpp
while (q--) {
    int l, r;
    cin >> l >> r;

    cout << pref[r] - pref[l - 1] << '\n';
}
```

Mỗi truy vấn chỉ cần lấy:

$$
pref[r]-pref[l-1]
$$

Do đó, chúng ta có thể trả lời mỗi truy vấn mà không cần duyệt lại đoạn dữ liệu.

### 2.6. Phân tích độ phức tạp

Chúng ta chia quá trình xử lý thành hai phần.

**Thứ nhất: Xây dựng mảng tổng tiền tố.**

Chúng ta duyệt qua $n$ phần tử, mỗi phần tử chỉ cần một phép cộng.

Do đó:

$$
O(n)
$$

**Thứ hai: Thực hiện truy vấn.**

Mỗi truy vấn chỉ cần hai lần truy cập mảng và một phép trừ.

Do đó, một truy vấn có độ phức tạp:

$$
O(1)
$$

Với $q$ truy vấn, tổng thời gian dành cho việc trả lời là:

$$
O(q)
$$

Vì vậy, tổng độ phức tạp thời gian của toàn bộ thuật toán là:

$$
\boxed{O(n+q)}
$$

Về bộ nhớ, chúng ta cần lưu trữ mảng tổng tiền tố gồm $n+1$ phần tử:

$$
\boxed{O(n)}
$$

### 2.7. Khi nào nên sử dụng tổng tiền tố?

Tổng tiền tố đặc biệt hữu ích khi:

- Dữ liệu ban đầu không thay đổi.
- Có nhiều truy vấn tính tổng trên các đoạn liên tiếp.
- Mỗi truy vấn cần được trả lời nhanh.

Tuy nhiên, cần chú ý rằng sau khi xây dựng mảng tổng tiền tố, nếu chúng ta thay đổi một phần tử trong mảng ban đầu thì các giá trị tổng tiền tố phía sau cũng có thể thay đổi.

Do đó, phương pháp này không phù hợp nếu đề bài yêu cầu cập nhật phần tử liên tục và vẫn cần trả lời truy vấn nhanh.

Trong những trường hợp như vậy, chúng ta có thể cần những cấu trúc dữ liệu khác.

---

## 3. Mảng hiệu

### 3.1. Bài toán ban đầu

Ở phần trước, chúng ta đã sử dụng tổng tiền tố để trả lời các truy vấn tính tổng đoạn một cách nhanh chóng.

Bây giờ, hãy xét một bài toán có yêu cầu ngược lại.

Ban đầu, chúng ta có một mảng gồm $n$ phần tử, tất cả đều có giá trị bằng $0$.

Có $q$ truy vấn, mỗi truy vấn có dạng:

$$
l,\ r,\ x
$$

Ý nghĩa của truy vấn là tăng tất cả các phần tử trong đoạn $[l,r]$ thêm $x$ đơn vị.

Nhiệm vụ của chúng ta là xác định giá trị của toàn bộ mảng sau khi thực hiện tất cả các truy vấn.

Ví dụ, nếu mảng ban đầu là:

$$
[0,\ 0,\ 0,\ 0,\ 0]
$$

và chúng ta thực hiện thao tác tăng đoạn $[2,4]$ thêm $3$, kết quả sẽ là:

$$
[0,\ 3,\ 3,\ 3,\ 0]
$$

Nếu tiếp tục tăng đoạn $[3,5]$ thêm $2$, mảng trở thành:

$$
[0,\ 3,\ 5,\ 5,\ 2]
$$

Chúng ta cần tìm một cách xử lý hiệu quả khi số lượng truy vấn lớn.

### 3.2. Lời giải trực tiếp

Một cách tiếp cận đơn giản là thực hiện đúng theo yêu cầu của từng truy vấn.

Với mỗi truy vấn $(l,r,x)$, chúng ta duyệt toàn bộ đoạn $[l,r]$ và tăng từng phần tử thêm $x$.

Ví dụ:

```cpp
for (int i = l; i <= r; ++i) {
    a[i] += x;
}
```

Trong trường hợp xấu nhất, mỗi truy vấn có thể yêu cầu cập nhật toàn bộ $n$ phần tử.

Vì vậy, nếu có $q$ truy vấn, độ phức tạp thời gian là:

$$
\boxed{O(qn)}
$$

Khi $n$ và $q$ lớn, cách làm này có thể không đáp ứng được giới hạn thời gian.

Vậy có cách nào thực hiện một thao tác trên toàn bộ đoạn $[l,r]$ mà không cần duyệt từng phần tử hay không?

### 3.3. Quan sát mối quan hệ giữa mảng ban đầu và tổng tiền tố

Để tìm ra hướng giải quyết, chúng ta hãy quay lại tính chất của mảng tổng tiền tố.

Giả sử chúng ta có mảng:

$$
a=[1,\ 2,\ 3,\ 4,\ 5]
$$

Mảng tổng tiền tố tương ứng là:

$$
pref=[1,\ 3,\ 6,\ 10,\ 15]
$$

Bây giờ, giả sử chúng ta tăng phần tử tại vị trí $3$ thêm $1$ đơn vị.

Mảng ban đầu trở thành:

$$
a=[1,\ 2,\ 4,\ 4,\ 5]
$$

Mảng tổng tiền tố mới là:

$$
pref=[1,\ 3,\ 7,\ 11,\ 16]
$$

Chúng ta nhận thấy:

- Các tổng tiền tố từ vị trí $1$ đến $2$ không thay đổi.
- Các tổng tiền tố từ vị trí $3$ trở đi đều tăng thêm $1$.

Tại sao lại có tính chất này?

Bởi vì mỗi tổng tiền tố tại vị trí $i$ được tính bằng:

$$
pref[i]=a_1+a_2+\cdots+a_i
$$

Khi $a_3$ tăng thêm $1$, mọi tổng tiền tố có chứa $a_3$ đều phải tăng thêm $1$.

Do đó, các giá trị:

$$
pref[3],\ pref[4],\ldots,pref[n]
$$

đều tăng thêm $1$.

Đây là một quan sát quan trọng: **Thay đổi một phần tử trong mảng ban đầu sẽ làm thay đổi một đoạn liên tiếp các giá trị trong mảng tổng tiền tố.**

Tuy nhiên, nếu chúng ta chỉ quan tâm đến việc tăng một đoạn trong mảng ban đầu, chúng ta có thể khai thác quan sát này theo một cách khác.

### 3.4. Quan sát hai vị trí biên

Giả sử chúng ta cần tăng toàn bộ đoạn:

$$
[l,r]
$$

thêm $x$ đơn vị.

Những phần tử bị thay đổi là:

$$
a_l,\ a_{l+1},\ldots,a_r
$$

Các phần tử trước $l$ không thay đổi.

Các phần tử sau $r$ cũng không thay đổi.

Điều này gợi ý rằng thay vì thực hiện phép cộng trên từng phần tử, chúng ta chỉ cần ghi nhận:

- Tại vị trí $l$, bắt đầu tăng thêm $x$.
- Tại vị trí $r+1$, kết thúc việc tăng thêm $x$.

Nói cách khác, chúng ta thực hiện hai thao tác:

$$
\boxed{diff[l]\mathrel{+}=x}
$$

$$
\boxed{diff[r+1]\mathrel{-}=x}
$$

Ở đây, `diff[]` là một mảng phụ dùng để lưu lại những thay đổi tại các vị trí biên.

Chúng ta chưa cập nhật trực tiếp mảng ban đầu. Thay vào đó, chỉ ghi nhận những thao tác cần thực hiện.

Sau khi xử lý toàn bộ truy vấn, chúng ta mới khôi phục mảng kết quả.

### 3.5. Tại sao chỉ cần thay đổi hai vị trí?

Đây là phần quan trọng nhất của mảng hiệu.

Để hiểu rõ hơn, chúng ta cần xây dựng mối liên hệ giữa mảng ban đầu và mảng hiệu.

Giả sử mảng ban đầu là:

$$
a_1,a_2,\ldots,a_n
$$

Chúng ta định nghĩa mảng hiệu như sau:

$$
diff[1]=a_1
$$

Với những vị trí còn lại:

$$
diff[i]=a_i-a_{i-1}
$$

Nói cách khác, mỗi phần tử trong mảng hiệu biểu diễn mức thay đổi giữa hai phần tử liên tiếp của mảng ban đầu.

Ví dụ, xét mảng:

$$
a=[1,\ 2,\ 3,\ 4,\ 5]
$$

Mảng hiệu tương ứng là:

$$
diff=[1,\ 1,\ 1,\ 1,\ 1]
$$

Bây giờ, chúng ta cần tăng đoạn $[2,4]$ thêm $3$ đơn vị.

Mảng mới sẽ là:

$$
a'=[1,\ 5,\ 6,\ 7,\ 5]
$$

Mảng hiệu mới:

$$
diff'=[1,\ 4,\ 1,\ 1,\ -2]
$$

So sánh hai mảng hiệu:

| Vị trí | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| Mảng hiệu ban đầu | 1 | 1 | 1 | 1 | 1 |
| Mảng hiệu mới | 1 | 4 | 1 | 1 | -2 |

Chúng ta nhận thấy chỉ có hai vị trí thay đổi:

- Tại vị trí $2$, giá trị tăng thêm $3$.
- Tại vị trí $5$, giá trị giảm đi $3$.

Tại sao lại có hiện tượng này?

**Tại vị trí $l$:**

Giá trị $a_l$ tăng thêm $x$, nhưng phần tử đứng ngay trước nó không thay đổi.

Do đó:

$$
diff[l]=a_l-a_{l-1}
$$

cũng tăng thêm $x$.

**Tại vị trí $r+1$:**

Phần tử $a_{r+1}$ không thay đổi, nhưng phần tử đứng trước nó là $a_r$ đã tăng thêm $x$.

Do đó:

$$
diff[r+1]=a_{r+1}-a_r
$$

sẽ giảm đi $x$.

**Đối với những vị trí nằm bên trong đoạn $[l,r]$:**

Cả hai phần tử liên tiếp đều tăng thêm $x$.

Vì vậy, hiệu giữa chúng không thay đổi:

$$
(a_i+x)-(a_{i-1}+x)=a_i-a_{i-1}
$$

**Đối với những vị trí nằm ngoài đoạn $[l,r]$:**

Các phần tử liên quan không thay đổi, nên giá trị mảng hiệu cũng không thay đổi.

Như vậy, chúng ta đã chứng minh được rằng một thao tác tăng đoạn $[l,r]$ thêm $x$ chỉ cần thực hiện hai cập nhật tại hai vị trí biên:

$$
\boxed{diff[l]\mathrel{+}=x}
$$

$$
\boxed{diff[r+1]\mathrel{-}=x}
$$

Đây chính là tính chất quan trọng của mảng hiệu.

### 3.6. Khôi phục mảng ban đầu từ mảng hiệu

Sau khi xử lý tất cả truy vấn, chúng ta đã có một mảng hiệu ghi nhận toàn bộ những thay đổi cần thực hiện.

Tuy nhiên, đề bài yêu cầu giá trị cuối cùng của từng phần tử trong mảng ban đầu.

Vậy làm thế nào để khôi phục lại mảng?

Từ định nghĩa của mảng hiệu:

$$
diff[1]=a_1
$$

$$
diff[2]=a_2-a_1
$$

$$
diff[3]=a_3-a_2
$$

Tiếp tục như vậy, chúng ta có:

$$
diff[i]=a_i-a_{i-1}
$$

Nếu cộng tất cả các phần tử trong mảng hiệu từ vị trí $1$ đến vị trí $i$, ta được:

$$
diff[1]+diff[2]+\cdots+diff[i]
$$

Thay các giá trị theo định nghĩa:

$$
=a_1+(a_2-a_1)+(a_3-a_2)+\cdots+(a_i-a_{i-1})
$$

Chúng ta nhận thấy các phần tử trung gian sẽ triệt tiêu lẫn nhau.

Kết quả còn lại là:

$$
\boxed{a_i=\sum_{j=1}^{i}diff[j]}
$$

Điều này có nghĩa là chúng ta có thể khôi phục mảng ban đầu bằng cách tính tổng tiền tố trên mảng hiệu.

Đây chính là mối liên hệ quan trọng giữa hai kỹ thuật:

- Mảng hiệu giúp chuyển những thao tác cập nhật cả đoạn thành hai thao tác tại biên.
- Tổng tiền tố giúp khôi phục lại giá trị của từng phần tử từ mảng hiệu.

### 3.7. Minh họa toàn bộ thuật toán

Giả sử ban đầu có $5$ phần tử, tất cả đều bằng $0$.

Chúng ta thực hiện ba truy vấn:

$$
(1,3,2)
$$

$$
(2,5,1)
$$

$$
(3,4,4)
$$

Ý nghĩa lần lượt là:

- Tăng đoạn $[1,3]$ thêm $2$.
- Tăng đoạn $[2,5]$ thêm $1$.
- Tăng đoạn $[3,4]$ thêm $4$.

**Bước 1. Khởi tạo mảng hiệu.**

Vì tất cả phần tử ban đầu đều bằng $0$, nên mảng hiệu cũng được khởi tạo bằng $0$.

$$
diff=[0,\ 0,\ 0,\ 0,\ 0,\ 0]
$$

Chúng ta sử dụng thêm vị trí $n+1$ để thuận tiện khi xử lý những truy vấn kết thúc tại vị trí $n$.

**Bước 2. Xử lý truy vấn thứ nhất.**

Tăng đoạn $[1,3]$ thêm $2$.

Thực hiện:

$$
diff[1]\mathrel{+}=2
$$

$$
diff[4]\mathrel{-}=2
$$

Mảng hiệu:

$$
diff=[2,\ 0,\ 0,\ -2,\ 0,\ 0]
$$

**Bước 3. Xử lý truy vấn thứ hai.**

Tăng đoạn $[2,5]$ thêm $1$.

Thực hiện:

$$
diff[2]\mathrel{+}=1
$$

$$
diff[6]\mathrel{-}=1
$$

Mảng hiệu:

$$
diff=[2,\ 1,\ 0,\ -2,\ 0,\ -1]
$$

**Bước 4. Xử lý truy vấn thứ ba.**

Tăng đoạn $[3,4]$ thêm $4$.

Thực hiện:

$$
diff[3]\mathrel{+}=4
$$

$$
diff[5]\mathrel{-}=4
$$

Mảng hiệu cuối cùng:

$$
diff=[2,\ 1,\ 4,\ -2,\ -4,\ -1]
$$

**Bước 5. Khôi phục mảng kết quả.**

Bây giờ, chúng ta tính tổng tiền tố của mảng hiệu.

| Vị trí | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| Mảng hiệu | 2 | 1 | 4 | -2 | -4 |
| Tổng tiền tố | 2 | 3 | 7 | 5 | 1 |

Vậy mảng sau khi thực hiện toàn bộ truy vấn là:

$$
\boxed{[2,\ 3,\ 7,\ 5,\ 1]}
$$

Chúng ta có thể kiểm tra lại bằng cách thực hiện trực tiếp từng truy vấn:

Ban đầu:

$$
[0,\ 0,\ 0,\ 0,\ 0]
$$

Sau truy vấn thứ nhất:

$$
[2,\ 2,\ 2,\ 0,\ 0]
$$

Sau truy vấn thứ hai:

$$
[2,\ 3,\ 3,\ 1,\ 1]
$$

Sau truy vấn thứ ba:

$$
[2,\ 3,\ 7,\ 5,\ 1]
$$

Kết quả hoàn toàn trùng khớp.

### 3.8. Cài đặt

Chúng ta sử dụng một mảng phụ `diff` để lưu các thao tác cập nhật.

```cpp
vector<long long> diff(n + 2, 0);

while (q--) {
    int l, r;
    long long x;
    cin >> l >> r >> x;

    diff[l] += x;
    diff[r + 1] -= x;
}
```

Sau khi thực hiện tất cả truy vấn, chúng ta tính tổng tiền tố của mảng hiệu để khôi phục mảng kết quả.

```cpp
long long cur = 0;

for (int i = 1; i <= n; ++i) {
    cur += diff[i];
    a[i] = cur;
}
```

Trong đó, `cur` lưu tổng tiền tố hiện tại của mảng hiệu, tương ứng với giá trị cuối cùng của phần tử $a[i]$.

Nếu chỉ cần in kết quả, chúng ta có thể sử dụng trực tiếp `cur` mà không cần lưu lại toàn bộ mảng $a$.

### 3.9. Phân tích độ phức tạp

Chúng ta chia thuật toán thành hai giai đoạn.

**Thứ nhất: Xử lý các truy vấn.**

Mỗi truy vấn chỉ cần thực hiện hai phép cập nhật:

$$
diff[l]\mathrel{+}=x
$$

$$
diff[r+1]\mathrel{-}=x
$$

Mỗi truy vấn có độ phức tạp:

$$
O(1)
$$

Với $q$ truy vấn, tổng thời gian là:

$$
O(q)
$$

**Thứ hai: Khôi phục mảng kết quả.**

Chúng ta duyệt qua $n$ phần tử để tính tổng tiền tố của mảng hiệu.

Do đó, độ phức tạp là:

$$
O(n)
$$

Tổng độ phức tạp thời gian của thuật toán là:

$$
\boxed{O(n+q)}
$$

Về bộ nhớ, chúng ta cần một mảng phụ có kích thước $n+2$ để lưu những thay đổi tại các vị trí biên.

Do đó:

$$
\boxed{O(n)}
$$

### 3.10. Khi nào nên sử dụng mảng hiệu?

Mảng hiệu đặc biệt hữu ích khi:

- Ban đầu có một mảng cần được cập nhật nhiều lần.
- Mỗi thao tác yêu cầu tăng hoặc giảm một đoạn liên tiếp.
- Chúng ta chỉ cần biết trạng thái cuối cùng của mảng sau khi thực hiện tất cả thao tác.

Thay vì duyệt từng phần tử trong mỗi truy vấn, chúng ta chỉ cần ghi nhận sự thay đổi tại hai vị trí biên.

Tuy nhiên, cần chú ý rằng phương pháp trên chủ yếu tối ưu cho trường hợp thực hiện nhiều cập nhật trước, sau đó mới khôi phục kết quả.

Nếu đề bài yêu cầu vừa cập nhật các đoạn, vừa truy vấn giá trị của mảng liên tục sau mỗi thao tác, chúng ta có thể cần sử dụng những cấu trúc dữ liệu khác.

---

## 4. Mối liên hệ giữa tổng tiền tố và mảng hiệu

Sau khi tìm hiểu hai kỹ thuật, chúng ta có thể nhận thấy chúng có mối quan hệ rất chặt chẽ.

### 4.1. Tổng tiền tố biến phép tính tổng đoạn thành phép trừ

Với mảng ban đầu $a$, chúng ta định nghĩa:

$$
pref[i]=a_1+a_2+\cdots+a_i
$$

Nhờ đó, tổng của một đoạn bất kỳ có thể được tính bằng:

$$
\boxed{sum(l,r)=pref[r]-pref[l-1]}
$$

Tức là chúng ta sử dụng những kết quả đã tính trước để trả lời truy vấn nhanh hơn.

### 4.2. Mảng hiệu biến cập nhật đoạn thành hai thao tác

Ngược lại, mảng hiệu được định nghĩa bởi:

$$
diff[1]=a_1
$$

$$
diff[i]=a_i-a_{i-1}
$$

Một thao tác tăng đoạn $[l,r]$ thêm $x$ chỉ cần thực hiện:

$$
diff[l]\mathrel{+}=x
$$

$$
diff[r+1]\mathrel{-}=x
$$

Sau đó, chúng ta khôi phục mảng ban đầu bằng cách tính tổng tiền tố của mảng hiệu:

$$
\boxed{a_i=\sum_{j=1}^{i}diff[j]}
$$

### 4.3. Bản chất chung

Có thể xem tổng tiền tố và mảng hiệu là hai phép biến đổi có quan hệ ngược nhau:

- Từ mảng ban đầu, tính tổng tiền tố để biết tổng của mọi đoạn bắt đầu tại vị trí $1$.
- Từ mảng hiệu, tính tổng tiền tố để khôi phục giá trị của từng phần tử.
- Mảng hiệu cho phép ghi nhận những thay đổi trên cả đoạn chỉ bằng hai thao tác tại biên.

Đây là hai kỹ thuật nền tảng và thường xuất hiện trong nhiều bài toán liên quan đến mảng, truy vấn đoạn và cập nhật đoạn.

Điều quan trọng không chỉ là ghi nhớ công thức, mà còn phải hiểu tại sao phép trừ giữa hai tổng tiền tố có thể loại bỏ phần dữ liệu không cần thiết và tại sao hai thay đổi tại biên có thể biểu diễn một thao tác trên toàn bộ đoạn.

Khi nắm được những tính chất này, chúng ta có thể vận dụng linh hoạt hai kỹ thuật để giải quyết những bài toán phức tạp hơn.