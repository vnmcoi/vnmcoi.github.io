# Hình học nâng cao

## 1. Tổng quan về hình học nâng cao

### 1.1. Phạm vi kiến thức

Trong tài liệu trước, chúng ta đã tìm hiểu những kiến thức hình học cơ bản như điểm, đường thẳng, đoạn thẳng, góc, tam giác, hình chữ nhật và đường tròn.

Tuy nhiên, khi tiếp cận những bài toán hình học trong lập trình thi đấu, chúng ta cần sử dụng nhiều kiến thức sâu hơn, đặc biệt là những kiến thức liên quan đến phương pháp tọa độ.

Thay vì chỉ quan sát hình vẽ và sử dụng các định lý hình học để chứng minh, chúng ta có thể biểu diễn các đối tượng hình học bằng những đại lượng toán học như:

- Tọa độ của điểm.
- Vectơ.
- Phương trình đường thẳng.
- Phương trình đường tròn.
- Tích vô hướng và tích có hướng.
- Khoảng cách và góc.
- Phương trình các đường cong.

Khi chuyển những đối tượng hình học thành các biểu thức toán học, chúng ta có thể sử dụng các phép tính để xác định vị trí tương đối, tìm giao điểm, tính diện tích và giải quyết nhiều bài toán khác.

Đây chính là nền tảng của hình học tính toán trong lập trình thi đấu.

### 1.2. Mối liên hệ với chương trình Toán phổ thông

Trong chương trình Toán mới, những kiến thức có liên quan đến hình học được phân bố xuyên suốt ba năm học.

**Lớp 10: Hình học phẳng và phương pháp tọa độ.**

Một số nội dung quan trọng bao gồm:

- Hệ thức lượng trong tam giác.
- Định lý sin và định lý cosin.
- Các phép toán vectơ trong mặt phẳng.
- Tích vô hướng của hai vectơ.
- Tọa độ của vectơ.
- Phương trình tổng quát và phương trình tham số của đường thẳng.
- Vị trí tương đối giữa hai đường thẳng.
- Góc giữa hai đường thẳng.
- Khoảng cách từ một điểm đến một đường thẳng.
- Phương trình đường tròn.
- Ba đường conic: elip, parabol và hypebol.

Đây là phần kiến thức có tính ứng dụng trực tiếp cao trong các bài toán hình học phẳng. [Tham khảo chương trình Toán lớp 10](https://navi.edu.vn/thu-vien/wp-content/uploads/2024/08/chuong-trinh-moi-gdpt-2018-mon-toan-lop-10.pdf).

**Lớp 11: Hình học không gian Euclid.**

Nội dung chủ yếu tập trung vào những mối quan hệ giữa điểm, đường thẳng và mặt phẳng trong không gian.

Một số kiến thức quan trọng:

- Vị trí tương đối giữa hai đường thẳng trong không gian.
- Quan hệ song song giữa đường thẳng và mặt phẳng.
- Quan hệ song song giữa hai mặt phẳng.
- Quan hệ vuông góc trong không gian.
- Góc giữa hai đường thẳng.
- Góc giữa đường thẳng và mặt phẳng.
- Góc giữa hai mặt phẳng.
- Khoảng cách trong không gian.
- Phép chiếu song song và phép chiếu vuông góc.
- Thể tích của một số hình khối.

Đây là nền tảng để hiểu các bài toán hình học không gian trước khi chuyển chúng sang phương pháp tọa độ. [Tham khảo chương trình Toán lớp 11](https://navi.edu.vn/thu-vien/wp-content/uploads/2024/08/chuong-trinh-moi-gdpt-2018-mon-toan-lop-11.pdf).

**Lớp 12: Phương pháp tọa độ trong không gian.**

Ở lớp 12, chúng ta tiếp tục sử dụng vectơ nhưng mở rộng từ mặt phẳng sang không gian ba chiều.

Những nội dung quan trọng bao gồm:

- Tọa độ vectơ trong không gian.
- Các phép toán trên vectơ.
- Tích vô hướng của hai vectơ.
- Phương trình mặt phẳng.
- Phương trình đường thẳng trong không gian.
- Vị trí tương đối của hai đường thẳng.
- Góc giữa hai đường thẳng, đường thẳng và mặt phẳng, hai mặt phẳng.
- Khoảng cách từ một điểm đến một mặt phẳng.
- Phương trình mặt cầu.

Đây là nền tảng để giải quyết những bài toán hình học trong hệ tọa độ $Oxyz$. [Tham khảo chương trình Toán lớp 12](https://navi.edu.vn/thu-vien/wp-content/uploads/2024/08/chuong-trinh-moi-gdpt-2018-mon-toan-lop-12.pdf).

Trong tài liệu này, chúng ta sẽ ưu tiên những kiến thức có thể chuyển trực tiếp thành các phép tính trên tọa độ và vectơ. Những nội dung hình học không gian thuần túy vẫn được giới thiệu để tạo nền tảng cho các phần mở rộng.

---

## 2. Vectơ trong mặt phẳng

### 2.1. Vectơ là gì?

Vectơ là một đại lượng có hướng, được biểu diễn bằng một đoạn thẳng có hướng.

Một vectơ được xác định bởi:

- Điểm đầu.
- Điểm cuối.
- Hướng.
- Độ dài.

Ví dụ, vectơ $\overrightarrow{AB}$ là vectơ có điểm đầu tại $A$ và điểm cuối tại $B$.

Trong hình học tọa độ, vectơ có vai trò rất quan trọng vì chúng giúp biểu diễn hướng di chuyển và mối quan hệ giữa các điểm.

Giả sử có hai điểm:

$$
A(x_1,y_1)
$$

$$
B(x_2,y_2)
$$

Khi đó, tọa độ vectơ $\overrightarrow{AB}$ được xác định bằng cách lấy tọa độ điểm cuối trừ tọa độ điểm đầu:

$$
\boxed{
\overrightarrow{AB}=(x_2-x_1,\ y_2-y_1)
}
$$

Ví dụ, cho:

$$
A(1,2),\qquad B(5,7)
$$

Ta có:

$$
\overrightarrow{AB}=(5-1,\ 7-2)
$$

Do đó:

$$
\boxed{\overrightarrow{AB}=(4,5)}
$$

### 2.2. Độ dài vectơ

Độ dài của một vectơ chính là độ dài đoạn thẳng mà nó biểu diễn.

Với vectơ:

$$
\vec u=(x,y)
$$

Độ dài của vectơ được tính bằng định lý Pythagore:

$$
\boxed{|\vec u|=\sqrt{x^2+y^2}}
$$

Ví dụ:

$$
\vec u=(3,4)
$$

Khi đó:

$$
|\vec u|=\sqrt{3^2+4^2}
$$

Suy ra:

$$
\boxed{|\vec u|=5}
$$

Nếu biết tọa độ hai điểm $A,B$, chúng ta cũng có thể tính khoảng cách giữa chúng bằng chính công thức độ dài vectơ:

$$
\boxed{
AB=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}
}
$$

### 2.3. Các phép toán trên vectơ

Giả sử có hai vectơ:

$$
\vec u=(x_1,y_1)
$$

$$
\vec v=(x_2,y_2)
$$

**Phép cộng vectơ**

Hai vectơ được cộng bằng cách cộng các tọa độ tương ứng:

$$
\boxed{
\vec u+\vec v=(x_1+x_2,\ y_1+y_2)
}
$$

**Phép trừ vectơ**

Tương tự, phép trừ được thực hiện bằng cách lấy hiệu các tọa độ tương ứng:

$$
\boxed{
\vec u-\vec v=(x_1-x_2,\ y_1-y_2)
}
$$

**Nhân vectơ với một số**

Với số thực $k$:

$$
\boxed{
k\vec u=(kx_1,ky_1)
}
$$

Những phép toán này giúp chúng ta biểu diễn các phép biến đổi hình học bằng các phép tính đại số đơn giản.

### 2.4. Tích vô hướng

Tích vô hướng là phép toán giữa hai vectơ, cho kết quả là một số thực.

Giả sử:

$$
\vec u=(x_1,y_1)
$$

$$
\vec v=(x_2,y_2)
$$

Tích vô hướng được tính bằng:

$$
\boxed{
\vec u\cdot\vec v=x_1x_2+y_1y_2
}
$$

Ngoài cách tính bằng tọa độ, tích vô hướng còn có mối liên hệ với góc giữa hai vectơ:

$$
\boxed{
\vec u\cdot\vec v
=
|\vec u||\vec v|\cos\alpha
}
$$

Trong đó, $\alpha$ là góc giữa hai vectơ.

Từ công thức này, chúng ta có thể sử dụng tích vô hướng để xác định góc và kiểm tra quan hệ vuông góc.

**Ứng dụng thứ nhất: Kiểm tra hai vectơ vuông góc.**

Nếu hai vectơ vuông góc, góc giữa chúng bằng $90^\circ$.

Ta có:

$$
\cos90^\circ=0
$$

Suy ra:

$$
\boxed{\vec u\cdot\vec v=0}
$$

Vì vậy, chỉ cần kiểm tra tích vô hướng bằng $0$, chúng ta có thể kết luận hai vectơ khác vectơ không vuông góc với nhau.

**Ứng dụng thứ hai: Tính góc giữa hai vectơ.**

Từ công thức tích vô hướng:

$$
\boxed{
\cos\alpha=
\frac{\vec u\cdot\vec v}
{|\vec u||\vec v|}
}
$$

Do đó:

$$
\boxed{
\alpha=
\arccos\left(
\frac{\vec u\cdot\vec v}
{|\vec u||\vec v|}
\right)
}
$$

Công thức này yêu cầu cả hai vectơ đều khác vectơ không.

Ví dụ, cho:

$$
\vec u=(1,0),\qquad \vec v=(0,1)
$$

Ta có:

$$
\vec u\cdot\vec v=0
$$

Vì vậy, góc giữa hai vectơ bằng:

$$
\boxed{90^\circ}
$$

### 2.5. Tích có hướng trong mặt phẳng

Ngoài tích vô hướng, chúng ta còn có một phép tính rất hữu ích trong hình học tính toán là tích có hướng trong mặt phẳng.

Giả sử:

$$
\vec u=(x_1,y_1)
$$

$$
\vec v=(x_2,y_2)
$$

Chúng ta định nghĩa:

$$
\boxed{
cross(\vec u,\vec v)=x_1y_2-y_1x_2
}
$$

Kết quả của phép tính này là một số thực.

Điểm quan trọng là dấu của kết quả cho chúng ta biết hướng quay từ vectơ $\vec u$ sang vectơ $\vec v$.

Có ba trường hợp:

- Nếu kết quả dương, $\vec v$ nằm về phía trái của hướng $\vec u$.
- Nếu kết quả âm, $\vec v$ nằm về phía phải của hướng $\vec u$.
- Nếu kết quả bằng $0$, hai vectơ cùng phương.

Ví dụ:

$$
\vec u=(1,0),\qquad\vec v=(0,1)
$$

Ta có:

$$
cross(\vec u,\vec v)=1\cdot1-0\cdot0=1
$$

Kết quả dương cho thấy hướng quay từ $\vec u$ sang $\vec v$ là ngược chiều kim đồng hồ.

**Ứng dụng quan trọng: Kiểm tra ba điểm thẳng hàng.**

Cho ba điểm:

$$
A,\ B,\ C
$$

Chúng ta xây dựng hai vectơ:

$$
\overrightarrow{AB}
$$

và:

$$
\overrightarrow{AC}
$$

Ba điểm thẳng hàng khi hai vectơ này cùng phương.

Do đó:

$$
\boxed{
cross(\overrightarrow{AB},\overrightarrow{AC})=0
}
$$

Đây là một phép kiểm tra rất quan trọng trong các bài toán hình học tọa độ.

---

## 3. Đường thẳng trong mặt phẳng tọa độ

### 3.1. Phương trình tổng quát của đường thẳng

Trong mặt phẳng tọa độ, một đường thẳng có thể được biểu diễn bằng phương trình:

$$
\boxed{Ax+By+C=0}
$$

Trong đó:

$$
A^2+B^2>0
$$

Các hệ số $A,B,C$ xác định vị trí của đường thẳng.

Vectơ:

$$
\vec n=(A,B)
$$

được gọi là vectơ pháp tuyến của đường thẳng.

Vectơ pháp tuyến có đặc điểm là vuông góc với mọi vectơ chỉ phương của đường thẳng.

Do đó, nếu biết một điểm thuộc đường thẳng và một vectơ pháp tuyến, chúng ta có thể xây dựng phương trình đường thẳng.

Giả sử đường thẳng đi qua:

$$
M(x_0,y_0)
$$

và có vectơ pháp tuyến:

$$
\vec n=(A,B)
$$

Khi đó, phương trình đường thẳng là:

$$
\boxed{
A(x-x_0)+B(y-y_0)=0
}
$$

### 3.2. Phương trình đường thẳng theo hệ số góc

Một đường thẳng không thẳng đứng có thể được biểu diễn dưới dạng:

$$
\boxed{y=kx+b}
$$

Trong đó:

- $k$ là hệ số góc.
- $b$ là tung độ giao điểm với trục tung.

Hệ số góc cho biết mức độ nghiêng của đường thẳng so với phương ngang.

Cụ thể:

- Nếu $k>0$, đường thẳng có xu hướng đi lên từ trái sang phải.
- Nếu $k<0$, đường thẳng có xu hướng đi xuống từ trái sang phải.
- Nếu $k=0$, đường thẳng song song với trục hoành.

Với hai điểm:

$$
A(x_1,y_1),\qquad B(x_2,y_2)
$$

nếu $x_1\ne x_2$, hệ số góc là:

$$
\boxed{
k=\frac{y_2-y_1}{x_2-x_1}
}
$$

Cần chú ý rằng đường thẳng đứng không thể biểu diễn dưới dạng $y=kx+b$ vì khi đó $x_1=x_2$.

Đường thẳng đứng có phương trình:

$$
\boxed{x=c}
$$

Do vậy, trong lập trình, phương trình tổng quát hoặc biểu diễn bằng vectơ thường linh hoạt hơn cách sử dụng hệ số góc.

### 3.3. Phương trình tham số của đường thẳng

Giả sử đường thẳng đi qua điểm:

$$
P(x_0,y_0)
$$

và có vectơ chỉ phương:

$$
\vec u=(a,b)
$$

Khi đó, mọi điểm $M(x,y)$ thuộc đường thẳng đều có thể biểu diễn dưới dạng:

$$
\overrightarrow{PM}=t\vec u
$$

với $t$ là một số thực.

Do đó:

$$
\boxed{
\begin{cases}
x=x_0+at\\
y=y_0+bt
\end{cases}
}
$$

Đây được gọi là phương trình tham số của đường thẳng.

Phương pháp này đặc biệt hữu ích khi chúng ta cần xét giao điểm giữa hai đường thẳng hoặc giữa đường thẳng và đoạn thẳng.

### 3.4. Vị trí tương đối giữa hai đường thẳng

Giả sử có hai đường thẳng được biểu diễn bởi:

$$
d_1:A_1x+B_1y+C_1=0
$$

$$
d_2:A_2x+B_2y+C_2=0
$$

Có ba trường hợp chính.

**Trường hợp 1: Hai đường thẳng cắt nhau.**

Hai đường thẳng có một điểm chung duy nhất.

Điều kiện để hai đường thẳng cắt nhau là:

$$
\boxed{A_1B_2-A_2B_1\ne0}
$$

**Trường hợp 2: Hai đường thẳng song song phân biệt.**

Hai đường thẳng không có điểm chung và có cùng phương.

**Trường hợp 3: Hai đường thẳng trùng nhau.**

Hai đường thẳng có toàn bộ các điểm chung.

Trong lập trình, thay vì kiểm tra riêng từng hệ số, chúng ta có thể sử dụng định thức hoặc vectơ để xác định quan hệ giữa chúng.

### 3.5. Góc giữa hai đường thẳng

Giả sử hai đường thẳng có các vectơ chỉ phương:

$$
\vec u=(a_1,b_1)
$$

$$
\vec v=(a_2,b_2)
$$

Góc giữa hai đường thẳng được chọn là góc không tù.

Từ công thức tích vô hướng, chúng ta có:

$$
\boxed{
\cos\alpha=
\frac{|\vec u\cdot\vec v|}
{|\vec u||\vec v|}
}
$$

Dấu giá trị tuyệt đối được sử dụng vì chúng ta đang xét góc nhỏ hơn hoặc bằng $90^\circ$ giữa hai đường thẳng, không phụ thuộc vào hướng lựa chọn của các vectơ chỉ phương.

Thay tọa độ vào, ta có:

$$
\boxed{
\cos\alpha=
\frac{|a_1a_2+b_1b_2|}
{\sqrt{a_1^2+b_1^2}\sqrt{a_2^2+b_2^2}}
}
$$

Đây là một ứng dụng trực tiếp của tích vô hướng.

### 3.6. Khoảng cách từ một điểm đến đường thẳng

Giả sử đường thẳng có phương trình:

$$
Ax+By+C=0
$$

và điểm cần xét là:

$$
M(x_0,y_0)
$$

Khoảng cách từ điểm $M$ đến đường thẳng là độ dài đoạn vuông góc kẻ từ $M$ đến đường thẳng đó.

Công thức được xác định bởi:

$$
\boxed{
d(M,d)=
\frac{|Ax_0+By_0+C|}
{\sqrt{A^2+B^2}}
}
$$

Công thức này rất hữu ích khi chúng ta cần kiểm tra:

- Một điểm có nằm trên đường thẳng hay không.
- Một điểm nằm cách đường thẳng bao xa.
- Một đường tròn có cắt đường thẳng hay không.
- Một điểm có nằm trong một miền được giới hạn bởi các đường thẳng hay không.

---

## 4. Hình học giải tích và hàm số

### 4.1. Mối liên hệ giữa đồ thị hàm số và đường thẳng

Trong chương trình phổ thông, chúng ta đã học rằng đồ thị của hàm số bậc nhất:

$$
y=ax+b
$$

là một đường thẳng.

Điều này cho thấy đại số và hình học không phải hai lĩnh vực hoàn toàn tách biệt.

Một biểu thức đại số có thể được biểu diễn thành một hình vẽ trong mặt phẳng tọa độ.

Ngược lại, chúng ta cũng có thể sử dụng các tính chất hình học của đường thẳng để phân tích một hàm số.

Ví dụ, xét hai hàm số:

$$
f(x)=2x+1
$$

$$
g(x)=-x+4
$$

Giao điểm của hai đồ thị được xác định bằng cách giải phương trình:

$$
f(x)=g(x)
$$

Ta có:

$$
2x+1=-x+4
$$

Suy ra:

$$
x=1
$$

Thay vào một trong hai hàm số:

$$
y=3
$$

Vậy hai đồ thị cắt nhau tại:

$$
\boxed{(1,3)}
$$

Trong hình học tọa độ, đây chính là bài toán tìm giao điểm của hai đường thẳng.

### 4.2. Góc giữa hai đường thẳng thông qua hệ số góc

Giả sử hai đường thẳng có dạng:

$$
d_1:y=k_1x+b_1
$$

$$
d_2:y=k_2x+b_2
$$

Góc giữa hai đường thẳng có thể được tính thông qua hệ số góc:

$$
\boxed{
\tan\alpha=
\left|
\frac{k_1-k_2}{1+k_1k_2}
\right|
}
$$

Công thức này áp dụng khi mẫu số khác $0$ và hai đường thẳng không phải những đường thẳng đứng.

Trong trường hợp:

$$
k_1k_2=-1
$$

hai đường thẳng vuông góc với nhau.

Điều này cũng tương đương với việc tích vô hướng của hai vectơ chỉ phương bằng $0$.

### 4.3. Hàm số bậc hai và parabol

Trong chương trình lớp 10, chúng ta đã tìm hiểu hàm số bậc hai:

$$
\boxed{y=ax^2+bx+c}
$$

với:

$$
a\ne0
$$

Đồ thị của hàm số này là một đường cong gọi là parabol.

Một số tính chất quan trọng:

**Đỉnh của parabol**

Hoành độ đỉnh được xác định bởi:

$$
\boxed{x_I=-\frac b{2a}}
$$

Tung độ đỉnh là:

$$
y_I=f(x_I)
$$

Do đó, đỉnh của parabol là:

$$
\boxed{
I\left(-\frac b{2a},f\left(-\frac b{2a}\right)\right)
}
$$

**Trục đối xứng**

Parabol có một trục đối xứng đi qua đỉnh và song song với trục tung:

$$
\boxed{x=-\frac b{2a}}
$$

**Chiều mở của parabol**

- Nếu $a>0$, parabol mở lên.
- Nếu $a<0$, parabol mở xuống.

Những tính chất này giúp chúng ta xác định hình dạng và vị trí tương đối của đồ thị.

### 4.4. Giao điểm giữa đường thẳng và parabol

Giả sử chúng ta có:

$$
y_1=ax^2+bx+c
$$

và:

$$
y_2=mx+n
$$

Giao điểm của hai đồ thị được xác định bằng cách giải:

$$
ax^2+bx+c=mx+n
$$

Chuyển vế:

$$
ax^2+(b-m)x+(c-n)=0
$$

Đây là một phương trình bậc hai.

Dựa vào biệt thức:

$$
\Delta=(b-m)^2-4a(c-n)
$$

Chúng ta có ba trường hợp:

- Nếu $\Delta>0$, hai đồ thị có hai giao điểm phân biệt.
- Nếu $\Delta=0$, hai đồ thị tiếp xúc nhau tại một điểm.
- Nếu $\Delta<0$, hai đồ thị không có giao điểm thực.

Điều này cho thấy một bài toán tìm giao điểm hình học có thể được chuyển thành một bài toán giải phương trình.

### 4.5. Đạo hàm và tiếp tuyến

Một kiến thức khác có mối liên hệ trực tiếp giữa đại số và hình học là đạo hàm.

Trong chương trình phổ thông, đạo hàm không chỉ được sử dụng để xác định tính đồng biến, nghịch biến mà còn mang ý nghĩa hình học.

Cụ thể, đạo hàm tại một điểm biểu diễn hệ số góc của tiếp tuyến với đồ thị hàm số tại điểm đó.

Giả sử có hàm số:

$$
y=f(x)
$$

và điểm tiếp xúc có hoành độ $x_0$.

Hệ số góc của tiếp tuyến là:

$$
k=f'(x_0)
$$

Khi đó, phương trình tiếp tuyến tại điểm:

$$
M(x_0,f(x_0))
$$

được xác định bởi:

$$
\boxed{
y-f(x_0)=f'(x_0)(x-x_0)
}
$$

Ví dụ, xét hàm số:

$$
f(x)=x^2
$$

Ta có:

$$
f'(x)=2x
$$

Tại điểm có hoành độ:

$$
x_0=2
$$

Ta có:

$$
f(2)=4,\qquad f'(2)=4
$$

Phương trình tiếp tuyến là:

$$
y-4=4(x-2)
$$

Suy ra:

$$
\boxed{y=4x-4}
$$

Kiến thức này có thể được vận dụng trong những bài toán liên quan đến tiếp tuyến của đường cong, vị trí tiếp xúc và sự biến đổi hình dạng của đồ thị.

### 4.6. Lượng giác và đường tròn

Hàm số lượng giác có mối liên hệ trực tiếp với đường tròn lượng giác.

Trên đường tròn đơn vị, một điểm ứng với góc $\theta$ có tọa độ:

$$
\boxed{M(\cos\theta,\sin\theta)}
$$

Nếu đường tròn có tâm:

$$
O(a,b)
$$

và bán kính $R$, một điểm trên đường tròn có thể được biểu diễn bằng:

$$
\boxed{
\begin{cases}
x=a+R\cos\theta\\
y=b+R\sin\theta
\end{cases}
}
$$

Trong đó, $\theta$ là góc tạo bởi bán kính với chiều dương của trục hoành.

Công thức này rất hữu ích khi chúng ta cần biểu diễn chuyển động tròn, xác định tọa độ của một điểm trên đường tròn hoặc tạo ra những hình dạng hình học bằng các hàm lượng giác.

Trong lập trình, cần chú ý rằng các hàm lượng giác thường nhận góc theo đơn vị radian.

---

## 5. Đường tròn trong mặt phẳng tọa độ

### 5.1. Phương trình đường tròn

Giả sử một đường tròn có tâm:

$$
I(a,b)
$$

và bán kính:

$$
R
$$

Theo định nghĩa đường tròn, mọi điểm $M(x,y)$ nằm trên đường tròn đều có khoảng cách đến tâm bằng $R$.

Do đó:

$$
MI=R
$$

Sử dụng công thức khoảng cách:

$$
\sqrt{(x-a)^2+(y-b)^2}=R
$$

Bình phương hai vế:

$$
\boxed{(x-a)^2+(y-b)^2=R^2}
$$

Đây là phương trình đường tròn trong mặt phẳng tọa độ.

### 5.2. Xác định vị trí của một điểm đối với đường tròn

Giả sử đường tròn có tâm $I(a,b)$, bán kính $R$, và một điểm:

$$
M(x,y)
$$

Ta cần xác định vị trí tương đối giữa điểm $M$ và đường tròn.

Tính bình phương khoảng cách từ $M$ đến tâm:

$$
d^2=(x-a)^2+(y-b)^2
$$

Có ba trường hợp:

**Trường hợp 1:**

$$
d^2<R^2
$$

Điểm $M$ nằm bên trong đường tròn.

**Trường hợp 2:**

$$
d^2=R^2
$$

Điểm $M$ nằm trên đường tròn.

**Trường hợp 3:**

$$
d^2>R^2
$$

Điểm $M$ nằm bên ngoài đường tròn.

Trong lập trình, chúng ta thường so sánh bình phương khoảng cách thay vì tính căn bậc hai để giảm những phép toán không cần thiết.

### 5.3. Tiếp tuyến của đường tròn

Một tiếp tuyến là đường thẳng chỉ có một điểm chung với đường tròn.

Tại điểm tiếp xúc $M$, tiếp tuyến vuông góc với bán kính:

$$
IM\perp d
$$

Giả sử đường tròn có tâm:

$$
I(a,b)
$$

và điểm tiếp xúc:

$$
M(x_0,y_0)
$$

Vectơ pháp tuyến của tiếp tuyến chính là:

$$
\overrightarrow{IM}=(x_0-a,y_0-b)
$$

Do đó, phương trình tiếp tuyến tại $M$ là:

$$
\boxed{
(x_0-a)(x-x_0)+(y_0-b)(y-y_0)=0
}
$$

Điều kiện quan trọng là điểm $M$ phải nằm trên đường tròn.

### 5.4. Vị trí tương đối giữa đường thẳng và đường tròn

Giả sử đường thẳng có phương trình:

$$
Ax+By+C=0
$$

Đường tròn có tâm:

$$
I(a,b)
$$

và bán kính $R$.

Chúng ta tính khoảng cách từ tâm đường tròn đến đường thẳng:

$$
d=
\frac{|Aa+Bb+C|}
{\sqrt{A^2+B^2}}
$$

Sau đó, so sánh $d$ với bán kính $R$.

Có ba trường hợp:

- Nếu $d>R$, đường thẳng không giao với đường tròn.
- Nếu $d=R$, đường thẳng tiếp xúc với đường tròn.
- Nếu $d<R$, đường thẳng cắt đường tròn tại hai điểm phân biệt.

Đây là một cách kiểm tra vị trí tương đối mà không cần trực tiếp giải hệ phương trình giữa đường thẳng và đường tròn.

---

## 6. Đa giác và diện tích

### 6.1. Tính diện tích tam giác bằng tọa độ

Giả sử chúng ta có ba điểm:

$$
A(x_1,y_1)
$$

$$
B(x_2,y_2)
$$

$$
C(x_3,y_3)
$$

Diện tích tam giác có thể được tính bằng một nửa giá trị tuyệt đối của tích có hướng giữa hai vectơ:

$$
\overrightarrow{AB}
$$

và:

$$
\overrightarrow{AC}
$$

Ta có:

$$
\overrightarrow{AB}=(x_2-x_1,y_2-y_1)
$$

$$
\overrightarrow{AC}=(x_3-x_1,y_3-y_1)
$$

Vì vậy:

$$
\boxed{
S=
\frac12
\left|
(x_2-x_1)(y_3-y_1)
-
(y_2-y_1)(x_3-x_1)
\right|
}
$$

Nếu biểu thức bên trong giá trị tuyệt đối bằng $0$, ba điểm thẳng hàng và diện tích tam giác bằng $0$.

### 6.2. Tính diện tích đa giác

Giả sử một đa giác có $n$ đỉnh được sắp xếp theo thứ tự quanh đường bao:

$$
P_1,P_2,\ldots,P_n
$$

Trong đó:

$$
P_i=(x_i,y_i)
$$

Chúng ta có thể tính diện tích bằng công thức:

$$
\boxed{
S=
\frac12
\left|
\sum_{i=1}^{n}
(x_i y_{i+1}-y_i x_{i+1})
\right|
}
$$

Với quy ước:

$$
P_{n+1}=P_1
$$

Công thức này thường được gọi là công thức dây giày.

Ý tưởng của công thức là biểu diễn diện tích đa giác thông qua tổng diện tích có dấu của những tam giác tạo thành từ các đỉnh liên tiếp.

Ví dụ, xét hình chữ nhật có bốn đỉnh theo thứ tự:

$$
(0,0),\ (4,0),\ (4,3),\ (0,3)
$$

Áp dụng công thức:

$$
S=
\frac12
|(0+12+12+0)-(0+0+0+0)|
$$

Suy ra:

$$
\boxed{S=12}
$$

Đây là một công thức rất quan trọng khi giải quyết những bài toán tính diện tích đa giác bằng tọa độ.

### 6.3. Kiểm tra chiều quay của đa giác

Không chỉ dùng để tính diện tích, biểu thức trong công thức dây giày còn giúp xác định chiều sắp xếp các đỉnh.

Đặt:

$$
T=
\sum_{i=1}^{n}
(x_i y_{i+1}-y_i x_{i+1})
$$

Có hai trường hợp:

- Nếu $T>0$, các đỉnh được sắp xếp ngược chiều kim đồng hồ.
- Nếu $T<0$, các đỉnh được sắp xếp theo chiều kim đồng hồ.
- Nếu $T=0$, diện tích có dấu bằng $0$.

Trong lập trình, thông tin này hữu ích khi kiểm tra thứ tự các điểm và xử lý những bài toán liên quan đến đa giác.

---

## 7. Vị trí tương đối của các đoạn thẳng

### 7.1. Bài toán giao nhau giữa hai đoạn thẳng

Giả sử chúng ta có hai đoạn thẳng:

$$
AB
$$

và:

$$
CD
$$

Nhiệm vụ là xác định hai đoạn thẳng có giao nhau hay không.

Đây là một bài toán rất thường gặp trong hình học tính toán.

Thay vì sử dụng hình vẽ để quan sát, chúng ta có thể sử dụng tích có hướng để xác định vị trí tương đối của các điểm.

### 7.2. Quan sát bằng tích có hướng

Xét ba điểm $A,B,C$.

Chúng ta tính:

$$
cross(\overrightarrow{AB},\overrightarrow{AC})
$$

Dấu của kết quả cho biết vị trí của $C$ so với đường thẳng có hướng từ $A$ đến $B$.

Có ba trường hợp:

- Kết quả dương: $C$ nằm về phía trái.
- Kết quả âm: $C$ nằm về phía phải.
- Kết quả bằng $0$: $A,B,C$ thẳng hàng.

Từ đó, để kiểm tra hai đoạn thẳng có giao nhau theo kiểu cắt nhau tại một điểm bên trong hay không, chúng ta có thể kiểm tra vị trí của hai đầu mút mỗi đoạn so với đường thẳng chứa đoạn còn lại.

Ví dụ, hai đoạn thẳng $AB$ và $CD$ cắt nhau tại một điểm bên trong khi:

- $C,D$ nằm ở hai phía khác nhau của đường thẳng $AB$.
- $A,B$ nằm ở hai phía khác nhau của đường thẳng $CD$.

Nếu sử dụng tích có hướng, hai điều kiện này tương ứng với:

$$
\boxed{
cross(AB,AC)\cdot cross(AB,AD)<0
}
$$

và:

$$
\boxed{
cross(CD,CA)\cdot cross(CD,CB)<0
}
$$

Trong đó, cách viết $AB$ và $AC$ được hiểu là các vectơ $\overrightarrow{AB}$ và $\overrightarrow{AC}$.

### 7.3. Trường hợp đặc biệt

Chúng ta cần chú ý rằng hai đoạn thẳng có thể giao nhau tại đầu mút hoặc nằm trên cùng một đường thẳng.

Ví dụ:

- Hai đoạn thẳng chỉ tiếp xúc tại một đầu mút.
- Một đầu mút của đoạn này nằm trên đoạn kia.
- Hai đoạn thẳng cùng nằm trên một đường thẳng và có phần giao nhau.

Những trường hợp này không thể được xử lý đầy đủ chỉ bằng điều kiện tích có hướng có tích âm.

Vì vậy, khi xây dựng thuật toán kiểm tra giao nhau, chúng ta cần xét riêng các trường hợp thẳng hàng và kiểm tra tọa độ của điểm trên đoạn thẳng.

Đây là một lưu ý quan trọng khi cài đặt các thuật toán hình học.

---

## 8. Hình học trong không gian

### 8.1. Mở rộng từ mặt phẳng sang không gian

Trong những phần trước, chúng ta làm việc với hệ tọa độ hai chiều:

$$
Oxy
$$

Mỗi điểm được biểu diễn bằng một cặp tọa độ:

$$
A(x,y)
$$

Tuy nhiên, trong không gian ba chiều, chúng ta cần thêm một trục tọa độ nữa.

Khi đó, hệ tọa độ được ký hiệu là:

$$
Oxyz
$$

Một điểm trong không gian được biểu diễn bằng ba tọa độ:

$$
\boxed{A(x,y,z)}
$$

Các phép tính trên vectơ cũng được mở rộng tương tự như trong mặt phẳng.

### 8.2. Vectơ trong không gian

Cho hai điểm:

$$
A(x_1,y_1,z_1)
$$

$$
B(x_2,y_2,z_2)
$$

Tọa độ vectơ:

$$
\overrightarrow{AB}
$$

là:

$$
\boxed{
(x_2-x_1,\ y_2-y_1,\ z_2-z_1)
}
$$

Độ dài vectơ được tính bằng:

$$
\boxed{
|\vec u|=\sqrt{x^2+y^2+z^2}
}
$$

Tương tự như trong mặt phẳng, chúng ta có thể sử dụng tích vô hướng để tính góc giữa hai vectơ.

Với:

$$
\vec u=(x_1,y_1,z_1)
$$

$$
\vec v=(x_2,y_2,z_2)
$$

Ta có:

$$
\boxed{
\vec u\cdot\vec v
=x_1x_2+y_1y_2+z_1z_2
}
$$

Hai vectơ khác vectơ không vuông góc với nhau khi:

$$
\boxed{\vec u\cdot\vec v=0}
$$

### 8.3. Phương trình mặt phẳng

Trong không gian $Oxyz$, mặt phẳng có thể được biểu diễn bằng phương trình:

$$
\boxed{Ax+By+Cz+D=0}
$$

Trong đó, vectơ:

$$
\vec n=(A,B,C)
$$

là vectơ pháp tuyến của mặt phẳng.

Nếu biết một điểm:

$$
M(x_0,y_0,z_0)
$$

và vectơ pháp tuyến:

$$
\vec n=(A,B,C)
$$

thì phương trình mặt phẳng là:

$$
\boxed{
A(x-x_0)+B(y-y_0)+C(z-z_0)=0
}
$$

Tương tự như đường thẳng trong mặt phẳng, vectơ pháp tuyến có vai trò xác định hướng của mặt phẳng.

### 8.4. Phương trình đường thẳng trong không gian

Giả sử đường thẳng đi qua điểm:

$$
M(x_0,y_0,z_0)
$$

và có vectơ chỉ phương:

$$
\vec u=(a,b,c)
$$

Khi đó, phương trình tham số của đường thẳng là:

$$
\boxed{
\begin{cases}
x=x_0+at\\
y=y_0+bt\\
z=z_0+ct
\end{cases}
}
$$

với $t$ là số thực.

Tương tự như trường hợp hai chiều, chúng ta có thể sử dụng phương trình tham số để biểu diễn vị trí của các điểm trên đường thẳng và xác định giao điểm với những đối tượng hình học khác.

### 8.5. Khoảng cách từ một điểm đến mặt phẳng

Giả sử mặt phẳng có phương trình:

$$
Ax+By+Cz+D=0
$$

và điểm cần xét:

$$
M(x_0,y_0,z_0)
$$

Khoảng cách từ điểm $M$ đến mặt phẳng được tính bằng:

$$
\boxed{
d(M,(P))=
\frac{|Ax_0+By_0+Cz_0+D|}
{\sqrt{A^2+B^2+C^2}}
}
$$

Công thức này tương tự công thức khoảng cách từ điểm đến đường thẳng trong mặt phẳng, chỉ khác ở việc bổ sung thêm tọa độ $z$.

### 8.6. Phương trình mặt cầu

Mặt cầu là tập hợp những điểm trong không gian có khoảng cách đến một điểm cố định bằng nhau.

Giả sử mặt cầu có tâm:

$$
I(a,b,c)
$$

và bán kính $R$.

Theo định nghĩa:

$$
IM=R
$$

Với điểm bất kỳ:

$$
M(x,y,z)
$$

ta có:

$$
\sqrt{(x-a)^2+(y-b)^2+(z-c)^2}=R
$$

Bình phương hai vế, ta được:

$$
\boxed{
(x-a)^2+(y-b)^2+(z-c)^2=R^2
}
$$

Đây là phương trình mặt cầu trong hệ tọa độ $Oxyz$.

---

## 9. Một số vấn đề quan trọng khi cài đặt hình học

### 9.1. Sai số số thực

Trong các bài toán hình học, chúng ta thường phải sử dụng những phép tính như:

- Căn bậc hai.
- Hàm lượng giác.
- Tọa độ không nguyên.
- Khoảng cách và góc.

Những phép tính này có thể tạo ra sai số do máy tính không thể biểu diễn chính xác mọi số thực.

Ví dụ, về mặt toán học:

$$
0.1+0.2=0.3
$$

Nhưng trong máy tính, kết quả của phép cộng số thực có thể được lưu gần đúng.

Vì vậy, chúng ta không nên luôn kiểm tra hai số thực bằng nhau bằng phép so sánh trực tiếp.

Thay vào đó, có thể sử dụng một ngưỡng sai số $\varepsilon$.

Hai giá trị $a,b$ được xem là gần bằng nhau nếu:

$$
\boxed{|a-b|<\varepsilon}
$$

Giá trị $\varepsilon$ cần được lựa chọn phù hợp với giới hạn dữ liệu và yêu cầu chính xác của bài toán.

### 9.2. Ưu tiên phép tính số nguyên khi có thể

Nếu tọa độ đầu vào là số nguyên, chúng ta nên tận dụng các phép tính số nguyên để tránh sai số không cần thiết.

Ví dụ, để kiểm tra ba điểm có thẳng hàng hay không, thay vì tính góc hoặc khoảng cách, chúng ta sử dụng tích có hướng:

$$
cross(\overrightarrow{AB},\overrightarrow{AC})=0
$$

Đây là một phép tính đại số trên tọa độ.

Tương tự, để so sánh hai khoảng cách, nếu cả hai khoảng cách đều không âm, chúng ta có thể so sánh bình phương khoảng cách thay vì tính căn bậc hai.

Cách làm này vừa giảm chi phí tính toán vừa hạn chế sai số.

### 9.3. Tràn số khi tính toán

Trong các bài toán hình học, chúng ta thường thực hiện những phép nhân tọa độ.

Ví dụ, tích có hướng:

$$
x_1y_2-y_1x_2
$$

Nếu tọa độ đầu vào có giá trị lớn, kết quả của phép nhân có thể vượt quá giới hạn của kiểu số nguyên thông thường.

Vì vậy, cần lựa chọn kiểu dữ liệu đủ lớn để lưu trữ kết quả trung gian, không chỉ kết quả cuối cùng.

Đặc biệt, khi tính diện tích đa giác hoặc tích có hướng với tọa độ lớn, cần chú ý đến giới hạn số nguyên của ngôn ngữ lập trình.

### 9.4. Phân biệt tọa độ toán học và tọa độ màn hình

Trong hình học Euclid thông thường, chúng ta sử dụng hệ tọa độ có trục tung hướng lên trên.

Tuy nhiên, trong nhiều hệ thống đồ họa, trục tung lại có chiều hướng xuống dưới.

Điều này khiến chiều quay được xác định bằng tích có hướng có thể bị đảo ngược.

Ví dụ:

- Trong hệ tọa độ toán học, kết quả tích có hướng dương biểu thị hướng quay ngược chiều kim đồng hồ.
- Trong hệ tọa độ màn hình có trục tung hướng xuống, cách diễn giải chiều quay sẽ thay đổi.

Vì vậy, khi xử lý dữ liệu tọa độ lấy từ hình ảnh hoặc màn hình, chúng ta cần xác định rõ quy ước trục tọa độ trước khi áp dụng các công thức hình học.

---

## 10. Tổng kết

Hình học nâng cao trong lập trình thi đấu không chỉ yêu cầu chúng ta ghi nhớ các công thức hình học đã học ở trường phổ thông.

Điều quan trọng hơn là biết cách chuyển những đối tượng hình học thành các phép tính trên tọa độ và vectơ.

Trong tài liệu này, chúng ta đã tìm hiểu những kiến thức quan trọng:

- Các phép toán trên vectơ trong mặt phẳng và không gian.
- Tích vô hướng và ứng dụng trong việc tính góc.
- Tích có hướng và ứng dụng trong việc kiểm tra vị trí tương đối.
- Phương trình đường thẳng và mặt phẳng.
- Vị trí tương đối giữa các đối tượng hình học.
- Khoảng cách từ điểm đến đường thẳng và mặt phẳng.
- Phương trình đường tròn và mặt cầu.
- Cách tính diện tích tam giác và đa giác bằng tọa độ.
- Mối liên hệ giữa đường thẳng, parabol, đồ thị hàm số và đạo hàm.

Có thể thấy, những kiến thức được học trong chương trình phổ thông chính là nền tảng để chúng ta tiếp cận các bài toán hình học tính toán.

Tuy nhiên, trong lập trình, chúng ta cần quan tâm thêm đến những vấn đề như sai số số thực, tràn số và cách lựa chọn phép tính phù hợp.

Khi nắm vững những kiến thức này, chúng ta có thể tiếp cận những chủ đề sâu hơn như xác định giao của các đối tượng hình học, kiểm tra một điểm nằm trong đa giác, tìm bao lồi, tính diện tích các miền phức tạp và xử lý những bài toán hình học trong không gian.

Đây là bước chuyển quan trọng từ việc học các công thức hình học sang khả năng vận dụng hình học để xây dựng thuật toán.