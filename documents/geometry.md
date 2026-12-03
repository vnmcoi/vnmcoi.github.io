# Hình học cơ bản

## 1. Tìm hiểu về hình học Euclid

### 1.1. Hình học là gì?

Hình học là một lĩnh vực toán học nghiên cứu về hình dạng, kích thước, vị trí và mối quan hệ giữa các đối tượng trong không gian.

Trong quá trình học tập, chúng ta thường gặp những đối tượng hình học quen thuộc như:

- Điểm.
- Đường thẳng.
- Đoạn thẳng.
- Góc.
- Tam giác.
- Hình chữ nhật.
- Hình tròn.

Mỗi đối tượng đều có những đặc điểm và tính chất riêng. Việc hiểu rõ những tính chất này giúp chúng ta tính toán các đại lượng như độ dài, diện tích, chu vi và góc.

Trong tài liệu này, chúng ta tập trung vào **hình học Euclid**, tức hệ thống hình học quen thuộc được giảng dạy ở trường phổ thông.

Đây cũng là nền tảng cần thiết để tiếp cận những bài toán hình học trong lập trình thi đấu.

### 1.2. Các đối tượng hình học cơ bản

Trước khi tìm hiểu các hình cụ thể, chúng ta cần nắm được một số đối tượng hình học cơ bản.

**Điểm**

Điểm dùng để xác định một vị trí trong mặt phẳng hoặc không gian.

Điểm không có chiều dài, chiều rộng hay diện tích.

Thông thường, chúng ta ký hiệu một điểm bằng các chữ cái in hoa như:

$$
A,\ B,\ C,\ D
$$

**Đường thẳng**

Đường thẳng là một đường kéo dài vô hạn về cả hai phía.

Hai điểm phân biệt xác định duy nhất một đường thẳng.

**Đoạn thẳng**

Đoạn thẳng là phần đường thẳng được giới hạn bởi hai điểm đầu mút.

Ví dụ, đoạn thẳng $AB$ có hai đầu mút là $A$ và $B$.

Độ dài đoạn thẳng được ký hiệu là:

$$
AB
$$

**Tia**

Tia là một phần của đường thẳng, có một điểm gốc và kéo dài vô hạn theo một hướng.

Ví dụ, tia $AB$ có gốc tại $A$ và đi qua $B$.

### 1.3. Góc

Góc được tạo thành bởi hai tia có chung một điểm gốc.

Điểm chung được gọi là đỉnh của góc, còn hai tia được gọi là hai cạnh của góc.

Ví dụ:

$$
\angle ABC
$$

là góc có đỉnh tại $B$, được tạo bởi hai tia $BA$ và $BC$.

Trong hình học phổ thông, chúng ta thường sử dụng đơn vị độ để đo góc.

Một vòng tròn đầy đủ có số đo:

$$
360^\circ
$$

Một số loại góc thường gặp:

| Loại góc | Số đo |
|---|---|
| Góc nhọn | Nhỏ hơn $90^\circ$ |
| Góc vuông | Bằng $90^\circ$ |
| Góc tù | Lớn hơn $90^\circ$ và nhỏ hơn $180^\circ$ |
| Góc bẹt | Bằng $180^\circ$ |
| Góc phản | Lớn hơn $180^\circ$ và nhỏ hơn $360^\circ$ |

Một số tính chất quan trọng:

- Hai góc phụ nhau có tổng bằng $90^\circ$.
- Hai góc bù nhau có tổng bằng $180^\circ$.
- Hai góc đối đỉnh thì có số đo bằng nhau.

### 1.4. Quan hệ giữa hai đường thẳng

Trong mặt phẳng, hai đường thẳng phân biệt có thể có những mối quan hệ sau:

**Hai đường thẳng song song**

Hai đường thẳng song song là hai đường thẳng không có điểm chung và nằm trong cùng một mặt phẳng.

Ký hiệu:

$$
a\parallel b
$$

**Hai đường thẳng vuông góc**

Hai đường thẳng vuông góc là hai đường thẳng cắt nhau và tạo thành bốn góc vuông.

Ký hiệu:

$$
a\perp b
$$

Những quan hệ này xuất hiện rất thường xuyên khi chúng ta nghiên cứu các hình đa giác.

---

## 2. Các đa giác cơ bản

### 2.1. Đa giác là gì?

Đa giác là một hình phẳng được giới hạn bởi một đường gấp khúc khép kín gồm các đoạn thẳng.

Mỗi đoạn thẳng được gọi là một cạnh, còn điểm giao nhau giữa hai cạnh liên tiếp được gọi là một đỉnh.

Ví dụ, một đa giác có ba cạnh được gọi là tam giác, đa giác có bốn cạnh được gọi là tứ giác.

Một số loại đa giác thường gặp:

- Tam giác: Có 3 cạnh.
- Tứ giác: Có 4 cạnh.
- Ngũ giác: Có 5 cạnh.
- Lục giác: Có 6 cạnh.

Đối với một đa giác có $n$ cạnh, chúng ta có thể tính tổng các góc trong theo công thức:

$$
\boxed{S=(n-2)\cdot180^\circ}
$$

Ví dụ, đối với tứ giác:

$$
S=(4-2)\cdot180^\circ=360^\circ
$$

Đối với ngũ giác:

$$
S=(5-2)\cdot180^\circ=540^\circ
$$

Công thức này được xây dựng dựa trên việc chia đa giác thành những tam giác có chung một đỉnh.

### 2.2. Chu vi và diện tích

Trước khi tìm hiểu từng loại hình, chúng ta cần phân biệt hai đại lượng quan trọng.

**Chu vi**

Chu vi là tổng độ dài các cạnh bao quanh một hình.

Ví dụ, một hình chữ nhật có chiều dài $a$ và chiều rộng $b$ thì chu vi là:

$$
\boxed{P=2(a+b)}
$$

**Diện tích**

Diện tích biểu diễn phần mặt phẳng được giới hạn bên trong một hình.

Đơn vị diện tích là đơn vị độ dài bình phương, chẳng hạn:

$$
cm^2,\quad m^2
$$

Cần phân biệt rằng chu vi đo độ dài đường bao, còn diện tích đo phần mặt phẳng được bao phủ.

---

## 3. Hình chữ nhật

### 3.1. Định nghĩa

Hình chữ nhật là một tứ giác có bốn góc vuông.

Nói cách khác, tất cả các góc của hình chữ nhật đều có số đo bằng:

$$
90^\circ
$$

Một hình chữ nhật có hai cặp cạnh đối diện song song và bằng nhau.

Hình minh họa:

<p align="center">
  <img src="../static/geometry_1.png" alt="Hình chữ nhật ABCD (nguồn: Wikipedia)" width="400"/>
</p>

Giả sử hình chữ nhật $ABCD$ có:

$$
AB=CD=a
$$

$$
AD=BC=b
$$

Trong đó:

- $a$ là chiều dài.
- $b$ là chiều rộng.

### 3.2. Các tính chất của hình chữ nhật

Hình chữ nhật có những tính chất quan trọng sau:

**Tính chất 1: Các cạnh đối diện song song và bằng nhau.**

$$
AB\parallel CD
$$

$$
AD\parallel BC
$$

Đồng thời:

$$
AB=CD,\qquad AD=BC
$$

**Tính chất 2: Bốn góc đều là góc vuông.**

$$
\angle A=\angle B=\angle C=\angle D=90^\circ
$$

**Tính chất 3: Hai đường chéo bằng nhau.**

Gọi $AC$ và $BD$ là hai đường chéo của hình chữ nhật.

Ta có:

$$
\boxed{AC=BD}
$$

**Tính chất 4: Hai đường chéo cắt nhau tại trung điểm của mỗi đường.**

Gọi $O$ là giao điểm của hai đường chéo.

Khi đó:

$$
OA=OC
$$

$$
OB=OD
$$

Ngoài ra, hình chữ nhật có tâm đối xứng là giao điểm của hai đường chéo.

### 3.3. Công thức chu vi

Chu vi là tổng độ dài bốn cạnh.

Do hai cặp cạnh đối diện bằng nhau:

$$
P=a+b+a+b
$$

Suy ra:

$$
\boxed{P=2(a+b)}
$$

### 3.4. Công thức diện tích

Diện tích hình chữ nhật được tính bằng tích chiều dài và chiều rộng.

$$
\boxed{S=a\cdot b}
$$

Ví dụ, một hình chữ nhật có chiều dài $8$ và chiều rộng $5$.

Chu vi:

$$
P=2(8+5)=26
$$

Diện tích:

$$
S=8\cdot5=40
$$

### 3.5. Độ dài đường chéo

Đường chéo của hình chữ nhật chia hình thành hai tam giác vuông.

Xét tam giác vuông $ABC$, với:

$$
AB=a,\qquad BC=b
$$

Theo định lý Pythagore:

$$
AC^2=AB^2+BC^2
$$

Suy ra:

$$
AC^2=a^2+b^2
$$

Do đó:

$$
\boxed{AC=\sqrt{a^2+b^2}}
$$

Đây cũng chính là độ dài đường chéo của hình chữ nhật.

---

## 4. Hình vuông

### 4.1. Định nghĩa

Hình vuông là tứ giác có bốn cạnh bằng nhau và bốn góc vuông.

Hình vuông có thể được xem là một trường hợp đặc biệt của hình chữ nhật và hình thoi.

Giả sử hình vuông $ABCD$ có độ dài mỗi cạnh bằng $a$.

### 4.2. Các tính chất

Hình vuông có những tính chất sau:

- Bốn cạnh bằng nhau.
- Bốn góc đều bằng $90^\circ$.
- Hai cặp cạnh đối diện song song.
- Hai đường chéo bằng nhau.
- Hai đường chéo vuông góc với nhau.
- Hai đường chéo cắt nhau tại trung điểm của mỗi đường.
- Hai đường chéo đồng thời là các đường phân giác của những góc tại đỉnh.

### 4.3. Công thức chu vi

Vì bốn cạnh đều bằng $a$, chu vi hình vuông là:

$$
\boxed{P=4a}
$$

### 4.4. Công thức diện tích

Diện tích hình vuông bằng tích của hai cạnh kề nhau:

$$
\boxed{S=a^2}
$$

### 4.5. Độ dài đường chéo

Đường chéo của hình vuông chia nó thành hai tam giác vuông có hai cạnh góc vuông đều bằng $a$.

Theo định lý Pythagore:

$$
d^2=a^2+a^2
$$

Do đó:

$$
\boxed{d=a\sqrt2}
$$

---

## 5. Tam giác

### 5.1. Định nghĩa

Tam giác là đa giác có ba cạnh và ba đỉnh.

Giả sử chúng ta có tam giác $ABC$ với độ dài ba cạnh lần lượt là:

$$
AB=c,\qquad BC=a,\qquad CA=b
$$

Tam giác là một trong những hình cơ bản nhất của hình học vì nhiều hình phức tạp có thể được chia thành các tam giác nhỏ hơn để tính toán.

### 5.2. Tổng ba góc trong tam giác

Một tính chất quan trọng của mọi tam giác là tổng ba góc trong bằng:

$$
\boxed{180^\circ}
$$

Với tam giác $ABC$:

$$
\angle A+\angle B+\angle C=180^\circ
$$

Tính chất này giúp chúng ta xác định một góc chưa biết khi đã biết hai góc còn lại.

Ví dụ:

$$
\angle A=50^\circ
$$

$$
\angle B=60^\circ
$$

Khi đó:

$$
\angle C=180^\circ-50^\circ-60^\circ
$$

Suy ra:

$$
\boxed{\angle C=70^\circ}
$$

### 5.3. Phân loại tam giác theo cạnh

**Tam giác đều**

Là tam giác có ba cạnh bằng nhau.

$$
a=b=c
$$

Ba góc của tam giác đều cũng bằng nhau:

$$
\angle A=\angle B=\angle C=60^\circ
$$

Chu vi:

$$
\boxed{P=3a}
$$

Diện tích:

$$
\boxed{S=\frac{a^2\sqrt3}{4}}
$$

**Tam giác cân**

Là tam giác có hai cạnh bằng nhau.

Ví dụ:

$$
AB=AC
$$

Khi đó, hai góc ở đáy bằng nhau:

$$
\angle B=\angle C
$$

**Tam giác thường**

Là tam giác có ba cạnh không bằng nhau.

### 5.4. Phân loại tam giác theo góc

Ngoài cách phân loại theo cạnh, chúng ta còn có thể phân loại tam giác dựa trên số đo các góc.

- Tam giác nhọn: Cả ba góc đều nhỏ hơn $90^\circ$.
- Tam giác vuông: Có một góc bằng $90^\circ$.
- Tam giác tù: Có một góc lớn hơn $90^\circ$.

Một tam giác không thể có hai góc vuông hoặc hai góc tù vì tổng ba góc trong luôn bằng $180^\circ$.

### 5.5. Chu vi tam giác

Chu vi là tổng độ dài ba cạnh:

$$
\boxed{P=a+b+c}
$$

### 5.6. Diện tích tam giác

Diện tích tam giác được tính bằng một nửa tích của độ dài đáy và chiều cao tương ứng.

$$
\boxed{S=\frac{1}{2}ah}
$$

Trong đó:

- $a$ là độ dài cạnh được chọn làm đáy.
- $h$ là chiều cao tương ứng với cạnh đáy đó.

Chiều cao là đoạn thẳng vuông góc kẻ từ một đỉnh đến đường thẳng chứa cạnh đối diện.

Lưu ý rằng chiều cao không nhất thiết nằm bên trong tam giác. Đối với một số tam giác tù, đường cao có thể nằm ngoài tam giác.

### 5.7. Định lý Pythagore

Định lý Pythagore là một trong những định lý quan trọng nhất trong hình học Euclid.

Đối với tam giác vuông, bình phương cạnh huyền bằng tổng bình phương hai cạnh góc vuông.

Giả sử tam giác $ABC$ vuông tại $A$.

Khi đó:

- $AB$ và $AC$ là hai cạnh góc vuông.
- $BC$ là cạnh huyền.

Ta có:

$$
\boxed{BC^2=AB^2+AC^2}
$$

Ví dụ, một tam giác vuông có hai cạnh góc vuông lần lượt là $3$ và $4$.

Cạnh huyền được tính bằng:

$$
c^2=3^2+4^2
$$

$$
c^2=25
$$

Suy ra:

$$
\boxed{c=5}
$$

Định lý này đặc biệt hữu ích khi tính độ dài đường chéo, khoảng cách giữa hai điểm và những đại lượng liên quan đến tam giác vuông.

### 5.8. Công thức Heron

Trong trường hợp chúng ta biết độ dài cả ba cạnh của tam giác nhưng không biết chiều cao, có thể sử dụng công thức Heron để tính diện tích.

Đặt nửa chu vi:

$$
p=\frac{a+b+c}{2}
$$

Khi đó, diện tích tam giác là:

$$
\boxed{S=\sqrt{p(p-a)(p-b)(p-c)}}
$$

Ví dụ, xét tam giác có ba cạnh:

$$
a=3,\qquad b=4,\qquad c=5
$$

Ta có:

$$
p=\frac{3+4+5}{2}=6
$$

Áp dụng công thức Heron:

$$
S=\sqrt{6(6-3)(6-4)(6-5)}
$$

$$
S=\sqrt{36}
$$

Do đó:

$$
\boxed{S=6}
$$

---

## 6. Đường tròn

### 6.1. Định nghĩa

Đường tròn là tập hợp tất cả các điểm trong mặt phẳng có khoảng cách đến một điểm cố định bằng nhau.

Điểm cố định được gọi là tâm đường tròn.

Khoảng cách từ tâm đến một điểm bất kỳ trên đường tròn được gọi là bán kính.

Hình minh họa:

<p align="center">
  <img src="../static/geometry_2.png" alt="Đường tròn tâm O bán kính R (nguồn: Wikipedia)" width="400"/>
</p>

Giả sử đường tròn có tâm $O$ và bán kính $R$.

### 6.2. Các thành phần cơ bản

**Tâm đường tròn**

Là điểm cố định nằm chính giữa đường tròn.

**Bán kính**

Là đoạn thẳng nối tâm với một điểm bất kỳ trên đường tròn.

**Đường kính**

Là đoạn thẳng đi qua tâm và có hai đầu mút nằm trên đường tròn.

Đường kính có độ dài gấp đôi bán kính:

$$
\boxed{d=2R}
$$

**Dây cung**

Là đoạn thẳng nối hai điểm bất kỳ trên đường tròn.

Đường kính cũng là dây cung có độ dài lớn nhất.

### 6.3. Chu vi đường tròn

Chu vi đường tròn được tính bằng:

$$
\boxed{C=2\pi R}
$$

Trong đó:

$$
\pi\approx3.141592653589793
$$

Đây là một hằng số toán học biểu diễn tỷ số giữa chu vi và đường kính của mọi đường tròn.

Vì $d=2R$, chúng ta cũng có thể viết:

$$
\boxed{C=\pi d}
$$

### 6.4. Diện tích hình tròn

Cần phân biệt đường tròn và hình tròn:

- Đường tròn là đường bao gồm tất cả các điểm cách tâm một khoảng bằng bán kính.
- Hình tròn bao gồm toàn bộ phần mặt phẳng nằm bên trong và trên đường bao đó.

Diện tích hình tròn được tính bằng:

$$
\boxed{S=\pi R^2}
$$

Ví dụ, một hình tròn có bán kính:

$$
R=5
$$

Chu vi:

$$
C=2\pi\cdot5=10\pi
$$

Diện tích:

$$
S=\pi\cdot5^2=25\pi
$$

### 6.5. Góc ở tâm và cung tròn

Góc ở tâm là góc có đỉnh trùng với tâm đường tròn.

Nếu một góc ở tâm có số đo $\alpha$, cung tròn tương ứng chiếm một phần của toàn bộ đường tròn.

Độ dài cung tròn được tính bằng:

$$
\boxed{L=\frac{\alpha}{360^\circ}\cdot2\pi R}
$$

Diện tích hình quạt tròn được tính bằng:

$$
\boxed{S=\frac{\alpha}{360^\circ}\cdot\pi R^2}
$$

Trong đó:

- $\alpha$ là số đo góc ở tâm tính bằng độ.
- $R$ là bán kính đường tròn.

Nếu góc được tính bằng radian $\theta$, chúng ta có thể sử dụng:

$$
\boxed{L=R\theta}
$$

và:

$$
\boxed{S=\frac12R^2\theta}
$$

---

## 7. Hệ tọa độ trong mặt phẳng

### 7.1. Hệ tọa độ là gì?

Trong những phần trước, chúng ta chủ yếu mô tả hình học bằng các hình vẽ và độ dài cạnh.

Tuy nhiên, khi giải quyết bài toán bằng máy tính, việc biểu diễn các điểm bằng tọa độ sẽ giúp chúng ta dễ dàng tính toán hơn.

Hệ tọa độ Descartes trong mặt phẳng gồm hai trục số vuông góc với nhau:

- Trục hoành $Ox$.
- Trục tung $Oy$.

Giao điểm của hai trục được gọi là gốc tọa độ và có tọa độ:

$$
O(0,0)
$$

Một điểm bất kỳ trong mặt phẳng được biểu diễn bằng một cặp tọa độ:

$$
A(x,y)
$$

Trong đó:

- $x$ biểu diễn vị trí của điểm theo phương ngang.
- $y$ biểu diễn vị trí của điểm theo phương dọc.

### 7.2. Khoảng cách giữa hai điểm

Giả sử chúng ta có hai điểm:

$$
A(x_1,y_1)
$$

$$
B(x_2,y_2)
$$

Để tính khoảng cách giữa hai điểm, chúng ta có thể xây dựng một tam giác vuông từ độ chênh lệch tọa độ theo hai phương.

Độ dài theo phương ngang là:

$$
|x_2-x_1|
$$

Độ dài theo phương dọc là:

$$
|y_2-y_1|
$$

Theo định lý Pythagore, bình phương khoảng cách giữa hai điểm bằng tổng bình phương hai độ chênh lệch tọa độ.

Do đó:

$$
\boxed{
AB=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}
}
$$

Ví dụ, xét hai điểm:

$$
A(1,2)
$$

$$
B(4,6)
$$

Khoảng cách giữa chúng là:

$$
AB=\sqrt{(4-1)^2+(6-2)^2}
$$

$$
AB=\sqrt{9+16}
$$

Suy ra:

$$
\boxed{AB=5}
$$

### 7.3. Trung điểm của đoạn thẳng

Giả sử chúng ta có hai điểm:

$$
A(x_1,y_1),\qquad B(x_2,y_2)
$$

Trung điểm của đoạn thẳng $AB$ là điểm nằm chính giữa hai đầu mút.

Gọi $M$ là trung điểm của $AB$.

Tọa độ của $M$ được tính bằng trung bình cộng tọa độ tương ứng của hai điểm:

$$
\boxed{
M\left(
\frac{x_1+x_2}{2},
\frac{y_1+y_2}{2}
\right)
}
$$

Ví dụ, với:

$$
A(2,4),\qquad B(6,8)
$$

Ta có:

$$
M\left(
\frac{2+6}{2},
\frac{4+8}{2}
\right)
$$

Vậy:

$$
\boxed{M(4,6)}
$$

### 7.4. Hệ số góc của đường thẳng

Hệ số góc mô tả mức độ nghiêng của một đường thẳng so với phương ngang.

Với hai điểm phân biệt:

$$
A(x_1,y_1),\qquad B(x_2,y_2)
$$

nếu:

$$
x_1\ne x_2
$$

thì hệ số góc của đường thẳng đi qua hai điểm được tính bằng:

$$
\boxed{k=\frac{y_2-y_1}{x_2-x_1}}
$$

Hệ số góc có thể được sử dụng để xét một số quan hệ giữa các đường thẳng:

- Hai đường thẳng song song có cùng hệ số góc nếu cả hai đều không thẳng đứng.
- Hai đường thẳng vuông góc có tích hai hệ số góc bằng $-1$, nếu cả hai hệ số góc đều xác định.

Cần chú ý rằng đường thẳng đứng không có hệ số góc xác định vì mẫu số bằng $0$.

Trong lập trình, chúng ta cũng cần hạn chế sử dụng phép chia số thực khi kiểm tra các quan hệ hình học chính xác. Có thể sử dụng những phép biến đổi đại số để tránh sai số trong nhiều trường hợp.

---

## 8. Một số lưu ý khi giải bài toán hình học

### 8.1. Phân biệt độ dài và bình phương độ dài

Giả sử khoảng cách giữa hai điểm được tính bởi:

$$
d=\sqrt{x^2+y^2}
$$

Trong nhiều bài toán, chúng ta chỉ cần so sánh khoảng cách mà không cần biết giá trị chính xác của nó.

Khi đó, thay vì tính căn bậc hai, chúng ta có thể so sánh bình phương khoảng cách:

$$
d^2=x^2+y^2
$$

Ví dụ, để so sánh hai khoảng cách:

$$
d_1=\sqrt{a^2+b^2}
$$

$$
d_2=\sqrt{c^2+d^2}
$$

Vì các khoảng cách đều không âm, chúng ta có thể so sánh:

$$
a^2+b^2
$$

và:

$$
c^2+d^2
$$

mà không cần tính căn bậc hai.

Cách làm này giúp giảm những phép tính không cần thiết và tránh một phần sai số số thực.

### 8.2. Đơn vị đo

Khi thực hiện các phép tính hình học, chúng ta cần đảm bảo những đại lượng được sử dụng có cùng đơn vị.

Ví dụ, không thể trực tiếp cộng một đoạn dài $5$ cm với một đoạn dài $2$ m nếu chưa chuyển đổi về cùng đơn vị.

Ngoài ra, cần phân biệt:

- Độ dài có đơn vị như cm, m.
- Diện tích có đơn vị như $cm^2,m^2$.
- Góc có thể được biểu diễn bằng độ hoặc radian.

### 8.3. Sai số khi tính toán

Trong lập trình, một số phép toán hình học có thể tạo ra kết quả không phải số nguyên.

Ví dụ:

$$
\sqrt2,\qquad\pi,\qquad\sin 30^\circ
$$

Khi sử dụng kiểu số thực để lưu trữ, kết quả có thể không hoàn toàn chính xác do giới hạn biểu diễn của máy tính.

Vì vậy, khi giải quyết bài toán hình học, chúng ta cần chú ý:

- Sử dụng kiểu số thực có độ chính xác phù hợp.
- Tránh so sánh hai số thực bằng phép bằng tuyệt đối trong những trường hợp có sai số tính toán.
- Sử dụng bình phương khoảng cách khi không cần tính căn bậc hai.
- Chọn một ngưỡng sai số phù hợp khi cần so sánh các kết quả gần bằng nhau.

Đây là những vấn đề sẽ xuất hiện thường xuyên hơn khi chúng ta bắt đầu giải quyết các bài toán hình học bằng chương trình.

---

## 9. Tổng kết

Hình học Euclid cung cấp những kiến thức nền tảng để nghiên cứu hình dạng, kích thước và mối quan hệ giữa các đối tượng trong mặt phẳng.

Trong tài liệu này, chúng ta đã ôn tập những nội dung cơ bản:

- Các đối tượng hình học như điểm, đường thẳng, đoạn thẳng và góc.
- Những tính chất của các đa giác.
- Hình chữ nhật và hình vuông.
- Các loại tam giác, định lý Pythagore và công thức tính diện tích.
- Đường tròn, chu vi và diện tích hình tròn.
- Hệ tọa độ và cách tính khoảng cách giữa hai điểm.

Đây là những kiến thức cơ bản nhưng có vai trò rất quan trọng khi giải quyết các bài toán hình học trong lập trình thi đấu.

Điều quan trọng không chỉ là ghi nhớ các công thức, mà còn phải hiểu chúng được xây dựng từ những tính chất hình học nào và có thể áp dụng trong những trường hợp nào.

Khi nắm vững nền tảng này, chúng ta sẽ dễ dàng tiếp cận những nội dung nâng cao hơn như tính diện tích đa giác, xác định vị trí tương đối giữa các điểm và đường thẳng, giao điểm của các đối tượng hình học và những bài toán hình học tính toán khác.
