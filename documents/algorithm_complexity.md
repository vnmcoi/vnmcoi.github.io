# Độ phức tạp thuật toán

## 1. Độ phức tạp thuật toán là gì?

### 1.1. Tại sao cần quan tâm đến độ phức tạp?

Khi chúng ta viết một chương trình, máy tính cần thực hiện các phép tính và thao tác tương ứng với những câu lệnh được viết trong chương trình đó.

Bộ xử lý trung tâm (CPU) là bộ phận chịu trách nhiệm thực hiện các chỉ thị của chương trình. Tuy nhiên, một chương trình không phải lúc nào cũng chạy trong cùng một khoảng thời gian.

Thời gian thực thi có thể phụ thuộc vào nhiều yếu tố, chẳng hạn:

- Số lượng dữ liệu đầu vào.
- Cách tổ chức và xử lý dữ liệu.
- Thuật toán được sử dụng.
- Khả năng xử lý của bộ xử lý.
- Ngôn ngữ lập trình và cách trình biên dịch tối ưu chương trình.
- Cách truy cập bộ nhớ.

Trong lập trình thi đấu, mỗi bài toán thường quy định một giới hạn thời gian nhất định.

Ví dụ, nếu một bài toán có giới hạn thời gian là $1$ giây, chương trình của chúng ta phải hoàn thành trong khoảng thời gian đó khi được kiểm tra với dữ liệu đầu vào hợp lệ.

Vậy làm thế nào để biết một thuật toán có thể hoàn thành trong giới hạn thời gian hay không?

Chúng ta không thể chỉ viết chương trình rồi chạy thử với một vài bộ dữ liệu nhỏ để kết luận. Bởi vì khi kích thước dữ liệu tăng lên, thời gian thực thi có thể tăng rất nhanh.

Vì vậy, chúng ta cần một phương pháp để đánh giá mức độ tăng trưởng của tài nguyên mà thuật toán sử dụng.

Đó chính là mục đích của việc phân tích độ phức tạp thuật toán.

### 1.2. Số lượng phép toán và thời gian thực thi

Một cách tiếp cận phổ biến để đánh giá tốc độ của thuật toán là đếm số lượng phép toán mà nó cần thực hiện.

Ví dụ, xét một chương trình chỉ cần thực hiện phép cộng hai số nguyên.

Dù dữ liệu đầu vào thay đổi như thế nào, chương trình vẫn chỉ cần thực hiện một phép cộng.

Ngược lại, nếu chương trình phải duyệt qua toàn bộ một dãy gồm $n$ phần tử, số lượng phép toán cần thực hiện sẽ tăng theo $n$.

Điều này cho thấy kích thước dữ liệu đầu vào có ảnh hưởng trực tiếp đến số lượng phép toán của thuật toán.

Trong thực tế, một quy tắc kinh nghiệm thường được sử dụng trong lập trình thi đấu là:

$$
10^8
$$

phép toán đơn giản có thể được xem là một mức tham khảo cho khoảng $1$ giây thực thi đối với nhiều chương trình được biên dịch bằng C++.

Tuy nhiên, đây chỉ là một ước lượng, không phải một giới hạn chính xác.

Số lượng phép toán thực tế có thể xử lý trong một giây phụ thuộc vào bộ xử lý, trình biên dịch, cách truy cập bộ nhớ và loại phép toán được thực hiện.

Vậy những phép toán mà chúng ta đang đếm thực chất là gì?

Để hiểu rõ hơn, chúng ta cần tìm hiểu sơ lược về cách bộ xử lý thực hiện các thao tác tính toán.

---

## 2. Khối số học và logic (ALU)

### 2.1. Một số thành phần cơ bản của CPU

Trong một mô hình đơn giản về kiến trúc bộ xử lý, chúng ta thường tìm hiểu ba thành phần quan trọng:

- **Khối số học và logic (ALU):** Thực hiện các phép toán số học và logic.
- **Bộ điều khiển (CU):** Điều phối quá trình thực hiện các chỉ thị của chương trình.
- **Các thanh ghi (Register):** Lưu trữ những giá trị mà bộ xử lý cần truy cập nhanh trong quá trình tính toán.

Ba thành phần này phối hợp với nhau để thực hiện các chương trình.

Tuy nhiên, kiến trúc của một bộ xử lý hiện đại còn có nhiều thành phần khác như bộ nhớ đệm, các đơn vị thực thi và hệ thống quản lý dữ liệu. Vì vậy, ba thành phần trên chỉ là mô hình đơn giản giúp chúng ta hình dung quá trình xử lý.

Trong tài liệu này, chúng ta chủ yếu quan tâm đến khối số học và logic vì nó liên quan trực tiếp đến những phép toán thường gặp trong lập trình.

### 2.2. Khối số học và logic thực hiện những gì?

Đúng như tên gọi, khối số học và logic chịu trách nhiệm thực hiện những phép toán thuộc hai nhóm chính.

**Nhóm thứ nhất: Phép toán số học.**

Một số phép toán thường gặp là:

- Phép cộng.
- Phép trừ.
- Phép nhân.
- Phép chia.
- Phép lấy số dư.

**Nhóm thứ hai: Phép toán logic.**

Một số phép toán thường gặp là:

- AND.
- OR.
- NOT.
- Các phép so sánh như nhỏ hơn, lớn hơn, bằng nhau.

Những thao tác này xuất hiện rất thường xuyên trong chương trình C++.

Ví dụ:

```cpp
a = b;
a += b;
c = a + b;
a -= b;
a *= b;
a /= b;
a %= b;
```

Nếu $a,b,c$ là những biến số nguyên có kích thước cố định, chúng ta có thể xem mỗi thao tác trên có độ phức tạp thời gian:

$$
\mathcal{O}(1)
$$

Tuy nhiên, cần hiểu chính xác ý nghĩa của kết quả này.

Xét câu lệnh:

```cpp
c = a + b;
```

Để thực hiện câu lệnh này, máy tính cần đọc các giá trị, thực hiện phép cộng và lưu kết quả vào biến $c$.

Như vậy, trên thực tế có thể có nhiều thao tác máy ở mức thấp hơn được thực hiện.

Nhưng số lượng thao tác đó không phụ thuộc vào kích thước dữ liệu đầu vào $n$.

Vì vậy, chúng ta xem toàn bộ câu lệnh là có độ phức tạp $\mathcal{O}(1)$, chứ không cần phân biệt nó thực hiện một hay hai phép toán.

**Điểm quan trọng:** Độ phức tạp $\mathcal{O}(1)$ không có nghĩa là chương trình chỉ thực hiện đúng một phép toán. Nó có nghĩa là số lượng thao tác cần thực hiện được giới hạn bởi một hằng số, không phụ thuộc vào kích thước đầu vào.

Ngoài ra, mặc dù phép cộng, phép nhân và phép chia đều có thể được xem là $\mathcal{O}(1)$ trong trường hợp làm việc với số nguyên có kích thước cố định, thời gian thực tế để thực hiện chúng không nhất thiết bằng nhau.

Chúng ta cũng cần chú ý rằng nhận xét này không áp dụng trực tiếp cho các số nguyên có độ dài tùy ý. Nếu số lượng chữ số của một số tăng theo kích thước đầu vào, chi phí thực hiện phép toán cũng có thể tăng theo.

### 2.3. Từ phép toán đến độ phức tạp thuật toán

Sau khi hiểu cách một số thao tác cơ bản được thực hiện, chúng ta có thể bắt đầu đánh giá một chương trình bằng cách quan sát số lần thực hiện các thao tác đó.

Ví dụ, xét chương trình:

```cpp
int a = 5;
int b = 10;
int c = a + b;
```

Chương trình thực hiện một số thao tác có số lượng cố định.

Dù chúng ta thay đổi giá trị của $a$ và $b$, số lượng thao tác cần thực hiện vẫn không tăng theo kích thước dữ liệu đầu vào.

Do đó, độ phức tạp thời gian là:

$$
\mathcal{O}(1)
$$

Ngược lại, nếu chúng ta sử dụng một vòng lặp để xử lý $n$ phần tử, số lần thực hiện các thao tác sẽ phụ thuộc vào $n$.

Để biểu diễn sự tăng trưởng này, chúng ta cần sử dụng một ký hiệu toán học đặc biệt: Big-O.

---

## 3. Độ phức tạp Big-O

### 3.1. Big-O là gì?

Big-O là một ký hiệu toán học được sử dụng để mô tả giới hạn tăng trưởng của một hàm khi kích thước đầu vào tăng lên.

Trong phân tích thuật toán, Big-O thường được sử dụng để biểu diễn mức tăng trưởng về tài nguyên mà thuật toán cần sử dụng, chẳng hạn:

- Thời gian thực thi.
- Bộ nhớ sử dụng.

Giả sử số lượng phép toán mà một thuật toán thực hiện phụ thuộc vào kích thước đầu vào $n$.

Chúng ta có thể xây dựng một hàm:

$$
T(n)
$$

Trong đó $T(n)$ biểu diễn số lượng phép toán cần thực hiện khi dữ liệu đầu vào có kích thước $n$.

Ví dụ:

- Một thuật toán thực hiện khoảng $n$ phép toán có thể có $T(n)=n$.
- Một thuật toán thực hiện khoảng $n^2$ phép toán có thể có $T(n)=n^2$.

Thay vì quan tâm đến từng phép toán cụ thể, chúng ta sử dụng Big-O để mô tả xu hướng tăng trưởng của hàm khi $n$ ngày càng lớn.

### 3.2. Tại sao cần sử dụng Big-O?

Trong thực tế, thời gian chạy của một chương trình còn phụ thuộc vào nhiều yếu tố khác nhau.

Ví dụ:

- Hai máy tính có bộ xử lý khác nhau có thể chạy cùng một chương trình với thời gian khác nhau.
- Hai ngôn ngữ lập trình có thể tạo ra những chương trình có tốc độ thực thi khác nhau.
- Hai cách cài đặt cùng một thuật toán có thể có hiệu năng khác nhau.
- Cách truy cập bộ nhớ cũng có thể ảnh hưởng đáng kể đến tốc độ thực thi.

Vì vậy, nếu chỉ sử dụng thời gian chạy thực tế để so sánh hai thuật toán, chúng ta có thể nhận được những kết quả không mang tính tổng quát.

Big-O giúp giải quyết vấn đề này bằng cách tập trung vào mức tăng trưởng của tài nguyên theo kích thước đầu vào.

Có ba lý do chính khiến cách biểu diễn này rất hữu ích.

**Thứ nhất: Không phụ thuộc trực tiếp vào cấu hình máy tính.**

Thay vì quan tâm một thuật toán chạy mất $0.1$ giây trên máy này hay $0.2$ giây trên máy khác, chúng ta quan tâm đến cách số lượng phép toán tăng lên khi kích thước dữ liệu thay đổi.

Điều này giúp đánh giá thuật toán một cách tổng quát hơn.

**Thứ hai: Tập trung vào dữ liệu lớn.**

Một thuật toán có thể chạy rất nhanh với $n=100$, nhưng lại trở nên không khả thi khi $n=10^6$.

Big-O giúp chúng ta dự đoán xu hướng tăng trưởng của thuật toán khi kích thước dữ liệu tăng lên.

**Thứ ba: Bỏ qua những yếu tố không ảnh hưởng đáng kể đến mức tăng trưởng.**

Khi phân tích tiệm cận, chúng ta thường bỏ qua các hệ số nhân và những thành phần có tốc độ tăng trưởng thấp hơn.

Ví dụ:

$$
T(n)=2n+5
$$

Khi $n$ đủ lớn, thành phần $5$ không còn ảnh hưởng đáng kể đến tốc độ tăng trưởng của hàm.

Tương tự, hệ số $2$ cũng không làm thay đổi bản chất tăng trưởng tuyến tính.

Do đó:

$$
\boxed{\mathcal{O}(2n+5)=\mathcal{O}(n)}
$$

Ngược lại, nếu có một thành phần bình phương:

$$
T(n)=n^2+3n+5
$$

thì khi $n$ lớn, thành phần $n^2$ sẽ tăng nhanh hơn nhiều so với $3n$ và $5$.

Vì vậy:

$$
\boxed{\mathcal{O}(n^2+3n+5)=\mathcal{O}(n^2)}
$$

Đây chính là ý nghĩa của việc tập trung vào thành phần tăng trưởng nhanh nhất.

### 3.3. Một số mức độ phức tạp thường gặp

Trong lập trình thi đấu, chúng ta thường gặp những mức độ phức tạp sau:

| Độ phức tạp | Tên gọi | Đặc điểm |
|---|---|---|
| $\mathcal{O}(1)$ | Hằng số | Không tăng theo kích thước đầu vào |
| $\mathcal{O}(\log n)$ | Logarit | Giảm miền xử lý theo một tỷ lệ cố định |
| $\mathcal{O}(n)$ | Tuyến tính | Tăng tỷ lệ thuận với số lượng phần tử |
| $\mathcal{O}(n\log n)$ | Tuyến tính nhân logarit | Thường gặp trong những thuật toán sắp xếp hiệu quả |
| $\mathcal{O}(n^2)$ | Bình phương | Thường xuất hiện khi có hai vòng lặp phụ thuộc vào $n$ |
| $\mathcal{O}(n^3)$ | Lập phương | Có thể xuất hiện khi có ba vòng lặp lồng nhau |
| $\mathcal{O}(2^n)$ | Lũy thừa | Tăng rất nhanh theo số lượng phần tử |
| $\mathcal{O}(n!)$ | Giai thừa | Thường xuất hiện khi xét mọi hoán vị |

Các mức độ phức tạp này giúp chúng ta có cái nhìn ban đầu về khả năng xử lý dữ liệu của một thuật toán.

Tuy nhiên, không thể kết luận một thuật toán có chạy được hay không chỉ dựa vào tên gọi của độ phức tạp. Chúng ta vẫn phải xét giới hạn dữ liệu cụ thể.

---

## 4. Phân tích độ phức tạp thuật toán

Trong phần này, chúng ta sẽ tìm hiểu cách xác định độ phức tạp thông qua những đoạn chương trình thường gặp.

Khi phân tích, chúng ta cần xác định số lần một thao tác được thực hiện và cách số lần đó phụ thuộc vào kích thước dữ liệu đầu vào.

### 4.1. Độ phức tạp hằng số $\mathcal{O}(1)$

Độ phức tạp $\mathcal{O}(1)$ xuất hiện khi số lượng thao tác không phụ thuộc vào kích thước đầu vào.

Ví dụ:

```cpp
a = b;
a += b;
c = a + b;
a -= b;
a *= b;
a /= b;
a %= b;
```

Những thao tác này đều có độ phức tạp:

$$
\mathcal{O}(1)
$$

Nguyên nhân là dù giá trị của các biến thay đổi như thế nào, số lượng thao tác cơ bản cần thực hiện vẫn được giới hạn bởi một hằng số.

Một ví dụ khác:

```cpp
int x = a[5];
int y = x + 10;
```

Nếu truy cập một phần tử trong mảng thông thường, thao tác này cũng có độ phức tạp $\mathcal{O}(1)$.

Cần lưu ý rằng $\mathcal{O}(1)$ không có nghĩa là thời gian thực hiện luôn bằng nhau tuyệt đối. Nó chỉ có nghĩa là thời gian thực hiện không tăng theo kích thước đầu vào.

### 4.2. Độ phức tạp tuyến tính $\mathcal{O}(n)$

Xét đoạn chương trình:

```cpp
for (int i = 1; i <= n; ++i) {
    // thực hiện một số thao tác
}
```

Chúng ta có thể phân tích như sau:

- Ban đầu, $i=1$.
- Sau mỗi lần lặp, $i$ tăng thêm $1$.
- Vòng lặp kết thúc khi $i>n$.

Do đó, thân vòng lặp được thực hiện đúng $n$ lần.

Nếu mỗi lần lặp chỉ thực hiện một số lượng thao tác cố định, tổng số thao tác sẽ tỷ lệ thuận với $n$.

Vì vậy, độ phức tạp là:

$$
\boxed{\mathcal{O}(n)}
$$

Đây được gọi là độ phức tạp tuyến tính.

Một ví dụ quen thuộc là tính tổng của một dãy gồm $n$ phần tử.

Chúng ta phải duyệt qua từng phần tử để cộng vào kết quả, do đó số lần thực hiện phép cộng tỷ lệ thuận với số lượng phần tử.

### 4.3. Hai vòng lặp độc lập

Xét đoạn chương trình:

```cpp
for (int i = 1; i <= n; ++i) {
    // thực hiện một số thao tác
}

for (int i = 1; i <= m; ++i) {
    // thực hiện một số thao tác
}
```

Vòng lặp thứ nhất thực hiện $n$ lần.

Vòng lặp thứ hai thực hiện $m$ lần.

Vì hai vòng lặp được thực hiện lần lượt, tổng số lần lặp là:

$$
n+m
$$

Do đó, độ phức tạp là:

$$
\boxed{\mathcal{O}(n+m)}
$$

Trong một số trường hợp, chúng ta cũng có thể biểu diễn độ phức tạp này dưới dạng:

$$
\mathcal{O}(\max(n,m))
$$

Bởi vì tổng $n+m$ và giá trị lớn hơn trong hai số $n,m$ chỉ khác nhau tối đa một hệ số hằng số.

Tuy nhiên, khi phân tích hai biến đầu vào độc lập, cách viết $\mathcal{O}(n+m)$ thường giúp chúng ta nhìn thấy rõ số lượng công việc của từng vòng lặp hơn.

Ví dụ, nếu:

$$
n=10,\qquad m=10^6
$$

thì phần công việc thứ hai chiếm phần lớn tổng số thao tác.

Ngược lại, nếu cả hai biến đều có giá trị lớn và cùng tăng, chúng ta cần xét cả hai thành phần.

### 4.4. Vòng lặp tăng theo một bước cố định

Xét đoạn chương trình:

```cpp
for (int i = 1; i <= n; i += 2) {
    // thực hiện một số thao tác
}
```

Khác với ví dụ trước, biến $i$ không tăng thêm $1$ mà tăng thêm $2$ sau mỗi lần lặp.

Các giá trị của $i$ lần lượt là:

$$
1,\ 3,\ 5,\ 7,\ldots
$$

Do đó, số lần lặp xấp xỉ:

$$
\frac n2
$$

Tuy nhiên, trong phân tích Big-O, chúng ta bỏ qua hệ số hằng số.

Vì vậy:

$$
\boxed{\mathcal{O}\left(\frac n2\right)=\mathcal{O}(n)}
$$

Điều này có nghĩa là dù mỗi lần tăng $1$, $2$ hay $10$ đơn vị, miễn là bước tăng không phụ thuộc vào $n$, độ phức tạp vẫn là tuyến tính.

Ví dụ tổng quát:

```cpp
for (int i = 1; i <= n; i += k) {
    // thực hiện một số thao tác
}
```

Với $k$ là một hằng số dương, số lần lặp xấp xỉ:

$$
\frac nk
$$

Do đó, độ phức tạp vẫn là:

$$
\mathcal{O}(n)
$$

### 4.5. Vòng lặp nhân hoặc chia theo một tỷ lệ cố định

Đây là một dạng vòng lặp rất quan trọng vì nó thường tạo ra độ phức tạp logarit.

Xét đoạn chương trình:

```cpp
for (int i = 1; i <= n; i *= a) {
    // thực hiện một số thao tác
}
```

Giả sử $a>1$ và là một hằng số.

Các giá trị của $i$ lần lượt là:

$$
1,\ a,\ a^2,\ a^3,\ldots
$$

Sau $k$ lần nhân, chúng ta có:

$$
i=a^k
$$

Vòng lặp kết thúc khi:

$$
a^k>n
$$

Suy ra số lần lặp có độ lớn khoảng:

$$
\log_a n
$$

Vì vậy, độ phức tạp là:

$$
\boxed{\mathcal{O}(\log_a n)}
$$

Do cơ số của logarit chỉ tạo ra một hệ số hằng số, trong phân tích Big-O chúng ta thường viết gọn:

$$
\boxed{\mathcal{O}(\log n)}
$$

Ví dụ:

```cpp
for (int i = 1; i <= n; i *= 2) {
    // thực hiện một số thao tác
}
```

Các giá trị của $i$ lần lượt là:

$$
1,\ 2,\ 4,\ 8,\ 16,\ldots
$$

Nếu $n=16$, vòng lặp chỉ cần thực hiện tại các giá trị:

$$
1,\ 2,\ 4,\ 8,\ 16
$$

Như vậy, chỉ cần một số lần lặp rất nhỏ so với $n$.

Một trường hợp thường gặp khác là:

```cpp
while (n > 0) {
    n /= 2;
}
```

Mỗi lần lặp, giá trị của $n$ giảm đi một nửa.

Vì vậy, độ phức tạp cũng là:

$$
\boxed{\mathcal{O}(\log n)}
$$

**Lưu ý:** Khi phân tích vòng lặp nhân, cần đảm bảo hệ số nhân lớn hơn $1$. Nếu hệ số bằng $1$, vòng lặp có thể không bao giờ kết thúc.

### 4.6. Hệ số hằng số trong vòng lặp

Xét đoạn chương trình:

```cpp
for (int i = 1; i <= 10 * n; ++i) {
    // thực hiện một số thao tác
}
```

Vòng lặp được thực hiện khoảng $10n$ lần.

Do đó, nếu mỗi lần lặp thực hiện một lượng công việc cố định, số lượng thao tác là:

$$
10n
$$

Theo quy tắc của Big-O, chúng ta bỏ qua hệ số hằng số $10$.

Vì vậy:

$$
\boxed{\mathcal{O}(10n)=\mathcal{O}(n)}
$$

Tương tự, những biểu thức như:

$$
\mathcal{O}(100n),\quad \mathcal{O}(1000n)
$$

đều có cùng bậc độ phức tạp là:

$$
\mathcal{O}(n)
$$

Điều này không có nghĩa là các chương trình đó có thời gian thực thi giống nhau. Nó chỉ có nghĩa là chúng có cùng mức tăng trưởng tiệm cận.

### 4.7. Vòng lặp lồng nhau

Một trong những trường hợp quan trọng nhất khi phân tích độ phức tạp là vòng lặp lồng nhau.

Xét đoạn chương trình:

```cpp
for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= n; ++j) {
        // thực hiện một số thao tác
    }
}
```

Chúng ta có hai vòng lặp.

Vòng lặp bên ngoài thực hiện $n$ lần.

Với mỗi lần lặp của vòng bên ngoài, vòng bên trong cũng thực hiện $n$ lần.

Vì vậy, tổng số lần thực hiện thân vòng lặp bên trong là:

$$
n\times n=n^2
$$

Do đó, độ phức tạp là:

$$
\boxed{\mathcal{O}(n^2)}
$$

Đây được gọi là độ phức tạp bậc hai.

Một cách hiểu trực quan là chúng ta đang xét tất cả các cặp $(i,j)$ mà mỗi biến có thể nhận $n$ giá trị khác nhau.

Số lượng cặp có thể tạo thành là:

$$
n^2
$$

**Mở rộng:**

Nếu hai vòng lặp có giới hạn khác nhau:

```cpp
for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= m; ++j) {
        // thực hiện một số thao tác
    }
}
```

Thì:

- Vòng ngoài thực hiện $n$ lần.
- Với mỗi lần của vòng ngoài, vòng trong thực hiện $m$ lần.

Tổng số thao tác là:

$$
n\times m
$$

Do đó:

$$
\boxed{\mathcal{O}(nm)}
$$

Điều này cho thấy chúng ta không nên mặc định mọi vòng lặp lồng nhau đều có độ phức tạp $\mathcal{O}(n^2)$. Cần xác định chính xác giới hạn của từng vòng lặp.

### 4.8. Vòng lặp lồng nhau có giới hạn phụ thuộc vào nhau

Xét đoạn chương trình:

```cpp
for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= i; ++j) {
        // thực hiện một số thao tác
    }
}
```

Khác với ví dụ trước, vòng lặp bên trong không chạy đến $n$ trong mọi trường hợp mà phụ thuộc vào giá trị hiện tại của $i$.

Cụ thể:

- Khi $i=1$, vòng trong chạy $1$ lần.
- Khi $i=2$, vòng trong chạy $2$ lần.
- Khi $i=3$, vòng trong chạy $3$ lần.
- ...
- Khi $i=n$, vòng trong chạy $n$ lần.

Vì vậy, tổng số lần lặp là:

$$
1+2+3+\cdots+n
$$

Đây là tổng của một cấp số cộng.

Ta có công thức:

$$
1+2+\cdots+n=\frac{n(n+1)}{2}
$$

Khai triển:

$$
\frac{n(n+1)}{2}=\frac{n^2+n}{2}
$$

Khi $n$ đủ lớn, thành phần $n^2$ tăng nhanh hơn thành phần $n$.

Do đó, độ phức tạp là:

$$
\boxed{\mathcal{O}(n^2)}
$$

Mặc dù số lần lặp chính xác không phải $n^2$, nhưng mức tăng trưởng của nó vẫn thuộc bậc hai.

### 4.9. Kết hợp nhiều cấu trúc lặp

Chúng ta có thể kết hợp nhiều loại vòng lặp trong cùng một chương trình.

Ví dụ:

```cpp
for (int i = 1; i <= n; ++i) {
    // O(1)
}

for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= n; ++j) {
        // O(1)
    }
}
```

Phần thứ nhất có độ phức tạp:

$$
\mathcal{O}(n)
$$

Phần thứ hai có độ phức tạp:

$$
\mathcal{O}(n^2)
$$

Tổng số thao tác có dạng:

$$
T(n)=n+n^2
$$

Vì $n^2$ tăng nhanh hơn $n$, chúng ta chỉ giữ lại thành phần chi phối tốc độ tăng trưởng.

Do đó:

$$
\boxed{\mathcal{O}(n+n^2)=\mathcal{O}(n^2)}
$$

Một quy tắc hữu ích là:

- Những đoạn chương trình thực hiện lần lượt thường có độ phức tạp bằng tổng độ phức tạp của từng phần.
- Những vòng lặp lồng nhau cần phân tích số lần thực hiện kết hợp giữa các vòng.
- Sau khi có biểu thức tổng, chúng ta giữ lại thành phần tăng trưởng nhanh nhất.

### 4.10. Một số nhận xét thường dùng

Trong quá trình phân tích thuật toán, chúng ta thường gặp các trường hợp sau:

| Cấu trúc | Độ phức tạp |
|---|---|
| Một phép gán đơn giản | $\mathcal{O}(1)$ |
| Một phép tính số học trên số nguyên kích thước cố định | $\mathcal{O}(1)$ |
| Một vòng lặp chạy $n$ lần | $\mathcal{O}(n)$ |
| Hai vòng lặp độc lập chạy lần lượt $n,m$ lần | $\mathcal{O}(n+m)$ |
| Một vòng lặp nhân biến đếm với hằng số lớn hơn 1 | $\mathcal{O}(\log n)$ |
| Hai vòng lặp lồng nhau cùng chạy $n$ lần | $\mathcal{O}(n^2)$ |
| Ba vòng lặp lồng nhau cùng chạy $n$ lần | $\mathcal{O}(n^3)$ |
| Vòng lặp bên trong chạy từ $1$ đến $i$ | $\mathcal{O}(n^2)$ |

Những cấu trúc trên xuất hiện rất thường xuyên trong các bài toán lập trình thi đấu.

Tuy nhiên, chúng ta không nên chỉ học thuộc bảng mà cần hiểu cách xác định số lần thực hiện của từng cấu trúc.

---

## 5. Độ phức tạp bộ nhớ

### 5.1. Độ phức tạp bộ nhớ là gì?

Cho đến thời điểm này, chúng ta chủ yếu quan tâm đến số lượng phép toán và thời gian thực thi.

Tuy nhiên, một thuật toán không chỉ sử dụng thời gian mà còn cần bộ nhớ để lưu trữ dữ liệu và kết quả trung gian.

Vì vậy, ngoài độ phức tạp thời gian, chúng ta còn cần quan tâm đến **độ phức tạp bộ nhớ**.

Độ phức tạp bộ nhớ mô tả lượng bộ nhớ mà thuật toán cần sử dụng khi kích thước đầu vào thay đổi.

Ví dụ, giả sử chúng ta khai báo một biến:

```cpp
int x;
```

Dung lượng của biến này không phụ thuộc vào kích thước của dãy đầu vào.

Do đó, lượng bộ nhớ sử dụng là:

$$
\mathcal{O}(1)
$$

Ngược lại, nếu chúng ta lưu toàn bộ $n$ phần tử vào một mảng:

```cpp
int a[n];
```

thì lượng bộ nhớ cần sử dụng tăng tỷ lệ thuận với $n$.

Vì vậy, độ phức tạp bộ nhớ là:

$$
\mathcal{O}(n)
$$

### 5.2. Một số ví dụ

**Ví dụ 1: Sử dụng một số biến cố định**

```cpp
int a, b, c;
```

Số lượng biến không thay đổi theo kích thước dữ liệu.

Do đó:

$$
\boxed{\mathcal{O}(1)}
$$

**Ví dụ 2: Lưu trữ một dãy gồm $n$ phần tử**

```cpp
vector<int> a(n);
```

Chúng ta cần bộ nhớ để lưu trữ $n$ phần tử.

Do đó:

$$
\boxed{\mathcal{O}(n)}
$$

**Ví dụ 3: Sử dụng một bảng hai chiều**

```cpp
vector<vector<int>> a(n, vector<int>(m));
```

Bảng có $n$ hàng và $m$ cột, tổng cộng có:

$$
n\times m
$$

phần tử.

Do đó:

$$
\boxed{\mathcal{O}(nm)}
$$

### 5.3. Bộ nhớ phụ

Khi phân tích bộ nhớ, chúng ta cũng cần phân biệt giữa bộ nhớ lưu trữ dữ liệu đầu vào và bộ nhớ phụ mà thuật toán sử dụng trong quá trình xử lý.

Ví dụ, một thuật toán nhận vào một mảng gồm $n$ phần tử và chỉ sử dụng thêm ba biến để tính toán.

Khi đó:

- Bộ nhớ lưu trữ dữ liệu đầu vào: $\mathcal{O}(n)$.
- Bộ nhớ phụ: $\mathcal{O}(1)$.

Nếu chỉ xét lượng bộ nhớ bổ sung do thuật toán sử dụng, chúng ta có độ phức tạp:

$$
\boxed{\mathcal{O}(1)}
$$

Việc phân biệt này đặc biệt hữu ích khi so sánh các thuật toán có cùng độ phức tạp thời gian nhưng sử dụng lượng bộ nhớ khác nhau.

---

## 6. Ứng dụng độ phức tạp trong lập trình thi đấu

### 6.1. So sánh với giới hạn dữ liệu

Sau khi phân tích được độ phức tạp của thuật toán, chúng ta cần xác định liệu nó có đủ nhanh để xử lý dữ liệu đầu vào hay không.

Trong đề bài lập trình thi đấu, giới hạn dữ liệu thường cho biết số lượng phần tử tối đa.

Ví dụ:

$$
1\le n\le2\cdot10^5
$$

Giả sử chúng ta đã xác định được thuật toán có độ phức tạp:

$$
\mathcal{O}(n\log n)
$$

Để ước lượng số lượng phép toán, chúng ta thay $n$ bằng giá trị lớn nhất:

$$
n=2\cdot10^5
$$

Khi đó:

$$
n\log_2 n
$$

Thay giá trị:

$$
2\cdot10^5\times\log_2(2\cdot10^5)
$$

Vì:

$$
\log_2(2\cdot10^5)\approx17.6
$$

nên:

$$
2\cdot10^5\times17.6\approx3.52\cdot10^6
$$

Như vậy, số lượng phép toán ước lượng vào khoảng:

$$
3.52\cdot10^6
$$

So sánh với mốc tham khảo $10^8$, chúng ta có thể nhận thấy thuật toán này thường có khả năng đáp ứng giới hạn thời gian $1$ giây trong môi trường biên dịch C++ thông thường.

Tuy nhiên, đây chỉ là một đánh giá sơ bộ, không phải sự bảo đảm tuyệt đối.

### 6.2. Quy tắc ước lượng $10^8$ phép toán

Trong lập trình thi đấu, chúng ta thường sử dụng quy tắc kinh nghiệm:

$$
10^8\text{ phép toán}\approx1\text{ giây}
$$

Từ đó, nếu giới hạn thời gian là $1$ giây, chúng ta có thể lấy $10^8$ làm một mốc tham khảo để đánh giá số lượng phép toán.

Tương tự, với giới hạn thời gian $0.25$ giây:

$$
0.25\times10^8=2.5\cdot10^7
$$

Như vậy, theo cách ước lượng này, chúng ta có khoảng $2.5\cdot10^7$ phép toán đơn giản.

Tuy nhiên, cần hiểu rằng không phải mọi phép toán đều có chi phí giống nhau.

Chẳng hạn:

- Phép cộng số nguyên thường rất nhanh.
- Phép chia có thể tốn nhiều thời gian hơn phép cộng.
- Việc truy cập bộ nhớ liên tục có thể nhanh hơn truy cập bộ nhớ ở những vị trí không liên tiếp.
- Những thao tác xử lý dữ liệu phức tạp có thể cần nhiều chỉ thị máy hơn.

Ngoài ra, bộ xử lý và môi trường thực thi của hệ thống chấm bài cũng ảnh hưởng đến thời gian chạy thực tế.

Do đó, chúng ta chỉ nên sử dụng mốc $10^8$ để ước lượng sơ bộ, không nên xem đây là công thức chính xác để quy đổi số phép toán thành thời gian.

### 6.3. Lựa chọn thuật toán dựa trên giới hạn đầu vào

Giả sử một bài toán có:

$$
n\le2\cdot10^5
$$

Chúng ta có hai hướng tiếp cận:

**Thuật toán thứ nhất:**

$$
\mathcal{O}(n^2)
$$

Với giá trị lớn nhất của $n$, số lượng thao tác có thể lên đến:

$$
(2\cdot10^5)^2=4\cdot10^{10}
$$

Đây là một lượng thao tác rất lớn và thường không thể đáp ứng giới hạn thời gian thông thường.

**Thuật toán thứ hai:**

$$
\mathcal{O}(n\log n)
$$

Số lượng thao tác ước lượng vào khoảng:

$$
3.52\cdot10^6
$$

Đây là một mức nhỏ hơn rất nhiều.

Vì vậy, trong trường hợp này, thuật toán thứ hai là lựa chọn phù hợp hơn.

Qua ví dụ trên, chúng ta có thể thấy rằng phân tích độ phức tạp giúp loại bỏ những hướng tiếp cận không khả thi trước khi bắt đầu cài đặt.

### 6.4. Một số mức độ phức tạp và khả năng xử lý dữ liệu

Bảng dưới đây đưa ra một số mức độ phức tạp thường gặp và đánh giá sơ bộ khi kích thước dữ liệu tăng lên.

| Độ phức tạp | Với $n=10^3$ | Với $n=10^5$ |
|---|---:|---:|
| $\mathcal{O}(1)$ | 1 | 1 |
| $\mathcal{O}(\log n)$ | Khoảng 10 | Khoảng 17 |
| $\mathcal{O}(n)$ | $10^3$ | $10^5$ |
| $\mathcal{O}(n\log n)$ | Khoảng $10^4$ | Khoảng $1.7\cdot10^6$ |
| $\mathcal{O}(n^2)$ | $10^6$ | $10^{10}$ |
| $\mathcal{O}(n^3)$ | $10^9$ | $10^{15}$ |
| $\mathcal{O}(2^n)$ | Rất lớn | Không khả thi |

Các giá trị trong bảng được dùng để minh họa mức tăng trưởng, không phải số phép toán chính xác của một chương trình cụ thể.

Chúng ta có thể rút ra một số nhận xét:

- Thuật toán $\mathcal{O}(1)$, $\mathcal{O}(\log n)$ và $\mathcal{O}(n)$ thường có khả năng xử lý dữ liệu lớn.
- Thuật toán $\mathcal{O}(n\log n)$ thường phù hợp với những giới hạn dữ liệu cỡ $10^5$ hoặc lớn hơn.
- Thuật toán $\mathcal{O}(n^2)$ thường chỉ phù hợp khi $n$ không quá lớn.
- Thuật toán $\mathcal{O}(2^n)$ và $\mathcal{O}(n!)$ thường chỉ có thể áp dụng khi số lượng phần tử rất nhỏ.

Tuy nhiên, đây chỉ là những quy tắc kinh nghiệm. Việc lựa chọn thuật toán cuối cùng vẫn phải dựa trên giới hạn thời gian, bộ nhớ và chi phí thực tế của các thao tác.

---

## 7. Kết luận

Độ phức tạp thuật toán là một trong những kiến thức nền tảng quan trọng nhất trong lập trình thi đấu.

Nó giúp chúng ta đánh giá cách một thuật toán sử dụng thời gian và bộ nhớ khi kích thước dữ liệu đầu vào tăng lên.

Thông qua ký hiệu Big-O, chúng ta có thể tập trung vào mức tăng trưởng của thuật toán thay vì phụ thuộc hoàn toàn vào thời gian thực thi trên một cấu hình máy tính cụ thể.

Trong quá trình phân tích, chúng ta cần nắm vững một số nguyên tắc:

- Một số lượng thao tác cố định có độ phức tạp $\mathcal{O}(1)$.
- Duyệt qua $n$ phần tử thường có độ phức tạp $\mathcal{O}(n)$.
- Mỗi lần giảm một miền tìm kiếm theo một tỷ lệ cố định thường dẫn đến $\mathcal{O}(\log n)$.
- Hai vòng lặp lồng nhau có thể tạo ra độ phức tạp $\mathcal{O}(n^2)$.
- Các hệ số hằng số và những thành phần có tốc độ tăng trưởng thấp hơn thường được bỏ qua khi xác định bậc độ phức tạp.
- Ngoài thời gian, chúng ta còn cần quan tâm đến lượng bộ nhớ mà thuật toán sử dụng.

Điều quan trọng nhất không phải là ghi nhớ một bảng độ phức tạp có sẵn, mà là hiểu cách xác định số lượng thao tác từ chính cấu trúc của chương trình.

Khi nắm được cách phân tích này, chúng ta có thể đánh giá một hướng giải quyết trước khi cài đặt, nhận biết những thuật toán không phù hợp và lựa chọn phương pháp có khả năng đáp ứng tốt hơn giới hạn của bài toán.

Đây là một kỹ năng nền tảng cần thiết để tiếp cận những chủ đề thuật toán phức tạp hơn.
