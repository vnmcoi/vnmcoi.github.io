# Các bài toán Ad-hoc

## 1. Tìm hiểu về bài toán Ad-hoc

### 1.1. Các dạng bài toán thường gặp trong lập trình thi đấu

Trong lập trình thi đấu, chúng ta thường gặp những bài toán có thể được phân loại dựa trên kỹ thuật hoặc thuật toán cần sử dụng để giải quyết.

Một số dạng bài toán phổ biến bao gồm:

- **Cài đặt:** Chuyển những yêu cầu và quy tắc của đề bài thành một chương trình thực hiện đúng các thao tác được mô tả.
- **Tìm kiếm đường đi ngắn nhất:** Tìm đường đi có tổng trọng số nhỏ nhất giữa các đỉnh trong đồ thị.
- **Thao tác với cấu trúc dữ liệu:** Tổ chức và quản lý thông tin nhằm hỗ trợ các thao tác truy vấn hoặc cập nhật một cách hiệu quả.
- **Quy hoạch động:** Chia bài toán thành những bài toán con, lưu trữ kết quả đã tính và sử dụng chúng để xây dựng đáp án.
- **Tham lam:** Từng bước đưa ra những lựa chọn theo một tiêu chí nhất định nhằm xây dựng lời giải tối ưu.

Việc phân loại này giúp chúng ta nhận diện những cấu trúc quen thuộc và lựa chọn hướng giải quyết phù hợp.

Chẳng hạn, khi đề bài yêu cầu tìm đường đi ngắn nhất giữa hai đỉnh trong một đồ thị không trọng số, chúng ta có thể nghĩ ngay đến thuật toán tìm kiếm theo chiều rộng.

Tương tự, nếu bài toán yêu cầu tối ưu một kết quả bằng cách kết hợp kết quả của các trạng thái nhỏ hơn, quy hoạch động có thể là một hướng tiếp cận phù hợp.

Tuy nhiên, không phải bài toán nào cũng có thể được nhận diện dễ dàng như vậy.

Một số bài toán không thể hiện rõ cấu trúc của một thuật toán quen thuộc. Lời giải của chúng có thể phụ thuộc vào một tính chất toán học đặc biệt, một đặc điểm ít hiển nhiên của dữ liệu đầu vào hoặc một cách tổ chức các thao tác phù hợp.

Những bài toán như vậy thường được gọi là **bài toán Ad-hoc**.

### 1.2. Bài toán Ad-hoc là gì?

Trong lập trình thi đấu, thuật ngữ Ad-hoc thường được sử dụng để mô tả những bài toán mà lời giải chủ yếu phụ thuộc vào việc quan sát và khai thác các tính chất riêng của đề bài, thay vì áp dụng trực tiếp một thuật toán có khuôn mẫu quen thuộc.

Điều này không có nghĩa là bài toán Ad-hoc không sử dụng thuật toán hoặc không yêu cầu kiến thức toán học.

Trên thực tế, lời giải của một bài toán Ad-hoc vẫn có thể sử dụng nhiều kỹ thuật quen thuộc như:

- Sắp xếp.
- Tham lam.
- Tư duy toán học.
- Phân tích các trường hợp.
- Cấu trúc dữ liệu.
- Quy hoạch động.

Điểm khác biệt nằm ở chỗ chúng ta thường phải tự tìm ra cách kết hợp hoặc vận dụng những kỹ thuật đó dựa trên đặc điểm cụ thể của bài toán.

Hãy xét hai tình huống sau:

- Một bài toán cung cấp đồ thị và yêu cầu tìm khoảng cách ngắn nhất giữa hai đỉnh. Cấu trúc của đề bài gợi ý khá rõ việc sử dụng một thuật toán trên đồ thị.
- Một bài toán cung cấp một tập hợp các số và yêu cầu tìm giá trị nhỏ nhất không thể tạo được bằng tổng của một tập con. Trong trường hợp này, chúng ta chưa thể xác định ngay một thuật toán quen thuộc để giải quyết. Trước tiên, cần quan sát mối quan hệ giữa các phần tử và tìm ra một tính chất có thể khai thác.

Tình huống thứ hai là một ví dụ điển hình cho cách tư duy thường gặp trong các bài toán Ad-hoc.

Vì vậy, chúng ta không nên xem Ad-hoc là một nhóm thuật toán độc lập với những nhóm thuật toán khác. Thay vào đó, có thể hiểu đây là một nhóm bài toán mà **việc tìm ra nhận xét quan trọng thường là phần khó nhất của quá trình giải quyết**.

### 1.3. Phương pháp tiếp cận một bài toán Ad-hoc

Do các bài toán Ad-hoc không có một khuôn mẫu thuật toán cố định, chúng ta không thể xây dựng một quy trình duy nhất đảm bảo giải được mọi bài toán.

Tuy nhiên, vẫn có một số bước tư duy hữu ích mà chúng ta có thể áp dụng.

**Bước 1. Hiểu rõ yêu cầu của đề bài.**

Trước khi nghĩ đến thuật toán, chúng ta cần xác định chính xác đề bài yêu cầu điều gì.

Một số câu hỏi cần làm rõ:

- Dữ liệu đầu vào cung cấp những thông tin gì?
- Những thao tác nào được phép thực hiện?
- Một lời giải hợp lệ cần thỏa mãn những điều kiện nào?
- Đáp án cần tìm mang ý nghĩa gì?

Việc hiểu sai yêu cầu của đề bài có thể dẫn đến một thuật toán không chính xác, kể cả khi phần cài đặt không có lỗi.

**Bước 2. Phân tích giới hạn dữ liệu.**

Giới hạn dữ liệu giúp chúng ta xác định những hướng tiếp cận nào có thể đáp ứng được giới hạn thời gian và bộ nhớ.

Ví dụ, nếu số lượng phần tử lên đến

$$
n\le 2\cdot10^5
$$

thì những thuật toán phải duyệt toàn bộ tập con hoặc mọi hoán vị thường không thể đáp ứng giới hạn thời gian.

Điều này chưa cho chúng ta biết chính xác cần sử dụng thuật toán nào, nhưng giúp loại bỏ những hướng tiếp cận không khả thi.

**Bước 3. Xây dựng các ví dụ nhỏ.**

Hãy thử giải quyết bài toán bằng tay với một số bộ dữ liệu nhỏ.

Thông qua đó, chúng ta có thể quan sát cách kết quả thay đổi khi dữ liệu đầu vào thay đổi và tìm kiếm những quy luật xuất hiện.

Mục đích không chỉ là tìm ra một vài kết quả đúng, mà còn là phát hiện một tính chất có thể đúng với mọi trường hợp hợp lệ.

**Bước 4. Tìm kiếm tính chất quan trọng.**

Hãy chú ý đến những đặc điểm có thể giúp đơn giản hóa bài toán, chẳng hạn:

- Một đại lượng luôn tăng hoặc luôn giảm.
- Sắp xếp dữ liệu làm xuất hiện một mối quan hệ quan trọng.
- Mọi lời giải hợp lệ đều phải thỏa mãn một điều kiện nhất định.
- Một bài toán lớn có thể được biểu diễn bằng một trạng thái nhỏ hơn.
- Một lựa chọn cụ thể có thể được chứng minh là không làm mất đi khả năng đạt được lời giải tối ưu.

**Bước 5. Kiểm chứng nhận xét.**

Một nhận xét không thể được xem là đúng chỉ vì nó hoạt động trên một vài ví dụ.

Chúng ta cần giải thích tại sao nhận xét đó luôn đúng đối với mọi dữ liệu đầu vào hợp lệ.

Tùy từng bài toán, việc chứng minh có thể dựa trên một tính chất luôn được duy trì, lập luận toán học, phương pháp thay thế lựa chọn hoặc phân tích đầy đủ các trường hợp.

**Bước 6. Phân tích độ phức tạp.**

Cuối cùng, cần xác định thời gian và bộ nhớ mà thuật toán sử dụng.

Một ý tưởng toán học chính xác vẫn chưa đủ nếu thuật toán được xây dựng từ ý tưởng đó không thể chạy trong giới hạn cho phép.

Trong những phần tiếp theo, chúng ta sẽ tìm hiểu hai bài toán minh họa cho hai hướng tư duy quan trọng: quan sát tính chất và sử dụng chiến lược tham lam.

---

## 2. Tư duy quan sát tính chất của bài toán

### 2.1. Tại sao cần tìm một tính chất đặc biệt?

Một khó khăn thường gặp trong các bài toán Ad-hoc là cách tiếp cận trực tiếp có thể đòi hỏi quá nhiều thời gian tính toán.

Chẳng hạn, giả sử đề bài yêu cầu xác định một giá trị có thể được tạo ra bằng cách lựa chọn một số phần tử trong tập hợp hay không.

Một hướng tiếp cận trực tiếp là thử tất cả các tập con có thể có.

Tuy nhiên, với một tập hợp gồm $n$ phần tử, số tập con có thể tạo thành là

$$
2^n
$$

Khi $n$ đủ lớn, việc duyệt toàn bộ các tập con là không khả thi.

Thay vì cố gắng liệt kê tất cả những khả năng, chúng ta nên tìm kiếm một tính chất cho phép biểu diễn một lượng lớn thông tin bằng một trạng thái đơn giản hơn.

Bài toán tiếp theo sẽ minh họa rõ cách suy nghĩ này.

### 2.2. Ví dụ: CSES - Missing Coin Sum

Đề bài: [CSES - Missing Coin Sum](https://cses.fi/problemset/task/2183)

Cho $n$ đồng xu, mỗi đồng xu có một giá trị nguyên dương.

Nhiệm vụ của chúng ta là tìm tổng nguyên dương nhỏ nhất không thể tạo được bằng cách chọn một tập con các đồng xu đã cho.

Trong đề bài này, cần chú ý hai điểm.

Thứ nhất, **tập con** có nghĩa là chúng ta có thể chọn một số đồng xu bất kỳ, kể cả không chọn đồng xu nào. Mỗi đồng xu chỉ được sử dụng tối đa một lần.

Thứ hai, chúng ta chỉ được sử dụng những đồng xu xuất hiện trong dữ liệu đầu vào. Không thể tự tạo thêm đồng xu hoặc sử dụng một đồng xu nhiều lần.

Ví dụ, giả sử chúng ta có các đồng xu:

$$
1,\ 2,\ 2,\ 7,\ 9
$$

Một số tổng có thể tạo được là:

$$
0=0
$$

$$
1=1
$$

$$
2=2
$$

$$
3=1+2
$$

$$
4=2+2
$$

$$
5=1+2+2
$$

Tuy nhiên, chúng ta không thể tạo được tổng $6$.

Do đó, đáp án là

$$
\boxed{6}
$$

Một cách tiếp cận trực tiếp là tạo tất cả các tổng có thể có từ những tập con của dãy đồng xu, sau đó tìm giá trị nhỏ nhất không xuất hiện.

Tuy nhiên, do số tập con có thể lên đến $2^n$, phương pháp này không thể đáp ứng giới hạn

$$
1\le n\le 2\cdot10^5
$$

Vậy chúng ta cần một hướng tiếp cận hiệu quả hơn.

### 2.3. Quan sát đoạn giá trị có thể tạo được

Thay vì theo dõi riêng từng tổng có thể tạo được, hãy xem xét một đoạn giá trị liên tiếp mà chúng ta đã biết chắc chắn có thể tạo thành.

Giả sử sau khi xét một số đồng xu, chúng ta có thể tạo được tất cả các giá trị trong đoạn

$$
[0,s-1]
$$

Trong đó, $s$ là số nguyên dương nhỏ nhất mà chúng ta chưa thể tạo được.

Ví dụ, nếu

$$
s=6
$$

thì chúng ta biết chắc chắn rằng mọi giá trị từ $0$ đến $5$ đều có thể tạo được, nhưng chưa thể tạo được $6$.

Chúng ta sẽ duy trì tính chất này trong suốt quá trình xét các đồng xu còn lại.

Ban đầu, ta khởi tạo

$$
\boxed{s=1}
$$

Nguyên nhân là tổng $0$ luôn có thể tạo được bằng cách không chọn đồng xu nào.

Vì vậy, tại thời điểm ban đầu, mọi giá trị trong đoạn

$$
[0,0]
$$

đều có thể tạo được.

### 2.4. Tại sao cần sắp xếp các đồng xu?

Trước khi xử lý, chúng ta sắp xếp các đồng xu theo thứ tự không giảm:

$$
x_1\le x_2\le\cdots\le x_n
$$

Việc sắp xếp có vai trò rất quan trọng.

Sau khi sắp xếp, chúng ta biết rằng mọi đồng xu chưa được xét đều có giá trị lớn hơn hoặc bằng đồng xu hiện tại.

Điều này cho phép chúng ta đưa ra kết luận về không chỉ những đồng xu đã xét, mà còn tất cả những đồng xu còn lại.

Nếu không sắp xếp, khi phát hiện một giá trị chưa thể tạo được, chúng ta vẫn chưa thể kết luận rằng những đồng xu phía sau không thể giúp tạo ra giá trị đó.

### 2.5. Xét đồng xu hiện tại

Giả sử chúng ta đã xác định được rằng mọi giá trị trong đoạn

$$
[0,s-1]
$$

đều có thể tạo được.

Bây giờ, chúng ta xét một đồng xu tiếp theo có giá trị $x_i$.

Có hai trường hợp cần xem xét.

#### Trường hợp 1. $x_i\le s$

Chúng ta đã biết rằng có thể tạo được mọi giá trị trong đoạn

$$
[0,s-1]
$$

Nếu sử dụng thêm đồng xu hiện tại, chúng ta có thể tạo được mọi giá trị trong đoạn

$$
[x_i,x_i+s-1]
$$

Tại sao lại như vậy?

Xét một giá trị bất kỳ $v$ thỏa mãn

$$
x_i\le v\le x_i+s-1
$$

Nếu sử dụng đồng xu có giá trị $x_i$, phần tổng còn lại cần tạo được là

$$
v-x_i
$$

Từ điều kiện của $v$, ta có

$$
0\le v-x_i\le s-1
$$

Mà theo giả thiết, mọi giá trị trong đoạn $[0,s-1]$ đều có thể tạo được bằng những đồng xu đã xét.

Do đó, chúng ta có thể kết hợp đồng xu hiện tại với một tập con đã biết để tạo ra giá trị $v$.

Như vậy, khi sử dụng thêm đồng xu hiện tại, chúng ta có thể tạo được toàn bộ đoạn

$$
[x_i,x_i+s-1]
$$

Mặt khác, những đồng xu đã xét trước đó vẫn có thể tạo được toàn bộ đoạn

$$
[0,s-1]
$$

Do

$$
x_i\le s
$$

hai đoạn này không bị đứt quãng. Chúng có thể giao nhau hoặc tiếp giáp nhau.

Vì vậy, hợp của hai đoạn chứa toàn bộ các giá trị từ $0$ đến $s+x_i-1$.

Nói cách khác, sau khi sử dụng đồng xu hiện tại, chúng ta có thể tạo được tất cả các giá trị trong đoạn

$$
[0,s+x_i-1]
$$

Do đó, ta cập nhật

$$
\boxed{s\leftarrow s+x_i}
$$

Điểm quan trọng ở đây là chúng ta không cần lưu trữ toàn bộ các tổng mới có thể tạo được. Chỉ cần duy trì giá trị $s$ đại diện cho ranh giới của đoạn liên tiếp đó.

#### Trường hợp 2. $x_i>s$

Bây giờ, giả sử đồng xu hiện tại có giá trị lớn hơn $s$.

Chúng ta sẽ chứng minh rằng không thể tạo được tổng $s$ bằng bất kỳ tập con nào của toàn bộ các đồng xu.

Trước tiên, xét những đồng xu đã được xử lý.

Ban đầu, tổng các đồng xu đã xét bằng $0$, tương ứng với $s=1$.

Mỗi khi chúng ta xử lý thành công một đồng xu $x_i$, giá trị $s$ được tăng thêm đúng bằng giá trị đồng xu đó.

Vì vậy, tại mọi thời điểm trước khi dừng thuật toán, tổng giá trị của tất cả đồng xu đã xét bằng

$$
s-1
$$

Điều này có nghĩa là ngay cả khi sử dụng toàn bộ những đồng xu đã xét, chúng ta cũng chỉ tạo được tổng tối đa bằng $s-1$.

Do đó, không thể tạo được tổng $s$ bằng những đồng xu này.

Tiếp theo, xét những đồng xu chưa được xử lý.

Do dãy đã được sắp xếp không giảm, mọi đồng xu còn lại đều có giá trị ít nhất bằng $x_i$.

Mà:

$$
x_i>s
$$

nên mọi đồng xu chưa xét đều có giá trị lớn hơn $s$.

Các đồng xu đều có giá trị dương. Vì vậy, chỉ cần chọn bất kỳ đồng xu chưa xét nào thì tổng nhận được đã lớn hơn $s$.

Việc chọn thêm những đồng xu khác cũng không thể làm giảm tổng này.

Do đó, không có tập con nào chứa đồng xu chưa xét có thể tạo được tổng bằng $s$.

Kết hợp với việc những đồng xu đã xét cũng không thể tạo được $s$, chúng ta kết luận rằng không có cách nào tạo được tổng $s$ từ toàn bộ các đồng xu.

Mặt khác, mọi giá trị nhỏ hơn $s$ đều có thể tạo được theo tính chất đã duy trì.

Vì vậy,

$$
\boxed{s}
$$

chính là tổng nguyên dương nhỏ nhất không thể tạo được.

Chúng ta có thể kết thúc thuật toán ngay tại đây.

### 2.6. Minh họa toàn bộ thuật toán

Xét dãy đồng xu ban đầu:

$$
2,\ 9,\ 1,\ 2,\ 7
$$

Sau khi sắp xếp, ta có:

$$
1,\ 2,\ 2,\ 7,\ 9
$$

Ban đầu:

$$
s=1
$$

Lần lượt xét từng đồng xu:

| Đồng xu hiện tại $x_i$ | Giá trị $s$ trước khi xét | Điều kiện | Giá trị $s$ sau khi xét |
|---:|---:|---|---:|
| 1 | 1 | $1\le1$ | 2 |
| 2 | 2 | $2\le2$ | 4 |
| 2 | 4 | $2\le4$ | 6 |
| 7 | 6 | $7>6$ | Dừng |

Sau khi xử lý ba đồng xu đầu tiên, chúng ta có thể tạo được mọi giá trị trong đoạn

$$
[0,5]
$$

Đồng xu tiếp theo có giá trị $7$, lớn hơn tổng nhỏ nhất hiện tại chưa thể tạo được là $6$.

Do đó, chúng ta không thể tạo được $6$, và những đồng xu còn lại cũng không thể giúp tạo ra giá trị này.

Vậy đáp án là

$$
\boxed{6}
$$

### 2.7. Chứng minh tính đúng đắn

Để chứng minh thuật toán, chúng ta cần xác định những tính chất luôn được duy trì trong quá trình xử lý.

Cụ thể, sau khi xử lý một số đồng xu đầu tiên trong dãy đã sắp xếp, luôn thỏa mãn:

- Mọi số nguyên trong đoạn $[0,s-1]$ đều có thể tạo được.
- Tổng giá trị của tất cả đồng xu đã xét bằng $s-1$.

Trước tiên, xét trạng thái ban đầu.

Ta có $s=1$. Chưa có đồng xu nào được xét nên tổng giá trị các đồng xu đã xét bằng $0$.

Mặt khác, tổng $0$ có thể tạo được bằng cách không chọn đồng xu nào.

Vì vậy, cả hai tính chất trên đều đúng.

Giả sử chúng vẫn đúng trước khi xử lý đồng xu $x_i$.

**Trường hợp 1:** $x_i\le s$.

Như đã phân tích, các tổng có thể tạo được trước đó cùng với các tổng được tạo khi sử dụng thêm $x_i$ sẽ bao phủ toàn bộ đoạn

$$
[0,s+x_i-1]
$$

Đồng thời, tổng giá trị các đồng xu đã xét sau khi thêm $x_i$ là:

$$
(s-1)+x_i=s+x_i-1
$$

Do đó, khi cập nhật

$$
s\leftarrow s+x_i
$$

cả hai tính chất vẫn được duy trì.

**Trường hợp 2:** $x_i>s$.

Những đồng xu đã xét chỉ có tổng giá trị bằng $s-1$, nên không thể tạo được $s$.

Đồng thời, mọi đồng xu chưa xét đều có giá trị lớn hơn $s$, nên cũng không thể sử dụng chúng để tạo ra tổng này.

Vì vậy, $s$ chính là giá trị nhỏ nhất không thể tạo được bằng toàn bộ các đồng xu.

Từ hai trường hợp trên, chúng ta chứng minh được rằng thuật toán luôn duy trì đúng những tính chất cần thiết và xác định chính xác đáp án.

### 2.8. Phân tích độ phức tạp

Gọi $n$ là số lượng đồng xu.

Đầu tiên, việc sắp xếp dãy đồng xu cần

$$
\mathcal{O}(n\log n)
$$

thời gian.

Sau khi sắp xếp, chúng ta duyệt qua mỗi đồng xu tối đa một lần. Mỗi lần duyệt chỉ thực hiện một số phép so sánh và cập nhật có độ phức tạp hằng số.

Do đó, phần xử lý sau khi sắp xếp cần

$$
\mathcal{O}(n)
$$

thời gian.

Tổng độ phức tạp thời gian là

$$
\boxed{\mathcal{O}(n\log n)}
$$

Nếu lưu trữ toàn bộ dãy đồng xu trong một mảng, độ phức tạp bộ nhớ là

$$
\boxed{\mathcal{O}(n)}
$$

Ngoài ra, do tổng giá trị của các đồng xu có thể đạt tới

$$
2\cdot10^5\times10^9=2\cdot10^{14}
$$

nên khi cài đặt cần sử dụng kiểu số nguyên 64-bit để tránh tràn số.

Điểm quan trọng của lời giải không đơn thuần nằm ở việc sử dụng sắp xếp, mà là nhận xét rằng chúng ta có thể tóm tắt một tập hợp rất lớn các tổng có thể tạo được bằng duy nhất một biến $s$.

---

## 3. Tư duy tham lam

### 3.1. Thuật toán tham lam là gì?

Một hướng tiếp cận quan trọng khác trong lập trình thi đấu là thuật toán tham lam.

Ý tưởng của thuật toán tham lam là xây dựng lời giải từng bước. Ở mỗi bước, chúng ta lựa chọn một phương án dựa trên một tiêu chí nhất định, thường là phương án được xem là tốt nhất tại thời điểm hiện tại.

Chẳng hạn, giả sử chúng ta cần lựa chọn một số hoạt động sao cho chúng không bị trùng lặp về thời gian.

Một chiến lược có thể được nghĩ đến là chọn hoạt động có thời lượng ngắn nhất trước, vì hoạt động đó chiếm ít thời gian hơn và có vẻ sẽ để lại nhiều thời gian cho các hoạt động tiếp theo.

Tuy nhiên, một lựa chọn có lợi ở thời điểm hiện tại chưa chắc đã giúp chúng ta đạt được kết quả tốt nhất trên toàn bộ bài toán.

Đây là điểm quan trọng nhất cần hiểu về thuật toán tham lam.

Một thuật toán không trở thành chính xác chỉ vì những lựa chọn của nó có vẻ hợp lý. Chúng ta cần chứng minh rằng tiêu chí lựa chọn đó không làm mất đi khả năng xây dựng lời giải tối ưu.

Bài toán tiếp theo sẽ giúp chúng ta hiểu rõ hơn vấn đề này.

### 3.2. Ví dụ: CSES - Movie Festival

Đề bài: [CSES - Movie Festival](https://cses.fi/problemset/task/1629)

Cho $n$ bộ phim. Mỗi bộ phim có thời gian bắt đầu $a_i$ và thời gian kết thúc $b_i$.

Nhiệm vụ của chúng ta là xác định số lượng bộ phim lớn nhất mà một người có thể xem trọn vẹn.

Vì chúng ta không thể xem đồng thời hai bộ phim bị trùng thời gian, nên những bộ phim được lựa chọn phải không bị trùng lặp về thời gian.

Ta biểu diễn một bộ phim bằng khoảng thời gian:

$$
[a_i,b_i]
$$

Trong đó:

- $a_i$ là thời điểm bắt đầu.
- $b_i$ là thời điểm kết thúc.

Ví dụ, xét hai bộ phim:

$$
A=[1,5]
$$

và

$$
B=[5,8]
$$

Chúng ta có thể xem cả hai bộ phim vì phim thứ nhất kết thúc tại thời điểm $5$, đúng bằng thời điểm bộ phim thứ hai bắt đầu.

Theo quy định của bài toán, một bộ phim mới có thể bắt đầu ngay khi bộ phim trước đó kết thúc.

Vì vậy, hai bộ phim liên tiếp có thể được xem trọn vẹn khi:

$$
\boxed{a_{\text{tiếp theo}}\ge b_{\text{trước đó}}}
$$

Mục tiêu của chúng ta là lựa chọn được nhiều bộ phim nhất sao cho tất cả chúng đều tương thích về thời gian.

### 3.3. Tại sao không thể sử dụng vét cạn?

Với mỗi bộ phim, chúng ta có hai lựa chọn:

- Chọn bộ phim đó.
- Không chọn bộ phim đó.

Do đó, với $n$ bộ phim, có tổng cộng

$$
2^n
$$

tập hợp lựa chọn khác nhau.

Về mặt lý thuyết, chúng ta có thể duyệt tất cả các tập hợp này, kiểm tra xem những bộ phim được chọn có trùng thời gian hay không và giữ lại tập hợp có số lượng phần tử lớn nhất.

Tuy nhiên, giới hạn của bài toán là

$$
1\le n\le2\cdot10^5
$$

Với kích thước dữ liệu này, cách tiếp cận vét cạn theo tập con là hoàn toàn không khả thi.

Chúng ta cần tìm một chiến lược lựa chọn giúp xây dựng đáp án mà không phải xét toàn bộ các trường hợp.

### 3.4. Ý tưởng tham lam đầu tiên: Chọn bộ phim có thời lượng ngắn nhất

Một hướng suy nghĩ khá tự nhiên là chọn bộ phim có thời lượng ngắn nhất.

Thời lượng của bộ phim thứ $i$ được xác định bởi:

$$
d_i=b_i-a_i
$$

Lý do của chiến lược này là:

Nếu lựa chọn một bộ phim có thời lượng ngắn, chúng ta sẽ sử dụng ít thời gian hơn. Vì vậy, phần thời gian còn lại có vẻ sẽ đủ để lựa chọn thêm nhiều bộ phim khác.

Tuy nhiên, cách suy luận này chưa xét đến vị trí của bộ phim trên dòng thời gian.

Hãy xét ví dụ sau:

| Bộ phim | Thời gian bắt đầu | Thời gian kết thúc | Thời lượng |
|---|---:|---:|---:|
| $A$ | 1 | 5 | 4 |
| $B$ | 4 | 6 | 2 |
| $C$ | 5 | 10 | 5 |

Bộ phim $B$ có thời lượng ngắn nhất.

Nếu lựa chọn:

$$
B=[4,6]
$$

chúng ta không thể xem phim $A$ hoặc $C$, vì cả hai đều bị trùng thời gian với $B$.

Như vậy, chiến lược này chỉ giúp chúng ta lựa chọn được một bộ phim.

Tuy nhiên, nếu lựa chọn:

$$
A=[1,5]
$$

và sau đó là:

$$
C=[5,10]
$$

thì chúng ta có thể xem được cả hai bộ phim vì thời điểm bắt đầu của $C$ bằng thời điểm kết thúc của $A$.

Do đó, kết quả tối ưu là hai bộ phim.

Ví dụ trên cho thấy việc lựa chọn bộ phim có thời lượng ngắn nhất không phải lúc nào cũng đem lại kết quả tối ưu.

Nguyên nhân nằm ở chỗ **thời lượng của một bộ phim không đủ để xác định mức độ ảnh hưởng của nó đến những lựa chọn tiếp theo**.

Một bộ phim có thể rất ngắn nhưng lại nằm ở một vị trí không thuận lợi trên dòng thời gian.

Vậy chúng ta cần thay đổi tiêu chí lựa chọn.

### 3.5. Quan sát quan trọng: Ưu tiên bộ phim kết thúc sớm nhất

Thay vì lựa chọn bộ phim có thời lượng ngắn nhất, hãy xét bộ phim có thời gian kết thúc sớm nhất.

Nói cách khác, trong những bộ phim hiện tại có thể lựa chọn, chúng ta ưu tiên bộ phim kết thúc trước các bộ phim còn lại.

Tại sao cách lựa chọn này lại hợp lý?

Giả sử chúng ta có hai bộ phim:

$$
A=[a_1,b_1]
$$

và

$$
B=[a_2,b_2]
$$

trong đó:

$$
b_1\le b_2
$$

Nếu lựa chọn $A$, chúng ta sẽ kết thúc việc xem phim không muộn hơn so với khi lựa chọn $B$.

Điều này có nghĩa là mọi bộ phim có thể xem sau $B$ cũng đều có thể xem sau $A$, với điều kiện chúng tương thích với $B$.

Để thấy rõ hơn, giả sử có một bộ phim tiếp theo $C$ bắt đầu tại thời điểm $a_3$, và phim này có thể xem sau $B$.

Khi đó:

$$
a_3\ge b_2
$$

Mặt khác:

$$
b_1\le b_2
$$

Suy ra:

$$
a_3\ge b_1
$$

Vì vậy, $C$ cũng có thể xem sau $A$.

Chúng ta có thể rút ra nhận xét quan trọng:

**Việc lựa chọn bộ phim kết thúc sớm nhất không làm mất đi bất kỳ cơ hội xem phim nào mà chúng ta có thể đạt được nếu lựa chọn một bộ phim kết thúc muộn hơn.**

Đây chính là cơ sở để xây dựng chiến lược tham lam cho bài toán.

### 3.6. Xây dựng thuật toán

Từ nhận xét trên, chúng ta xây dựng thuật toán theo các bước sau.

**Bước 1. Sắp xếp các bộ phim theo thời gian kết thúc.**

Sắp xếp các bộ phim theo thứ tự không giảm của thời gian kết thúc:

$$
b_1\le b_2\le\cdots\le b_n
$$

Sau khi sắp xếp, những bộ phim kết thúc sớm hơn sẽ được xét trước.

**Bước 2. Lựa chọn bộ phim đầu tiên.**

Chúng ta lựa chọn bộ phim đầu tiên trong dãy đã sắp xếp.

Gọi $t$ là thời gian kết thúc của bộ phim được lựa chọn gần nhất.

Ban đầu:

$$
t=b_1
$$

Đồng thời, số bộ phim đã lựa chọn bằng $1$.

**Bước 3. Xét các bộ phim còn lại.**

Với mỗi bộ phim tiếp theo $i$, chúng ta kiểm tra thời gian bắt đầu $a_i$.

Có hai trường hợp:

- Nếu

$$
a_i\ge t
$$

bộ phim hiện tại bắt đầu sau khi bộ phim trước đó kết thúc. Vì vậy, chúng ta có thể lựa chọn bộ phim này và cập nhật:

$$
t=b_i
$$

- Ngược lại, nếu

$$
a_i<t
$$

bộ phim hiện tại bị trùng thời gian với bộ phim đã lựa chọn gần nhất. Do đó, chúng ta bỏ qua bộ phim này.

**Bước 4. Tiếp tục cho đến khi xét hết các bộ phim.**

Sau khi duyệt toàn bộ danh sách, số lượng bộ phim được lựa chọn chính là đáp án.

Điểm đáng chú ý là chúng ta không cần quay lại thay đổi những bộ phim đã lựa chọn trước đó.

Nhờ tính chất của tiêu chí kết thúc sớm nhất, mỗi lựa chọn đều bảo toàn khả năng đạt được một lời giải tối ưu.

### 3.7. Minh họa thuật toán

Xét dữ liệu đầu vào:

```text
3
1 5
4 9
5 8
```

Ba bộ phim tương ứng là:

$$
A=[1,5]
$$

$$
B=[4,9]
$$

$$
C=[5,8]
$$

Đầu tiên, chúng ta sắp xếp theo thời gian kết thúc:

| Bộ phim | Thời gian bắt đầu | Thời gian kết thúc |
|---|---:|---:|
| $A$ | 1 | 5 |
| $C$ | 5 | 8 |
| $B$ | 4 | 9 |

Chúng ta lựa chọn $A$ vì đây là bộ phim kết thúc sớm nhất.

Khi đó:

$$
t=5
$$

Tiếp theo, xét bộ phim $C$.

Ta có:

$$
a_C=5\ge5=t
$$

Vì vậy, bộ phim $C$ có thể được lựa chọn.

Sau khi lựa chọn, cập nhật:

$$
t=8
$$

Cuối cùng, xét bộ phim $B$.

Ta có:

$$
a_B=4<8=t
$$

Do đó, bộ phim $B$ bị trùng thời gian với bộ phim được lựa chọn gần nhất và không thể xem trọn vẹn. Chúng ta bỏ qua bộ phim này.

Như vậy, hai bộ phim được lựa chọn là:

$$
A,\ C
$$

Vậy đáp án là:

$$
\boxed{2}
$$

### 3.8. Chứng minh tính đúng đắn

Đối với thuật toán tham lam, một trong những cách phổ biến để chứng minh tính đúng đắn là sử dụng **lập luận thay thế**.

Ý tưởng của phương pháp này là chứng minh rằng chúng ta có thể thay thế một lựa chọn trong lời giải tối ưu bằng lựa chọn của thuật toán tham lam mà không làm giảm chất lượng của lời giải.

Trước tiên, xét bộ phim đầu tiên được thuật toán tham lam lựa chọn. Gọi bộ phim đó là $G$, có thời gian kết thúc là $b_G$.

Do thuật toán lựa chọn bộ phim có thời gian kết thúc sớm nhất, chúng ta có:

$$
b_G\le b_i
$$

với mọi bộ phim $i$ khác.

Bây giờ, xét một lời giải tối ưu bất kỳ.

Gọi $\mathcal{O}$ là bộ phim đầu tiên được lựa chọn trong lời giải tối ưu đó.

Vì $G$ là bộ phim kết thúc sớm nhất, nên:

$$
b_G\le b_O
$$

Giả sử lời giải tối ưu lựa chọn các bộ phim theo thứ tự:

$$
\mathcal{O},\ M_2,\ M_3,\ldots,M_k
$$

Do đây là một lời giải hợp lệ, bộ phim thứ hai phải bắt đầu sau khi bộ phim đầu tiên kết thúc:

$$
a_{M_2}\ge b_O
$$

Kết hợp với:

$$
b_G\le b_O
$$

ta có:

$$
a_{M_2}\ge b_G
$$

Điều này có nghĩa là bộ phim $M_2$ vẫn có thể được xem sau khi lựa chọn $G$.

Các bộ phim còn lại cũng không bị ảnh hưởng vì mối quan hệ về thời gian giữa $M_2,M_3,\ldots,M_k$ vẫn được giữ nguyên.

Như vậy, chúng ta có thể thay thế $\mathcal{O}$ bằng $G$, tạo thành lời giải mới:

$$
G,\ M_2,\ M_3,\ldots,M_k
$$

Lời giải mới vẫn hợp lệ và có đúng số lượng bộ phim như lời giải tối ưu ban đầu.

Do đó, **luôn tồn tại một lời giải tối ưu bắt đầu bằng bộ phim mà thuật toán tham lam lựa chọn**.

Sau khi lựa chọn $G$, chúng ta chỉ cần quan tâm đến những bộ phim có thời gian bắt đầu không nhỏ hơn $b_G$.

Phần bài toán còn lại có cấu trúc hoàn toàn tương tự bài toán ban đầu, chỉ khác ở chỗ số lượng bộ phim cần xét đã giảm đi.

Vì vậy, chúng ta có thể tiếp tục áp dụng cùng một lập luận cho phần bài toán còn lại.

Lặp lại quá trình này, chúng ta chứng minh được rằng mỗi lựa chọn của thuật toán tham lam đều có thể xuất hiện trong một lời giải tối ưu.

Suy ra, toàn bộ thuật toán luôn tìm được số lượng bộ phim lớn nhất có thể xem.

### 3.9. Phân tích độ phức tạp

Gọi $n$ là số lượng bộ phim.

Đầu tiên, việc sắp xếp các bộ phim theo thời gian kết thúc cần:

$$
\mathcal{O}(n\log n)
$$

thời gian.

Sau khi sắp xếp, chúng ta duyệt qua mỗi bộ phim đúng một lần. Mỗi lần xét chỉ cần thực hiện một phép so sánh và có thể cập nhật biến lưu thời gian kết thúc gần nhất.

Do đó, quá trình lựa chọn cần:

$$
\mathcal{O}(n)
$$

thời gian.

Tổng độ phức tạp thời gian của thuật toán là:

$$
\boxed{\mathcal{O}(n\log n)}
$$

Việc lưu trữ danh sách các bộ phim cần:

$$
\boxed{\mathcal{O}(n)}
$$

bộ nhớ.

Nhận xét quan trọng của bài toán là vị trí của bộ phim trên dòng thời gian có ý nghĩa quan trọng hơn thời lượng của nó. Việc ưu tiên bộ phim kết thúc sớm nhất giúp duy trì nhiều cơ hội lựa chọn các bộ phim tiếp theo.

---

## 4. Những kinh nghiệm khi giải quyết bài toán Ad-hoc

### 4.1. Một nhận xét cần được chứng minh

Qua hai bài toán trên, chúng ta có thể thấy rằng việc tìm ra một nhận xét phù hợp có thể giúp đơn giản hóa đáng kể bài toán.

Ở Missing Coin Sum, chúng ta không cần liệt kê toàn bộ các tổng có thể tạo được từ các tập con. Thay vào đó, chỉ cần duy trì một đoạn liên tiếp các giá trị có thể tạo được.

Ở Movie Festival, chúng ta không cần xét tất cả các tập hợp phim có thể lựa chọn. Thay vào đó, chúng ta sử dụng một tiêu chí tham lam được chứng minh là luôn bảo toàn lời giải tối ưu.

Tuy nhiên, cần phân biệt giữa việc tìm ra một nhận xét và chứng minh nhận xét đó đúng.

Ví dụ, chiến lược lựa chọn bộ phim có thời lượng ngắn nhất ban đầu có vẻ hợp lý. Nhưng phản ví dụ đã cho thấy chiến lược này có thể dẫn đến kết quả không tối ưu.

Vì vậy, khi tìm được một nhận xét, chúng ta nên đặt ra những câu hỏi:

- Nhận xét này có đúng với mọi dữ liệu đầu vào hợp lệ không?
- Có thể xây dựng một phản ví dụ để bác bỏ nó không?
- Việc áp dụng nhận xét có làm mất đi những khả năng cần thiết để đạt được lời giải tối ưu không?
- Có thể giải thích tại sao thuật toán không bỏ sót một lời giải tốt hơn không?

Việc thử nghiệm với các bộ dữ liệu nhỏ rất hữu ích để phát hiện quy luật và kiểm tra những giả thiết ban đầu. Tuy nhiên, một nhận xét đúng trên nhiều ví dụ vẫn chưa đủ để chứng minh tính đúng đắn của thuật toán.

Chúng ta vẫn cần một lập luận tổng quát.

### 4.2. Hai hướng tư duy quan trọng

Hai bài toán trong tài liệu minh họa hai cách tiếp cận khác nhau.

**Hướng thứ nhất: Duy trì một tính chất luôn đúng.**

Trong Missing Coin Sum, chúng ta duy trì tính chất rằng mọi giá trị từ $0$ đến $s-1$ đều có thể tạo được.

Đồng thời, tổng giá trị của những đồng xu đã xét luôn bằng $s-1$.

Thay vì lưu trữ một lượng lớn các tổng có thể tạo thành, chúng ta chỉ cần sử dụng một biến $s$ để biểu diễn thông tin quan trọng nhất.

Đây là ví dụ về cách sử dụng một tính chất bất biến để giảm lượng thông tin cần quản lý trong thuật toán.

**Hướng thứ hai: Chứng minh một lựa chọn tham lam.**

Trong Movie Festival, chúng ta ưu tiên bộ phim kết thúc sớm nhất.

Tính đúng đắn của lựa chọn này được chứng minh bằng lập luận thay thế: chúng ta có thể thay thế bộ phim đầu tiên trong một lời giải tối ưu bằng bộ phim kết thúc sớm nhất mà không làm giảm số lượng bộ phim được lựa chọn.

Điều này cho thấy một lựa chọn mang tính cục bộ vẫn có thể dẫn đến lời giải tối ưu toàn cục nếu chúng ta chứng minh được tính chất phù hợp.

### 4.3. Chiến lược tiếp cận các bài toán mới

Khi gặp một bài toán chưa quen thuộc, chúng ta không nên vội vàng giả định rằng mình phải sử dụng một thuật toán cụ thể.

Thay vào đó, hãy bắt đầu từ chính yêu cầu của đề bài.

Cần xác định thông tin nào thực sự quan trọng, những tính chất nào được duy trì trong quá trình xử lý và liệu việc sắp xếp hoặc tổ chức lại dữ liệu có thể làm xuất hiện một mối quan hệ hữu ích hay không.

Nếu tìm được một chiến lược có vẻ hợp lý, hãy kiểm tra nó bằng những ví dụ nhỏ và chủ động tìm kiếm các trường hợp có thể khiến chiến lược đó thất bại.

Sau khi xác định được hướng giải quyết phù hợp, cần chứng minh tính đúng đắn trước khi tập trung vào các chi tiết cài đặt.

Đặc biệt, hãy chú ý đến những câu hỏi sau:

1. **Thuật toán đang duy trì điều gì?** Xác định ý nghĩa của từng trạng thái hoặc biến quan trọng.
2. **Tại sao mỗi lựa chọn lại hợp lệ?** Giải thích những thông tin nào được sử dụng để đưa ra lựa chọn đó.
3. **Tại sao có thể kết thúc thuật toán?** Xác định điều gì đảm bảo kết quả hiện tại đã là kết quả cuối cùng.
4. **Tại sao kết quả luôn chính xác hoặc tối ưu?** Xây dựng một lập luận áp dụng được cho mọi dữ liệu đầu vào hợp lệ.
5. **Độ phức tạp có phù hợp không?** So sánh thời gian và bộ nhớ cần sử dụng với giới hạn của đề bài.

Những câu hỏi này tạo thành một khung tư duy hữu ích khi tiếp cận các bài toán không có cấu trúc thuật toán quen thuộc.

---

## 5. Kết luận

Ad-hoc là một nhóm bài toán quan trọng trong lập trình thi đấu vì chúng không chỉ đánh giá khả năng vận dụng các thuật toán đã học, mà còn thử thách khả năng quan sát, phân tích và giải quyết những vấn đề chưa quen thuộc.

Không tồn tại một chiến thuật chung có thể giải quyết mọi bài toán Ad-hoc. Có bài toán chỉ cần một nhận xét toán học, có bài toán cần sử dụng tư duy tham lam, phân tích các trường hợp hoặc kết hợp nhiều kỹ thuật khác nhau.

Hai bài toán được trình bày trong tài liệu minh họa rõ sự khác biệt này:

- **Missing Coin Sum:** Sử dụng tính chất của các tổng có thể tạo được để duy trì một đoạn giá trị liên tiếp, qua đó thay thế việc duyệt toàn bộ các tập con.
- **Movie Festival:** Sử dụng chiến lược lựa chọn bộ phim kết thúc sớm nhất và chứng minh tính tối ưu bằng lập luận thay thế.

Bài học quan trọng nhất là chúng ta không nên bắt đầu quá trình giải quyết một bài toán bằng giả định rằng phải sử dụng một thuật toán cụ thể nào đó.

Thay vào đó, hãy bắt đầu từ việc hiểu rõ bài toán, xây dựng các ví dụ nhỏ, quan sát những tính chất đặc biệt và tìm cách chứng minh các nhận xét của mình.

Chính khả năng nhận diện và khai thác những tính chất đó là nền tảng quan trọng để giải quyết các bài toán Ad-hoc trong lập trình thi đấu.

---

## Nguồn tham khảo

- [VNOI - Tham lam](https://wiki.vnoi.info/algo/greedy-new).
