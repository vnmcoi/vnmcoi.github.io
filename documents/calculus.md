# Tích phân

## 1. Bối cảnh lịch sử

### 1.1. Tại sao chúng ta cần đến giải tích?

Trong quá trình phát triển của toán học, có hai vấn đề quan trọng mà những phương pháp toán học thông thường gặp khó khăn khi giải quyết.

**Vấn đề thứ nhất: Làm thế nào để xác định tốc độ thay đổi tại một thời điểm?**

Ví dụ, giả sử một vật đang chuyển động trên một đường thẳng. Chúng ta biết vị trí của vật tại từng thời điểm và muốn xác định tốc độ chuyển động của nó tại một thời điểm cụ thể.

Chúng ta có thể tính tốc độ trung bình bằng cách lấy quãng đường chia cho thời gian. Tuy nhiên, tốc độ trung bình trong một khoảng thời gian không nhất thiết bằng tốc độ tại một thời điểm cụ thể.

Vì vậy, chúng ta cần một công cụ có thể mô tả tốc độ thay đổi tức thời.

**Vấn đề thứ hai: Làm thế nào để tính tổng một lượng biến đổi liên tục?**

Ví dụ, giả sử một vật chuyển động với vận tốc thay đổi theo thời gian. Nếu vận tốc luôn không đổi, chúng ta chỉ cần nhân vận tốc với thời gian để tính quãng đường.

Tuy nhiên, khi vận tốc liên tục thay đổi, việc tính tổng quãng đường không còn đơn giản như vậy.

Chúng ta cần chia quá trình chuyển động thành những khoảng thời gian nhỏ, tính lượng di chuyển trong từng khoảng rồi cộng chúng lại.

Hai vấn đề này đã góp phần thúc đẩy sự phát triển của một lĩnh vực toán học gọi là **giải tích**.

### 1.2. Sự hình thành của giải tích

Từ thời cổ đại, các nhà toán học đã nghiên cứu những bài toán liên quan đến diện tích, thể tích và tiếp tuyến của đường cong.

Một phương pháp đáng chú ý là phương pháp vét cạn, trong đó người ta sử dụng những hình đơn giản hơn để xấp xỉ diện tích của một hình phức tạp.

Đến thế kỷ XVII, Isaac Newton và Gottfried Wilhelm Leibniz đã độc lập phát triển những nền tảng quan trọng của phép tính vi phân và phép tính tích phân.

Hai phép toán này giúp giải quyết hai vấn đề mà chúng ta vừa đề cập:

- **Đạo hàm:** Nghiên cứu tốc độ thay đổi của một đại lượng.
- **Tích phân:** Nghiên cứu sự tích lũy của một đại lượng và cách tính diện tích dưới đồ thị.

Đây cũng chính là hai nội dung chúng ta sẽ tìm hiểu trong tài liệu này.

---

## 2. Bản chất của việc phân tích hàm số

### 2.1. Hàm số biểu diễn sự thay đổi như thế nào?

Trước khi tìm hiểu đạo hàm và tích phân, chúng ta cần hiểu rõ hơn về cách một hàm số biểu diễn mối quan hệ giữa hai đại lượng.

Xét một hàm số:

$$
y=f(x)
$$

Trong đó:

- $x$ là biến đầu vào.
- $y$ là giá trị đầu ra tương ứng.

Khi giá trị $x$ thay đổi, giá trị $y$ cũng có thể thay đổi theo.

Chúng ta có thể đặt câu hỏi:

- Nếu $x$ tăng một lượng nhỏ thì $y$ thay đổi bao nhiêu?
- Tốc độ thay đổi của $y$ có giống nhau tại mọi vị trí không?
- Nếu $x$ tiếp tục tăng, đồ thị sẽ thay đổi như thế nào?

Đây là những câu hỏi quan trọng dẫn đến khái niệm đạo hàm.

### 2.2. Trường hợp thứ nhất: Hàm số tuyến tính $y=x$

Hãy xét hàm số:

$$
y=x
$$

Hình minh họa:

<p align="center">
  <img src="../static/calculus_1.png" alt="Đồ thị hàm số y = x" width="400"/>
</p>

Ta có thể nhận thấy rằng mỗi khi $x$ tăng thêm một lượng bao nhiêu thì $y$ cũng tăng đúng lượng đó.

Giả sử $x$ thay đổi từ $x$ thành $x+h$.

Khi đó:

$$
y(x)=x
$$

$$
y(x+h)=x+h
$$

Độ thay đổi của $x$ là:

$$
\Delta x=h
$$

Độ thay đổi của $y$ là:

$$
\Delta y=(x+h)-x=h
$$

Do đó:

$$
\frac{\Delta y}{\Delta x}=\frac{h}{h}=1
$$

Điều này có nghĩa là tốc độ thay đổi trung bình của hàm số luôn bằng $1$, bất kể chúng ta đang xét tại vị trí nào.

Vì vậy, đạo hàm của hàm số $y=x$ là:

$$
\boxed{\frac{d}{dx}(x)=1}
$$

### 2.3. Trường hợp thứ hai: Hàm số hằng số $y=a$

Tiếp theo, xét một hàm số có dạng:

$$
y=a
$$

Trong đó $a$ là một hằng số.

Ví dụ, chúng ta có hàm số:

$$
y=3
$$

Hình minh họa:

<p align="center">
  <img src="../static/calculus_2.png" alt="Đồ thị hàm số y = 3" width="400"/>
</p>

Có thể thấy đồ thị là một đường thẳng song song với trục hoành.

Khi $x$ tăng thêm một lượng bất kỳ, giá trị $y$ vẫn không thay đổi.

Do đó:

$$
\Delta y=0
$$

Vì vậy, tốc độ thay đổi của hàm số bằng:

$$
\boxed{\frac{d}{dx}(a)=0}
$$

Điều này cũng có thể được hiểu bằng hình học: đường thẳng nằm ngang có độ nghiêng bằng $0$.

### 2.4. Trường hợp thứ ba: Hàm số không còn là đường thẳng

Hai ví dụ trên khá đơn giản vì tốc độ thay đổi của chúng luôn không đổi.

Tuy nhiên, trong thực tế, chúng ta còn gặp những hàm số có đồ thị là đường cong.

Ví dụ:

$$
y=x^2
$$

Hình minh họa:

<p align="center">
  <img src="../static/calculus_3.png" alt="Đồ thị hàm số y = x^2" width="400"/>
</p>

Khác với hàm số $y=x$, khi $x$ tăng thêm một lượng nhất định, giá trị $y$ không còn tăng theo cùng một lượng.

Hãy xét trường hợp $x$ thay đổi từ $x$ thành $x+h$.

Ban đầu:

$$
y(x)=x^2
$$

Sau khi thay đổi:

$$
y(x+h)=(x+h)^2
$$

Khai triển biểu thức:

$$
y(x+h)=x^2+2xh+h^2
$$

Do đó, độ thay đổi của $y$ là:

$$
\Delta y=y(x+h)-y(x)
$$

$$
\Delta y=2xh+h^2
$$

Trong khi đó:

$$
\Delta x=h
$$

Tốc độ thay đổi trung bình trong khoảng này là:

$$
\frac{2xh+h^2}{h}
$$

Suy ra:

$$
\frac{\Delta y}{\Delta x}=2x+h
$$

Ở đây, chúng ta nhận thấy tốc độ thay đổi phụ thuộc vào cả vị trí $x$ và độ lớn của khoảng thay đổi $h$.

Điều này có nghĩa là tốc độ tăng của hàm số $y=x^2$ không còn cố định.

Càng di chuyển đến những vị trí có giá trị $x$ lớn hơn, đồ thị càng tăng nhanh.

Vậy làm thế nào để xác định chính xác tốc độ thay đổi tại một vị trí cụ thể?

Đây chính là lúc chúng ta cần đến khái niệm đạo hàm.

---

## 3. Đạo hàm

### 3.1. Ý tưởng về sự thay đổi tức thời

Ở phần trước, chúng ta đã biết cách tính tốc độ thay đổi trung bình của một hàm số trong một khoảng.

Công thức tổng quát là:

$$
\frac{f(x+h)-f(x)}{h}
$$

Tuy nhiên, nếu chúng ta muốn biết tốc độ thay đổi tại chính vị trí $x$, chúng ta cần xét một khoảng thay đổi ngày càng nhỏ.

Cụ thể, chúng ta cho:

$$
h\rightarrow0
$$

Điều này có nghĩa là khoảng cách giữa hai vị trí đang xét tiến dần về $0$.

Khi đó, tốc độ thay đổi trung bình tiến dần đến một giá trị được gọi là đạo hàm tại vị trí $x$.

Công thức định nghĩa đạo hàm là:

$$
\boxed{
f'(x)=
\lim_{h\to0}
\frac{f(x+h)-f(x)}{h}
}
$$

Trong đó:

- $f(x)$ là giá trị ban đầu của hàm số.
- $f(x+h)$ là giá trị sau khi biến đầu vào thay đổi.
- $h$ là độ thay đổi của biến đầu vào.
- $f'(x)$ là đạo hàm của hàm số tại vị trí $x$.

**Lưu ý:** Chúng ta không thay trực tiếp $h=0$ vào biểu thức vì khi đó mẫu số bằng $0$. Thay vào đó, chúng ta xét giới hạn khi $h$ tiến dần về $0$.

### 3.2. Tính đạo hàm của hàm số $y=x$

Xét lại:

$$
f(x)=x
$$

Theo định nghĩa đạo hàm:

$$
f'(x)=
\lim_{h\to0}
\frac{f(x+h)-f(x)}{h}
$$

Thay biểu thức hàm số:

$$
f'(x)=
\lim_{h\to0}
\frac{x+h-x}{h}
$$

Rút gọn:

$$
f'(x)=
\lim_{h\to0}\frac{h}{h}
$$

Do đó:

$$
\boxed{f'(x)=1}
$$

Kết quả này phù hợp với nhận xét ban đầu: đồ thị $y=x$ luôn có tốc độ thay đổi bằng $1$.

### 3.3. Tính đạo hàm của hàm số $y=x^2$

Tương tự, xét:

$$
f(x)=x^2
$$

Theo định nghĩa:

$$
f'(x)=
\lim_{h\to0}
\frac{f(x+h)-f(x)}{h}
$$

Thay biểu thức hàm số:

$$
f'(x)=
\lim_{h\to0}
\frac{(x+h)^2-x^2}{h}
$$

Khai triển:

$$
f'(x)=
\lim_{h\to0}
\frac{x^2+2xh+h^2-x^2}{h}
$$

Rút gọn:

$$
f'(x)=
\lim_{h\to0}(2x+h)
$$

Khi $h$ tiến dần về $0$, chúng ta nhận được:

$$
\boxed{f'(x)=2x}
$$

Điều này cho thấy tốc độ thay đổi của hàm số $y=x^2$ phụ thuộc vào vị trí đang xét.

Ví dụ:

- Tại $x=1$, đạo hàm bằng $2$.
- Tại $x=2$, đạo hàm bằng $4$.
- Tại $x=3$, đạo hàm bằng $6$.

Như vậy, khi $x$ càng lớn, tốc độ tăng của hàm số càng lớn.

### 3.4. Ý nghĩa hình học của đạo hàm

Ngoài ý nghĩa về tốc độ thay đổi, đạo hàm còn có một cách hiểu rất quan trọng về mặt hình học.

Xét hai điểm trên đồ thị hàm số:

$$
A(x,f(x))
$$

$$
B(x+h,f(x+h))
$$

Đường thẳng đi qua hai điểm này được gọi là đường cát tuyến.

Hệ số góc của đường cát tuyến là:

$$
k=
\frac{f(x+h)-f(x)}{h}
$$

Khi $h$ tiến dần về $0$, điểm $B$ tiến lại gần điểm $A$.

Khi đó, đường cát tuyến tiến dần đến vị trí của tiếp tuyến tại $A$, nếu đạo hàm tại điểm đó tồn tại.

Vì vậy:

**Đạo hàm tại một điểm chính là hệ số góc của tiếp tuyến với đồ thị hàm số tại điểm đó.**

Đây là một trong những cách hiểu trực quan nhất về đạo hàm.

---

## 4. Tích phân

### 4.1. Một vấn đề ngược lại với đạo hàm

Ở phần trước, chúng ta sử dụng đạo hàm để nghiên cứu tốc độ thay đổi của một hàm số.

Bây giờ, hãy xét một vấn đề khác.

Giả sử chúng ta có một hàm số biểu diễn vận tốc của một vật theo thời gian:

$$
v=f(t)
$$

Chúng ta muốn biết vật đã di chuyển được bao xa trong một khoảng thời gian.

Nếu vận tốc không đổi, bài toán khá đơn giản:

$$
s=v\cdot t
$$

Tuy nhiên, nếu vận tốc liên tục thay đổi thì chúng ta không thể lấy một giá trị vận tốc duy nhất nhân với toàn bộ thời gian.

Một cách tiếp cận là chia khoảng thời gian thành nhiều khoảng nhỏ.

Trong mỗi khoảng nhỏ, chúng ta có thể xem vận tốc gần như không đổi, sau đó tính quãng đường gần đúng và cộng tất cả lại.

Đây chính là ý tưởng dẫn đến tích phân.

### 4.2. Ý tưởng tính diện tích dưới đồ thị

Một cách hiểu trực quan hơn là xét diện tích nằm phía dưới đồ thị hàm số.

Giả sử chúng ta có hàm số:

$$
y=f(x)
$$

và muốn tính diện tích phần hình phẳng giới hạn bởi:

- Đồ thị hàm số.
- Trục hoành.
- Hai đường thẳng $x=a$ và $x=b$.

Hình minh họa:

<p align="center">
  <img src="../static/calculus_4.png" alt="Đồ thị hàm số y = f(x) và diện tích phần hình phẳng giới hạn bởi đồ thị, trục hoành, x = a và x = b" width="400"/>
</p>

Nếu đồ thị là một đường thẳng song song với trục hoành, diện tích có thể dễ dàng tính bằng công thức hình chữ nhật.

Nhưng nếu đồ thị là một đường cong, việc tính diện tích sẽ trở nên khó khăn hơn.

Chúng ta có thể sử dụng một phương pháp gần đúng.

### 4.3. Chia diện tích thành những hình chữ nhật nhỏ

Giả sử khoảng cần tính diện tích là:

$$
[a,b]
$$

Thay vì tính trực tiếp diện tích dưới đường cong, chúng ta chia khoảng này thành nhiều đoạn nhỏ.

Giả sử mỗi đoạn có chiều rộng:

$$
\Delta x=\frac{b-a}{n}
$$

Với $n$ là số lượng đoạn được chia.

Trên mỗi đoạn nhỏ, chúng ta dựng một hình chữ nhật có chiều cao xấp xỉ giá trị của hàm số tại một điểm thuộc đoạn đó.

Khi đó, diện tích của một hình chữ nhật được tính bằng:

$$
S_i\approx f(x_i)\Delta x
$$

Tổng diện tích của tất cả những hình chữ nhật là:

$$
S\approx
\sum_{i=1}^{n}f(x_i)\Delta x
$$

Khi chúng ta tăng số lượng hình chữ nhật, chiều rộng của mỗi hình sẽ giảm xuống.

Các hình chữ nhật sẽ mô tả đường cong ngày càng chính xác hơn.

Khi số lượng hình chữ nhật tiến tới vô hạn và chiều rộng của mỗi hình tiến về $0$, tổng diện tích gần đúng tiến tới một giá trị xác định.

Đây chính là ý tưởng của tích phân xác định.

### 4.4. Định nghĩa tích phân xác định

Ký hiệu tích phân được biểu diễn bằng dấu:

$$
\int
$$

Tích phân xác định của hàm số $f(x)$ trên đoạn $[a,b]$ được ký hiệu:

$$
\int_a^b f(x)\,dx
$$

Có thể hiểu các thành phần như sau:

- $a$ là cận dưới.
- $b$ là cận trên.
- $f(x)$ là hàm số cần tính tích lũy.
- $dx$ cho biết chúng ta đang thực hiện tích phân theo biến $x$.

Về mặt ý tưởng, tích phân xác định được xây dựng từ tổng của những đại lượng nhỏ:

$$
\lim_{n\to\infty}
\sum_{i=1}^{n}f(x_i)\Delta x
$$

Với:

$$
\Delta x=\frac{b-a}{n}
$$

Đây là cách biểu diễn tích phân thông qua tổng những hình chữ nhật ngày càng nhỏ.

Trong trường hợp hàm số không âm trên đoạn đang xét, tích phân chính là diện tích phần hình phẳng nằm dưới đồ thị và phía trên trục hoành.

Nếu hàm số có giá trị âm, tích phân sẽ biểu diễn diện tích có dấu: phần nằm dưới trục hoành được tính với dấu âm.

### 4.5. Ví dụ thứ nhất: Hàm số hằng số

Xét hàm số:

$$
f(x)=3
$$

trên đoạn:

$$
[0,4]
$$

Đồ thị là một đường thẳng nằm ngang.

Phần diện tích dưới đồ thị là một hình chữ nhật có:

- Chiều dài bằng $4$.
- Chiều rộng bằng $3$.

Vì vậy:

$$
S=4\cdot3
$$

Do đó:

$$
\boxed{
\int_0^4 3\,dx=12
}
$$

Đây là trường hợp đơn giản nhất của tích phân.

### 4.6. Ví dụ thứ hai: Hàm số $y=x$

Xét hàm số:

$$
f(x)=x
$$

trên đoạn:

$$
[0,4]
$$

Đồ thị là một đường thẳng đi qua gốc tọa độ.

Phần diện tích dưới đồ thị là một tam giác vuông có:

- Đáy bằng $4$.
- Chiều cao bằng $4$.

Do đó, diện tích là:

$$
S=\frac12\cdot4\cdot4
$$

Suy ra:

$$
\boxed{S=8}
$$

Như vậy:

$$
\int_0^4 x\,dx=8
$$

Ví dụ này cho thấy tích phân không chỉ dùng để tính diện tích những hình có công thức quen thuộc, mà còn có thể mở rộng sang các miền được giới hạn bởi những đường cong.

---

## 5. Mối liên hệ giữa đạo hàm và tích phân

### 5.1. Hai phép toán có quan hệ ngược nhau

Sau khi tìm hiểu đạo hàm và tích phân, chúng ta có thể nhận thấy hai phép toán này giải quyết hai vấn đề khác nhau:

- Đạo hàm cho biết tốc độ thay đổi của một đại lượng.
- Tích phân cho biết tổng lượng tích lũy từ sự thay đổi đó.

Tuy nhiên, chúng không hoàn toàn tách biệt mà có mối quan hệ toán học rất chặt chẽ.

Một kết quả quan trọng của giải tích cho biết tích phân xác định có thể được tính thông qua một nguyên hàm.

Giả sử:

$$
F'(x)=f(x)
$$

Khi đó:

$$
\boxed{
\int_a^b f(x)\,dx=F(b)-F(a)
}
$$

Đây là công thức cơ bản giúp chúng ta tính tích phân mà không cần trực tiếp dựng vô số hình chữ nhật nhỏ.

### 5.2. Nguyên hàm là gì?

Nguyên hàm là một hàm số mà đạo hàm của nó bằng hàm số ban đầu.

Ví dụ, chúng ta đã biết:

$$
\frac{d}{dx}(x^2)=2x
$$

Do đó, một nguyên hàm của $2x$ là:

$$
F(x)=x^2
$$

Tuy nhiên, chúng ta cũng có:

$$
\frac{d}{dx}(x^2+5)=2x
$$

hoặc:

$$
\frac{d}{dx}(x^2-10)=2x
$$

Điều này cho thấy khi lấy đạo hàm, hằng số cộng thêm sẽ bị triệt tiêu.

Vì vậy, nguyên hàm của một hàm số thường được viết kèm với một hằng số tùy ý $C$.

Ký hiệu:

$$
\boxed{
\int f(x)\,dx=F(x)+C
}
$$

Trong đó:

$$
F'(x)=f(x)
$$

Đây được gọi là tích phân không xác định.

### 5.3. Một số công thức tích phân cơ bản

Trong chương trình phổ thông, chúng ta thường gặp những công thức sau:

**Tích phân của một hằng số**

$$
\boxed{
\int a\,dx=ax+C
}
$$

**Tích phân của hàm số $x$**

$$
\boxed{
\int x\,dx=\frac{x^2}{2}+C
}
$$

**Tích phân của hàm số lũy thừa**

Với $n\ne-1$:

$$
\boxed{
\int x^n\,dx=
\frac{x^{n+1}}{n+1}+C
}
$$

Ví dụ:

$$
\int x^2\,dx=\frac{x^3}{3}+C
$$

**Tính chất cộng**

$$
\int f(x)\,dx+\int g(x)\,dx
$$

**Tính chất nhân với hằng số**

$$
k\int f(x)\,dx
$$

Những công thức này giúp chúng ta tính được nhiều tích phân cơ bản mà không cần quay lại phương pháp chia hình chữ nhật.

### 5.4. Tính lại ví dụ $y=x$ bằng nguyên hàm

Ở phần trước, chúng ta đã tính diện tích dưới đồ thị:

$$
y=x
$$

trên đoạn:

$$
[0,4]
$$

bằng công thức diện tích tam giác và thu được kết quả $8$.

Bây giờ, chúng ta có thể tính lại bằng nguyên hàm.

Ta có:

$$
\int x\,dx=\frac{x^2}{2}+C
$$

Do đó:

$$
\left[\frac{x^2}{2}\right]_0^4
$$

Thay hai cận:

$$
=\frac{4^2}{2}-\frac{0^2}{2}
$$

Suy ra:

$$
\boxed{
\int_0^4x\,dx=8
}
$$

Kết quả hoàn toàn giống với cách tính diện tích hình học ban đầu.

Điều này minh họa mối liên hệ giữa hình học, đạo hàm và tích phân.

---

## 6. Ứng dụng của tích phân trong lập trình

### 6.1. Tính diện tích dưới đồ thị

Một ứng dụng trực quan của tích phân là tính diện tích phần hình phẳng nằm dưới một đường cong.

Trong những bài toán hình học, chúng ta có thể gặp yêu cầu tính diện tích của một miền được giới hạn bởi đồ thị hàm số và một số đường thẳng.

Nếu hàm số có nguyên hàm đơn giản, chúng ta có thể sử dụng công thức tích phân xác định để tính diện tích.

### 6.2. Tính gần đúng bằng cách chia nhỏ khoảng

Không phải hàm số nào cũng có nguyên hàm dễ tìm.

Trong những trường hợp đó, chúng ta có thể sử dụng ý tưởng chia khoảng thành nhiều đoạn nhỏ để tính gần đúng diện tích.

Giả sử cần tính:

$$
\int_a^b f(x)\,dx
$$

Chúng ta chia đoạn $[a,b]$ thành $n$ phần bằng nhau.

Độ rộng mỗi phần là:

$$
\Delta x=\frac{b-a}{n}
$$

Nếu chọn điểm đầu của mỗi đoạn làm chiều cao hình chữ nhật, ta có công thức gần đúng:

$$
\boxed{
S\approx
\Delta x
\sum_{i=0}^{n-1}f(a+i\Delta x)
}
$$

Khi tăng $n$, kết quả thường tiến gần đến giá trị tích phân nếu hàm số liên tục và thỏa mãn những điều kiện thích hợp.

Đây là một phương pháp tính gần đúng tích phân bằng cách sử dụng tổng các hình chữ nhật.

### 6.3. Mối liên hệ với tổng tiền tố

Trong những phần trước, chúng ta đã tìm hiểu tổng tiền tố.

Với một dãy số rời rạc:

$$
a_1,a_2,\ldots,a_n
$$

chúng ta sử dụng tổng tiền tố để tính tổng của một đoạn:

$$
a_l+a_{l+1}+\cdots+a_r
$$

Trong khi đó, tích phân được sử dụng để tính lượng tích lũy của một đại lượng biến thiên liên tục.

Có thể xem đây là hai ý tưởng có mối liên hệ:

- Tổng tiền tố cộng dồn những giá trị rời rạc.
- Tích phân cộng dồn những lượng biến thiên liên tục.

Đây không phải hai phép toán giống nhau, nhưng chúng có chung tư tưởng là tích lũy những đại lượng nhỏ để tạo thành một kết quả tổng thể.

Mối liên hệ này giúp chúng ta dễ hình dung hơn khi chuyển từ những bài toán xử lý dãy số sang những bài toán liên quan đến đại lượng liên tục.

---

## 7. Tổng kết

Trong giải tích, đạo hàm và tích phân là hai công cụ toán học quan trọng giúp nghiên cứu sự thay đổi và sự tích lũy của các đại lượng.

Thông qua bài học này, chúng ta đã tìm hiểu:

- Đạo hàm mô tả tốc độ thay đổi của một hàm số.
- Đạo hàm tại một điểm có thể được hiểu là hệ số góc của tiếp tuyến tại điểm đó.
- Tích phân được hình thành từ ý tưởng cộng dồn những lượng nhỏ.
- Tích phân xác định có mối liên hệ với diện tích dưới đồ thị.
- Nguyên hàm giúp chúng ta tính tích phân xác định bằng hiệu giữa hai giá trị tại hai cận.
- Tích phân có thể được sử dụng để tính diện tích và những đại lượng tích lũy liên tục.

Điều quan trọng nhất là phải phân biệt được ý nghĩa của hai phép toán:

**Đạo hàm nghiên cứu tốc độ thay đổi, còn tích phân nghiên cứu sự tích lũy.**

Đây chính là nền tảng cần thiết để tiếp cận những bài toán toán học liên quan đến hàm số, diện tích và các đại lượng biến thiên trong lập trình thi đấu.