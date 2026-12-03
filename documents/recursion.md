# Đệ quy

## 1. Tìm hiểu về đệ quy

### 1.1. Đệ quy là gì?

Trong quá trình giải quyết một bài toán, đôi khi chúng ta nhận thấy rằng bài toán hiện tại có thể được giải quyết bằng cách sử dụng kết quả của những bài toán nhỏ hơn có cùng cấu trúc.

Thay vì xây dựng một phương pháp hoàn toàn mới để giải quyết mọi trường hợp, chúng ta có thể chia bài toán thành những trường hợp nhỏ hơn, tiếp tục giải quyết chúng cho đến khi gặp một trường hợp đơn giản mà chúng ta đã biết kết quả.

Cách tiếp cận này chính là tư tưởng của **đệ quy**.

Hiểu đơn giản, đệ quy là phương pháp trong đó một hàm gọi lại chính nó để giải quyết những trường hợp nhỏ hơn của bài toán ban đầu.

Tuy nhiên, không phải cứ gọi một hàm bên trong chính hàm đó thì chúng ta đã có một thuật toán đệ quy hoàn chỉnh.

Một thuật toán đệ quy cần xác định được hai thành phần quan trọng:

- **Mỏ neo:** Những trường hợp đơn giản nhất mà chúng ta đã biết kết quả và có thể trả về ngay mà không cần tiếp tục gọi hàm.
- **Hệ thức đệ quy:** Cách biểu diễn bài toán hiện tại thông qua những bài toán nhỏ hơn có cùng cấu trúc.

Hai thành phần này có mối quan hệ rất chặt chẽ.

Mỏ neo cung cấp nền tảng để thuật toán có thể kết thúc, còn hệ thức đệ quy cho phép chúng ta xây dựng kết quả của những trường hợp lớn hơn từ kết quả của các trường hợp nhỏ hơn.

### 1.2. Một ví dụ đơn giản

Giả sử chúng ta cần tính tổng các số nguyên dương từ $1$ đến $n$.

Một cách thông thường là sử dụng vòng lặp:

$$
S(n)=1+2+\cdots+n
$$

Tuy nhiên, chúng ta cũng có thể quan sát rằng:

$$
S(n)=S(n-1)+n
$$

Nói cách khác, để tính tổng từ $1$ đến $n$, chúng ta chỉ cần biết tổng từ $1$ đến $n-1$, sau đó cộng thêm $n$.

Như vậy, bài toán lớn đã được chuyển thành một bài toán nhỏ hơn có cùng cấu trúc.

Chúng ta tiếp tục phân tích:

$$
S(n)=S(n-1)+n
$$

$$
S(n-1)=S(n-2)+(n-1)
$$

$$
S(n-2)=S(n-3)+(n-2)
$$

Quá trình này tiếp tục cho đến khi:

$$
S(1)=1
$$

Khi đó, chúng ta đã tìm được một trường hợp đơn giản nhất để dừng quá trình tính toán.

Ta có thể biểu diễn bài toán bằng:

$$
\boxed{
S(n)=
\begin{cases}
1,&n=1\\
S(n-1)+n,&n>1
\end{cases}
}
$$

Đây chính là một định nghĩa đệ quy.

Điểm quan trọng là bài toán không được giải quyết trực tiếp trong một bước, mà được phân rã thành những bài toán nhỏ hơn cho đến khi gặp trường hợp đã biết kết quả.

---

## 2. Đệ quy trong C++

### 2.1. Cấu trúc của một hàm đệ quy

Trong C++, một hàm đệ quy là một hàm có khả năng gọi lại chính nó.

Thông thường, chúng ta có thể chia một hàm đệ quy thành hai phần.

**Phần thứ nhất: Mỏ neo.**

Đây là điều kiện xác định khi nào chúng ta có thể kết thúc việc gọi hàm và trả về một kết quả đã biết.

Ví dụ:

```cpp
if (n == 1) {
    return 1;
}
```

Khi $n=1$, chúng ta không cần tiếp tục chia nhỏ bài toán nữa vì kết quả đã được xác định.

**Phần thứ hai: Lời gọi đệ quy.**

Đây là phần hàm gọi lại chính nó với một bộ dữ liệu nhỏ hơn.

Ví dụ:

```cpp
return solve(n - 1) + n;
```

Để tính `solve(n)`, chương trình cần tính `solve(n - 1)` trước, sau đó sử dụng kết quả đó để xây dựng kết quả hiện tại.

Như vậy, một hàm đệ quy hoàn chỉnh cần đảm bảo:

- Có trường hợp cơ sở để kết thúc.
- Mỗi lần gọi tiếp theo phải tiến gần hơn đến trường hợp cơ sở.
- Kết quả của trường hợp hiện tại được xây dựng đúng từ kết quả của những trường hợp nhỏ hơn.

### 2.2. Điều gì xảy ra khi một hàm gọi lại chính nó?

Xét một hàm:

```cpp
int solve(int n) {
    if (n == 1) {
        return 1;
    }

    return solve(n - 1) + n;
}
```

Giả sử chúng ta gọi:

```cpp
solve(4);
```

Quá trình thực hiện sẽ diễn ra như sau:

**Lần gọi thứ nhất:**

```cpp
solve(4)
```

Vì $4\ne1$, chương trình cần tính:

```cpp
solve(3) + 4
```

**Lần gọi thứ hai:**

```cpp
solve(3)
```

Tiếp tục cần tính:

```cpp
solve(2) + 3
```

**Lần gọi thứ ba:**

```cpp
solve(2)
```

Tiếp tục cần tính:

```cpp
solve(1) + 2
```

**Lần gọi thứ tư:**

```cpp
solve(1)
```

Lúc này điều kiện mỏ neo được thỏa mãn, chương trình trả về $1$.

Sau khi nhận được kết quả, những hàm đã gọi trước đó lần lượt tiếp tục thực hiện phần công việc còn lại:

$$
solve(2)=1+2=3
$$

$$
solve(3)=3+3=6
$$

$$
solve(4)=6+4=10
$$

Vậy kết quả cuối cùng là:

$$
\boxed{solve(4)=10}
$$

Chúng ta có thể nhận thấy một đặc điểm quan trọng:

**Khi một hàm gọi một hàm khác, chương trình phải hoàn thành lời gọi mới trước khi tiếp tục thực hiện phần công việc còn lại của lời gọi ban đầu.**

Đây là nguyên nhân khiến đệ quy cần một cơ chế quản lý các lời gọi hàm.

### 2.3. Ngăn xếp lời gọi hàm

Khi một hàm được gọi, chương trình cần lưu lại những thông tin cần thiết để có thể tiếp tục thực hiện hàm đó sau khi lời gọi mới kết thúc.

Những thông tin này được quản lý thông qua ngăn xếp lời gọi hàm.

Mỗi lần một hàm được gọi, một vùng thông tin mới được đưa vào ngăn xếp. Khi hàm đó kết thúc, vùng thông tin tương ứng được giải phóng.

Chẳng hạn, khi thực hiện:

```cpp
solve(4);
```

Chúng ta có thể hình dung ngăn xếp lời gọi hàm thay đổi như sau:

**Giai đoạn gọi hàm:**

```text
solve(1)
solve(2)
solve(3)
solve(4)
```

Trong đó, `solve(4)` được gọi đầu tiên, còn `solve(1)` là lời gọi cuối cùng trước khi gặp mỏ neo.

**Giai đoạn trả kết quả:**

```text
solve(1) trả về 1
solve(2) trả về 3
solve(3) trả về 6
solve(4) trả về 10
```

Các lời gọi được kết thúc theo thứ tự ngược lại với thứ tự chúng được tạo ra.

Đây là lý do tại sao đệ quy có mối liên hệ chặt chẽ với cấu trúc ngăn xếp.

---

## 3. Một số bài toán đệ quy cơ bản

### 3.1. Dãy Fibonacci

Dãy Fibonacci là một dãy số trong đó mỗi phần tử, kể từ phần tử thứ ba, bằng tổng của hai phần tử đứng ngay trước nó.

Giả sử hai phần tử đầu tiên đều bằng $1$.

Khi đó, dãy Fibonacci bắt đầu như sau:

$$
1,\ 1,\ 2,\ 3,\ 5,\ 8,\ 13,\ 21,\ldots
$$

Chúng ta có thể biểu diễn dãy này bằng công thức:

$$
\boxed{
F(n)=
\begin{cases}
1,&n=1\\
1,&n=2\\
F(n-1)+F(n-2),&n\ge3
\end{cases}
}
$$

Nhiệm vụ là xác định giá trị của phần tử thứ $n$.

**Phân tích bài toán:**

Chúng ta cần hai trường hợp cơ sở:

$$
F(1)=1
$$

$$
F(2)=1
$$

Đây chính là những trường hợp mà kết quả đã được xác định trước, không cần tiếp tục phân tích.

Với những trường hợp còn lại, chúng ta sử dụng hệ thức:

$$
F(n)=F(n-1)+F(n-2)
$$

Điều này có nghĩa là để tính phần tử thứ $n$, chúng ta cần tính hai phần tử đứng trước nó.

Từ đó, chúng ta có thể xây dựng hàm đệ quy:

```cpp
int fib(int n) {
    if (n == 1) {
        return 1;
    }

    if (n == 2) {
        return 1;
    }

    return fib(n - 1) + fib(n - 2);
}
```

Trong đó:

- Hai điều kiện `n == 1` và `n == 2` là những trường hợp cơ sở.
- Phần `fib(n - 1) + fib(n - 2)` là cách phân rã bài toán hiện tại thành hai bài toán nhỏ hơn.

**Minh họa quá trình tính toán:**

Giả sử chúng ta cần tính:

$$
F(5)
$$

Theo công thức:

$$
F(5)=F(4)+F(3)
$$

Tiếp tục phân tích:

$$
F(4)=F(3)+F(2)
$$

$$
F(3)=F(2)+F(1)
$$

Từ các trường hợp cơ sở:

$$
F(1)=F(2)=1
$$

Chúng ta lần lượt tính được:

$$
F(3)=1+1=2
$$

$$
F(4)=2+1=3
$$

$$
F(5)=3+2=5
$$

Vậy:

$$
\boxed{F(5)=5}
$$

### 3.2. Tháp Hà Nội

Đề bài:

Cho ba cột lần lượt là cột $a,b,c$, cùng với $n$ đĩa tròn có kích thước khác nhau được xếp trên cột $a$.

Các đĩa được sắp xếp theo quy tắc đĩa nhỏ nằm trên đĩa lớn.

Hình minh họa:

<p align="center">
  <img src="../static/recursion_1.png" alt="Minh họa bài toán Tháp Hà Nội - Nguồn: Khan Academy" width="400" />
</p>

Nhiệm vụ của chúng ta là di chuyển toàn bộ $n$ đĩa từ cột $a$ sang cột $c$, sử dụng cột $b$ làm cột trung gian.

Trong quá trình di chuyển, cần tuân thủ hai quy tắc:

- Mỗi lần chỉ được di chuyển một đĩa.
- Không được đặt một đĩa lớn lên trên một đĩa nhỏ hơn.

**Quan sát bài toán:**

Nếu chúng ta cố gắng di chuyển trực tiếp toàn bộ $n$ đĩa, việc xác định thứ tự di chuyển sẽ trở nên phức tạp.

Thay vào đó, hãy quan sát rằng để chuyển toàn bộ $n$ đĩa từ cột $a$ sang cột $c$, chúng ta cần thực hiện ba công việc:

1. Di chuyển $n-1$ đĩa nhỏ phía trên từ cột $a$ sang cột $b$, sử dụng cột $c$ làm trung gian.
2. Di chuyển đĩa lớn nhất còn lại từ cột $a$ sang cột $c$.
3. Di chuyển $n-1$ đĩa từ cột $b$ sang cột $c$, sử dụng cột $a$ làm trung gian.

Điểm đáng chú ý là hai công việc đầu và cuối đều có cấu trúc giống bài toán ban đầu, chỉ khác ở số lượng đĩa.

Vì vậy, chúng ta có thể tiếp tục sử dụng đệ quy để giải quyết chúng.

Khi chỉ còn một đĩa, chúng ta chỉ cần di chuyển đĩa đó sang cột đích. Đây chính là trường hợp cơ sở của bài toán.

**Độ phức tạp:**

Gọi $T(n)$ là số lần di chuyển cần thiết để chuyển $n$ đĩa.

Mỗi bước cần giải quyết hai bài toán với $n-1$ đĩa và thực hiện thêm một lần di chuyển đĩa lớn nhất.

Do đó:

$$
T(n)=2T(n-1)+1
$$

Với:

$$
T(1)=1
$$

Khai triển công thức, chúng ta thu được:

$$
T(n)=2^n-1
$$

Vì vậy, số lần di chuyển và độ phức tạp thời gian của thuật toán đều có bậc:

$$
\boxed{O(2^n)}
$$

Lời giải chi tiết: [Tại đây](../editorials/vnmcoi0012.md).

---

## 4. Cây đệ quy

### 4.1. Cây đệ quy là gì?

Trong những ví dụ trước, chúng ta đã sử dụng đệ quy để chia một bài toán thành những bài toán nhỏ hơn.

Tuy nhiên, khi một hàm gọi lại chính nó nhiều lần, việc theo dõi toàn bộ quá trình tính toán bằng cách viết tuần tự sẽ trở nên khó khăn.

Vì vậy, chúng ta có thể biểu diễn quá trình gọi hàm dưới dạng một cái cây.

Cách biểu diễn này được gọi là **cây đệ quy**.

Trong cây đệ quy:

- Mỗi nút đại diện cho một lần gọi hàm.
- Các nút con đại diện cho những lời gọi được tạo ra từ nút cha.
- Những nút không có nút con thường tương ứng với các trường hợp cơ sở.

Cây đệ quy giúp chúng ta quan sát được cách một bài toán được chia thành những bài toán nhỏ hơn, đồng thời đánh giá số lượng lời gọi hàm mà chương trình thực hiện.

### 4.2. Cây đệ quy của dãy Fibonacci

Hãy xét lại bài toán Fibonacci và giả sử chúng ta cần tính:

$$
F(5)
$$

Theo định nghĩa:

$$
F(5)=F(4)+F(3)
$$

Mỗi lời gọi lại tiếp tục tạo ra những lời gọi nhỏ hơn:

```text
                    F(5)
                  /      \
                F(4)     F(3)
               /   \     /   \
             F(3) F(2) F(2) F(1)
            /   \
          F(2) F(1)
```

Hình minh họa:

<p align="center">
  <img src="../static/recursion_2.png" alt="Cây đệ quy của dãy Fibonacci - Nguồn: Will Rosenbaum" width="400" />
</p>

Nhìn vào cây này, chúng ta có thể nhận thấy một vấn đề rất quan trọng.

**Một số bài toán con bị tính toán lặp lại nhiều lần.**

Ví dụ, trong quá trình tính $F(5)$:

- $F(3)$ được tính từ lời gọi $F(4)$.
- $F(3)$ cũng được tính trực tiếp từ lời gọi $F(5)$.
- $F(2)$ xuất hiện ở nhiều nhánh khác nhau.

Mặc dù kết quả của những bài toán con này không thay đổi, chương trình vẫn phải thực hiện lại toàn bộ quá trình tính toán mỗi khi gặp một lời gọi mới.

Đây chính là nguyên nhân khiến cách cài đặt Fibonacci bằng đệ quy trực tiếp hoạt động rất chậm khi $n$ lớn.

### 4.3. Phân tích độ phức tạp của Fibonacci

Gọi $T(n)$ là số lượng thao tác cần thực hiện để tính $F(n)$ bằng cách đệ quy trực tiếp.

Với mỗi lời gọi $F(n)$, chương trình tạo ra hai lời gọi:

$$
F(n-1),\qquad F(n-2)
$$

Ngoài ra, mỗi lời gọi chỉ thực hiện thêm một lượng công việc cố định.

Do đó, ta có:

$$
T(n)=T(n-1)+T(n-2)+O(1)
$$

Một cách đánh giá dễ hiểu là nhận thấy mỗi lần gọi hàm có thể tạo ra tối đa hai lời gọi tiếp theo.

Nếu chiều cao của cây tỷ lệ với $n$, số lượng nút trong cây có thể tăng theo hàm mũ.

Một cận trên đơn giản là:

$$
O(2^n)
$$

Tuy nhiên, đây chưa phải cận chặt nhất.

Do mỗi nút tạo ra hai bài toán con có kích thước lần lượt là $n-1$ và $n-2$, phương trình truy hồi chính xác hơn cho thấy số lời gọi có bậc:

$$
\Theta(\varphi^n)
$$

Trong đó:

$$
\varphi=\frac{1+\sqrt5}{2}
$$

là tỷ số vàng, có giá trị xấp xỉ $1.618$.

Vì vậy, chúng ta có thể xem độ phức tạp thời gian của cách cài đặt Fibonacci trực tiếp là:

$$
\boxed{O(2^n)}
$$

Đây là một cận trên đơn giản thường được sử dụng để ước lượng, mặc dù mức tăng trưởng thực tế có cận chặt hơn là $\Theta(\varphi^n)$.

### 4.4. Độ sâu của cây và bộ nhớ

Ngoài số lượng lời gọi hàm, chúng ta còn cần quan tâm đến độ sâu của đệ quy.

Trong Fibonacci, một nhánh sâu nhất có thể đi theo chuỗi:

$$
F(n)\rightarrow F(n-1)\rightarrow F(n-2)\rightarrow\cdots\rightarrow F(1)
$$

Do đó, độ sâu tối đa của các lời gọi tỷ lệ với $n$.

Mỗi lời gọi hàm cần một vùng thông tin riêng trong ngăn xếp lời gọi hàm.

Vì vậy, lượng bộ nhớ dành cho ngăn xếp có độ phức tạp:

$$
\boxed{O(n)}
$$

Cần phân biệt hai vấn đề:

- Số lượng lời gọi hàm quyết định phần lớn thời gian thực thi.
- Độ sâu của những lời gọi đang chờ kết thúc quyết định bộ nhớ ngăn xếp được sử dụng.

Trong Fibonacci đệ quy trực tiếp, số lượng lời gọi tăng theo hàm mũ, nhưng độ sâu tối đa chỉ tăng tuyến tính.

Đây là hai đại lượng khác nhau và không nên nhầm lẫn với nhau.

---

## 5. Những lưu ý khi sử dụng đệ quy

### 5.1. Không được bỏ qua trường hợp cơ sở

Mỏ neo là thành phần bắt buộc trong một hàm đệ quy.

Nếu không có trường hợp cơ sở phù hợp, hàm có thể tiếp tục gọi chính nó mà không bao giờ kết thúc.

Ví dụ:

```cpp
void solve(int n) {
    solve(n - 1);
}
```

Hàm này không có điều kiện dừng.

Khi gọi `solve(5)`, chương trình sẽ tiếp tục thực hiện:

```text
solve(5)
solve(4)
solve(3)
solve(2)
solve(1)
solve(0)
solve(-1)
...
```

Quá trình gọi hàm không bao giờ kết thúc.

Khi ngăn xếp lời gọi hàm vượt quá giới hạn bộ nhớ cho phép, chương trình có thể bị tràn ngăn xếp.

Tương tự, ngay cả khi có mỏ neo, chúng ta vẫn cần đảm bảo rằng mọi trường hợp hợp lệ đều có thể đi đến mỏ neo.

Ví dụ:

```cpp
int solve(int n) {
    if (n == 1) {
        return 1;
    }

    return solve(n - 1);
}
```

Hàm trên có thể kết thúc với mọi $n\ge1$, nhưng nếu gọi với $n=0$, nó sẽ tiếp tục giảm mãi mà không gặp điều kiện dừng.

Vì vậy, khi xây dựng một hàm đệ quy, chúng ta cần xác định rõ miền giá trị đầu vào và kiểm tra đầy đủ các trường hợp cơ sở.

### 5.2. Độ sâu đệ quy quá lớn

Ngay cả khi một hàm đệ quy có mỏ neo chính xác, chương trình vẫn có thể gặp vấn đề nếu độ sâu của các lời gọi quá lớn.

Ví dụ, xét một hàm đệ quy chỉ giảm $n$ đi một đơn vị trong mỗi lần gọi.

Nếu ban đầu $n=10^7$, chương trình có thể tạo ra hàng triệu lời gọi liên tiếp trước khi kết thúc.

Mỗi lời gọi đều cần lưu thông tin trong ngăn xếp.

Do đó, một thuật toán có thể đúng về mặt toán học nhưng vẫn không chạy được do vượt quá giới hạn bộ nhớ dành cho ngăn xếp.

Đây là lý do chúng ta cần quan tâm đến độ sâu đệ quy, không chỉ quan tâm đến độ phức tạp thời gian.

### 5.3. Đệ quy không phải lúc nào cũng chậm

Một hiểu lầm thường gặp là đệ quy luôn chậm và chỉ phù hợp với những bài toán vét cạn.

Trên thực tế, đệ quy chỉ là một cách tổ chức quá trình giải quyết bài toán.

Tốc độ của thuật toán phụ thuộc vào:

- Số lượng lời gọi hàm.
- Kích thước của từng bài toán con.
- Số lượng bài toán con được tạo ra.
- Việc có tính toán lặp lại những bài toán con hay không.

Ví dụ, thuật toán tìm kiếm nhị phân cũng có thể được cài đặt bằng đệ quy.

Mỗi lần gọi hàm, chúng ta chỉ tiếp tục xử lý một nửa đoạn hiện tại.

Do đó, độ phức tạp thời gian vẫn là:

$$
O(\log n)
$$

Vì vậy, điều quan trọng không phải là tránh sử dụng đệ quy, mà là xây dựng cách phân rã bài toán hợp lý và kiểm soát tốt các lời gọi hàm.

---

## 6. Mở rộng: Kỹ thuật nhánh cận

### 6.1. Tại sao cần tối ưu đệ quy?

Như chúng ta đã thấy trong bài toán Fibonacci, một nguyên nhân khiến đệ quy trực tiếp hoạt động chậm là việc chương trình phải khám phá quá nhiều nhánh và có thể tính toán lại những trường hợp không cần thiết.

Một tình huống tương tự thường xuất hiện trong các bài toán tìm kiếm vét cạn.

Giả sử chúng ta cần xây dựng một lời giải bằng cách thử nhiều lựa chọn khác nhau.

Mỗi lựa chọn lại mở ra một số hướng đi mới. Những hướng đi này tiếp tục tạo ra những lựa chọn nhỏ hơn cho đến khi tìm được kết quả hoặc không thể tiếp tục.

Nếu không có cách loại bỏ những hướng đi không cần thiết, số lượng trường hợp phải xét có thể tăng rất nhanh.

Để giải quyết vấn đề này, chúng ta có thể sử dụng một kỹ thuật gọi là **nhánh cận**.

### 6.2. Nhánh cận là gì?

Nhánh cận là kỹ thuật giúp giảm số lượng trường hợp cần xét bằng cách kiểm tra tính khả thi của một trạng thái trung gian.

Thay vì tiếp tục khám phá mọi hướng đi, chúng ta đánh giá xem hướng đi hiện tại có còn khả năng tạo ra một lời giải hợp lệ hoặc tốt hơn hay không.

Nếu chắc chắn rằng nhánh hiện tại không thể dẫn đến kết quả cần tìm, chúng ta dừng việc khám phá nhánh đó ngay lập tức.

Nói cách khác, chúng ta loại bỏ những trường hợp không cần thiết trước khi phải xử lý toàn bộ chúng.

Ví dụ, giả sử chúng ta đang tìm một lời giải có tổng giá trị bằng $S$.

Trong quá trình xây dựng lời giải, nếu tổng hiện tại đã lớn hơn $S$, đồng thời mọi giá trị có thể thêm vào đều không âm, thì không có cách nào đưa tổng trở về đúng $S$.

Do đó, chúng ta có thể dừng ngay nhánh hiện tại mà không cần xét những lựa chọn tiếp theo.

Đây là một ví dụ đơn giản về việc sử dụng điều kiện để loại bỏ những trường hợp không còn khả thi.

### 6.3. Cách hoạt động

Thông thường, khi áp dụng nhánh cận, chúng ta thực hiện các bước:

1. Bắt đầu từ trạng thái ban đầu của bài toán.
2. Thử một lựa chọn và chuyển sang trạng thái mới.
3. Kiểm tra xem trạng thái hiện tại có còn khả năng dẫn đến lời giải hợp lệ hay không.
4. Nếu không còn khả năng, dừng nhánh hiện tại.
5. Nếu vẫn còn khả năng, tiếp tục khám phá những lựa chọn tiếp theo.

Điểm quan trọng là điều kiện loại bỏ phải được chứng minh là an toàn.

Nếu loại bỏ một nhánh vẫn có khả năng chứa đáp án, thuật toán có thể bỏ sót kết quả đúng.

Vì vậy, chúng ta không thể chỉ dựa vào cảm giác để quyết định một nhánh có nên được tiếp tục hay không.

### 6.4. Ví dụ: CSES - Grid Path Description

Đề bài: [CSES - Grid Path Description](https://cses.fi/problemset/task/1625)

Lời giải: [Tại đây](../editorials/vnmcoi0018.md).

Bài toán này là một ví dụ điển hình cho việc sử dụng đệ quy kết hợp với nhánh cận.

Trong quá trình xây dựng đường đi, mỗi bước chúng ta có thể lựa chọn một hướng di chuyển theo yêu cầu của đề bài.

Nếu chỉ thử tất cả các khả năng mà không kiểm tra những tính chất trung gian, số lượng đường đi cần xét có thể rất lớn.

Thay vào đó, chúng ta cần quan sát trạng thái hiện tại của đường đi.

Chẳng hạn:

- Có những trường hợp đường đi hiện tại đã khiến việc hoàn thành yêu cầu của bài toán trở nên bất khả thi.
- Có những trường hợp việc di chuyển tiếp theo có thể khiến khu vực chưa được đi qua bị chia cắt, khiến chúng ta không thể tiếp tục đi đến những vị trí cần thiết.
- Có những trạng thái mà dù tiếp tục thử các hướng còn lại, chúng ta cũng không thể tạo được một đường đi hợp lệ.

Khi phát hiện những tình huống như vậy, chúng ta có thể dừng nhánh hiện tại ngay lập tức.

Đây chính là cách nhánh cận giúp giảm đáng kể số lượng trường hợp cần khám phá.

Điều đáng chú ý là nhánh cận không làm thay đổi yêu cầu của bài toán hay tạo ra một lời giải khác. Nó chỉ giúp chúng ta tránh thực hiện những công việc chắc chắn không cần thiết.

---

## 7. Kết luận

Đệ quy là một phương pháp giải quyết bài toán bằng cách phân rã bài toán hiện tại thành những bài toán nhỏ hơn có cùng cấu trúc.

Một hàm đệ quy cần có hai thành phần quan trọng:

- Mỏ neo để xác định những trường hợp có thể trả về kết quả ngay.
- Hệ thức đệ quy để biểu diễn cách giải quyết trường hợp hiện tại thông qua những trường hợp nhỏ hơn.

Thông qua các ví dụ như Fibonacci và Tháp Hà Nội, chúng ta có thể thấy rằng đệ quy giúp biểu diễn những bài toán có cấu trúc lặp lại một cách tự nhiên.

Tuy nhiên, khi sử dụng đệ quy, chúng ta cần quan tâm đến số lượng lời gọi hàm, độ sâu của các lời gọi và lượng bộ nhớ dành cho ngăn xếp.

Đặc biệt, cần phân biệt giữa việc sử dụng đệ quy và sử dụng đệ quy một cách kém hiệu quả. Một thuật toán có thể rất chậm nếu tạo ra quá nhiều nhánh hoặc tính toán lặp lại những bài toán con giống nhau.

Những kỹ thuật như nhánh cận có thể giúp giảm số lượng trường hợp cần xét bằng cách loại bỏ sớm những hướng đi không còn khả thi.

Bài học quan trọng nhất là không nên chỉ học cách viết một hàm tự gọi lại chính nó. Chúng ta cần hiểu bài toán được phân rã như thế nào, điều gì đảm bảo quá trình đệ quy kết thúc và cách kiểm soát chi phí tính toán trong toàn bộ quá trình.