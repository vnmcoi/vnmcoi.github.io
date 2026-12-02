# Giới thiệu về lập trình thi đấu và C++

## 1. Lập trình thi đấu — Thi đấu lập trình

### 1.1. Lập trình thi đấu là gì?

lập trình thi đấu, thường được viết tắt là CP, là một hình thức giải quyết các bài toán bằng cách thiết kế thuật toán và hiện thực hóa chúng thông qua ngôn ngữ lập trình.

Trong CP, người tham gia nhận được một bài toán với những yêu cầu và điều kiện cụ thể. Nhiệm vụ là xây dựng một chương trình có thể giải quyết bài toán đó một cách chính xác và hiệu quả.

Các bài toán có thể liên quan đến:

- Toán học và lý thuyết số.
- Xử lý dữ liệu và chuỗi ký tự.
- Cấu trúc dữ liệu.
- Đồ thị và các bài toán trên đồ thị.
- Quy hoạch động.
- Tối ưu hóa.
- Hình học tính toán.

Điểm đặc biệt của lập trình thi đấu là người giải không chỉ cần tìm ra một phương pháp đúng, mà còn phải quan tâm đến khả năng thực thi của phương pháp đó.

Một lời giải có thể hoàn toàn đúng về mặt toán học nhưng vẫn không được chấp nhận nếu chương trình chạy quá lâu hoặc sử dụng quá nhiều bộ nhớ.

Vì vậy, trong CP, chúng ta thường phải quan tâm đến ba yếu tố:

**1. Tính đúng đắn (Correctness)**

Chương trình phải giải quyết chính xác yêu cầu của bài toán và cho ra kết quả đúng đối với mọi trường hợp nằm trong phạm vi đề bài.

**2. Hiệu quả (Efficiency)**

Chương trình phải sử dụng thời gian và bộ nhớ hợp lý để xử lý dữ liệu đầu vào.

**3. Tính hiện thực (Implementation)**

Một ý tưởng giải toán tốt cần được chuyển thành chương trình có cấu trúc rõ ràng, hoạt động chính xác và không mắc lỗi trong quá trình thực thi.

Ba yếu tố này có mối quan hệ chặt chẽ với nhau. Một lời giải tốt không chỉ cần đúng mà còn phải có khả năng chạy được trong những giới hạn mà bài toán đưa ra.

### 1.2. Lập trình thi đấu khác gì với lập trình thông thường?

Lập trình là quá trình xây dựng chương trình máy tính để thực hiện một nhiệm vụ nhất định.

Chẳng hạn:

- Xây dựng một trang web.
- Phát triển một ứng dụng điện thoại.
- Quản lý cơ sở dữ liệu.
- Tạo một phần mềm chỉnh sửa hình ảnh.
- Xây dựng hệ thống xử lý dữ liệu.

Trong khi đó, lập trình thi đấu tập trung vào việc giải quyết các bài toán có cấu trúc rõ ràng, thường yêu cầu người tham gia tìm ra một thuật toán phù hợp.

Điều này không có nghĩa CP không phải là lập trình. Ngược lại, CP là một môi trường rèn luyện khả năng giải quyết vấn đề bằng lập trình.

Sự khác biệt chủ yếu nằm ở mục tiêu:

- Lập trình ứng dụng thường hướng đến việc xây dựng một sản phẩm hoặc hệ thống đáp ứng nhu cầu thực tế.
- lập trình thi đấu hướng đến việc tìm kiếm và hiện thực hóa những lời giải chính xác, hiệu quả cho các bài toán được đưa ra.

Hai lĩnh vực này có thể sử dụng chung nhiều kiến thức về thuật toán, cấu trúc dữ liệu và ngôn ngữ lập trình.

### 1.3. Tại sao cần học lập trình thi đấu?

Một trong những lý do quan trọng nhất là CP giúp chúng ta phát triển tư duy giải quyết vấn đề.

Khi gặp một bài toán mới, người giải cần:

1. Đọc và xác định chính xác yêu cầu.
2. Phân tích dữ liệu đầu vào và kết quả cần tìm.
3. Nhận ra những tính chất toán học hoặc cấu trúc có liên quan.
4. Xây dựng một phương pháp giải.
5. Đánh giá tính đúng đắn và hiệu quả của phương pháp.
6. Hiện thực hóa phương pháp bằng ngôn ngữ lập trình.

Quá trình này không chỉ giúp chúng ta học cách viết chương trình mà còn rèn luyện khả năng phân tích, trừu tượng hóa và xây dựng lập luận.

Một bài toán có thể có nhiều cách giải khác nhau. Tuy nhiên, không phải cách giải nào cũng phù hợp với giới hạn dữ liệu của bài toán.

Đây chính là lý do chúng ta cần nghiên cứu thuật toán.

---

## 2. Thuật toán — Nền tảng của việc giải quyết vấn đề

### 2.1. Thuật toán là gì?

Thuật toán (Algorithm) là một tập hợp hữu hạn các bước được xác định rõ ràng, có thứ tự và có thể thực hiện được nhằm giải quyết một bài toán hoặc một lớp bài toán nhất định.

Nói cách khác, thuật toán mô tả cách chúng ta đi từ dữ liệu đầu vào đến kết quả mong muốn.

Một thuật toán thường có ba thành phần cơ bản:

- **Đầu vào (Input):** Dữ liệu được cung cấp cho thuật toán.
- **Quá trình xử lý (Process):** Các bước thực hiện để giải quyết bài toán.
- **Đầu ra (Output):** Kết quả mà thuật toán tạo ra.

Ví dụ, xét bài toán tìm số lớn nhất trong một dãy số nguyên.

Cho dãy:

$$
A=[3,8,2,11,5].
$$

Chúng ta cần tìm phần tử lớn nhất của dãy.

Một cách giải là:

1. Giả sử phần tử đầu tiên là số lớn nhất hiện tại.
2. Xét lần lượt các phần tử còn lại.
3. Nếu phần tử đang xét lớn hơn giá trị lớn nhất hiện tại, cập nhật giá trị lớn nhất.
4. Sau khi xét hết dãy, trả về giá trị lớn nhất.

Kết quả:

$$
\boxed{11}
$$

Đây là một thuật toán vì chúng ta đã xác định được một chuỗi bước thực hiện cụ thể để giải quyết bài toán.

### 2.2. Một thuật toán không phải là một chương trình

Đây là một điểm cần phân biệt.

Thuật toán và chương trình máy tính có mối liên hệ chặt chẽ, nhưng chúng không phải cùng một khái niệm.

**Thuật toán** là phương pháp giải quyết bài toán, được mô tả bằng các bước logic.

**Chương trình** là cách chúng ta hiện thực hóa thuật toán bằng một ngôn ngữ lập trình để máy tính có thể thực thi.

Ví dụ, thuật toán tìm số lớn nhất trong một dãy có thể được mô tả bằng lời, bằng mã giả hoặc bằng lưu đồ.

Sau đó, chúng ta có thể hiện thực hóa thuật toán đó bằng:

- C++.
- Python.
- Java.
- Rust.

Mặc dù chương trình có thể được viết bằng những ngôn ngữ khác nhau, thuật toán về bản chất vẫn là một phương pháp giải quyết cùng một bài toán.

Điều này đặc biệt quan trọng trong lập trình thi đấu: chúng ta cần hiểu thuật toán trước khi quan tâm đến việc viết nó bằng ngôn ngữ nào.

### 2.3. Thuật toán không phải là một mẹo giải bài

Một lỗi thường gặp khi mới học CP là ghi nhớ một vài cách giải cho những bài toán cụ thể rồi cố gắng áp dụng chúng vào những bài toán khác.

Tuy nhiên, mục tiêu của việc học thuật toán không phải là ghi nhớ thật nhiều lời giải riêng lẻ.

Thay vào đó, chúng ta cần hiểu:

- Thuật toán giải quyết loại bài toán nào?
- Thuật toán dựa trên tính chất toán học nào?
- Những điều kiện nào phải được thỏa mãn?
- Trong trường hợp nào thuật toán không còn đúng?
- Có thể mở rộng hoặc kết hợp thuật toán với những phương pháp khác hay không?

Ví dụ, thuật toán Dijkstra được sử dụng để tìm đường đi ngắn nhất từ một đỉnh nguồn đến các đỉnh khác trong một đồ thị có trọng số không âm.

Ở đây, một số khái niệm cần được hiểu rõ:

**Đồ thị (Graph):** Một cấu trúc toán học bao gồm các đỉnh và các cạnh nối giữa chúng.

**Trọng số (Weight):** Một giá trị được gán cho cạnh, thường được sử dụng để biểu diễn chi phí hoặc độ dài khi di chuyển.

**Đỉnh (Vertex):** Một đối tượng trong đồ thị.

**Đường đi (Path):** Một dãy các đỉnh được kết nối thông qua những cạnh tương ứng.

**Đường đi ngắn nhất (Shortest Path):** Đường đi có tổng trọng số nhỏ nhất trong số những đường đi hợp lệ giữa hai đỉnh.

Thuật toán Dijkstra yêu cầu trọng số của các cạnh không âm. Nếu xuất hiện cạnh có trọng số âm, thuật toán không còn đảm bảo tính đúng đắn trong trường hợp tổng quát.

Vì vậy, không thể chỉ nhớ rằng Dijkstra là thuật toán tìm đường đi ngắn nhất rồi áp dụng nó cho mọi bài toán có liên quan đến đường đi.

Chúng ta phải hiểu rõ điều kiện và phạm vi sử dụng của thuật toán.

### 2.4. Tại sao cần đánh giá thuật toán?

Giả sử có hai thuật toán cùng giải quyết một bài toán và đều cho kết quả chính xác.

Thuật toán thứ nhất cần thực hiện một số lượng phép tính tăng theo bình phương kích thước dữ liệu đầu vào.

Thuật toán thứ hai chỉ cần thực hiện số lượng phép tính tăng tuyến tính theo kích thước dữ liệu đầu vào.

Khi dữ liệu nhỏ, sự khác biệt có thể chưa đáng kể.

Nhưng khi dữ liệu lớn, thuật toán thứ hai thường hiệu quả hơn rất nhiều.

Đây là lý do chúng ta cần một cách đánh giá thuật toán.

Trong lập trình thi đấu, hai khái niệm quan trọng được sử dụng là:

- **Độ phức tạp thời gian (Time Complexity):** Mô tả tốc độ tăng của lượng công việc tính toán khi kích thước đầu vào tăng.
- **Độ phức tạp bộ nhớ (Space Complexity):** Mô tả tốc độ tăng của lượng bộ nhớ cần sử dụng khi kích thước đầu vào tăng.

Những nội dung này sẽ được nghiên cứu sâu hơn trong các bài học về thuật toán.

Ở giai đoạn đầu, chúng ta chỉ cần hiểu rằng một lời giải không chỉ được đánh giá bằng tính đúng đắn mà còn bằng tài nguyên mà nó sử dụng.

---

## 3. Nền tảng thực hành

Các hoạt động luyện tập của chương trình được tổ chức trên Codeforces.

**Đường dẫn:** [VNMCOI Contest — Codeforces](https://vnmcoi.contest.codeforces.com/)

Các thành viên sử dụng tài khoản và mật khẩu đã được cấp để đăng nhập vào hệ thống.

Codeforces là một nền tảng hỗ trợ tổ chức các cuộc thi và hoạt động luyện tập lập trình. Hệ thống cung cấp những bài toán có dữ liệu đầu vào, đầu ra và bộ kiểm thử để đánh giá tính đúng đắn của chương trình.

Khi một chương trình được gửi lên hệ thống, chương trình sẽ được biên dịch và chạy trên những bộ kiểm thử tương ứng.

Một số kết quả đánh giá thường gặp:

- **Accepted (AC):** Chương trình vượt qua toàn bộ các bộ kiểm thử.
- **Wrong Answer (WA):** Chương trình chạy được nhưng kết quả không chính xác ở ít nhất một trường hợp kiểm thử.
- **Time Limit Exceeded (TLE):** Chương trình vượt quá giới hạn thời gian.
- **Memory Limit Exceeded (MLE):** Chương trình sử dụng vượt quá giới hạn bộ nhớ.
- **Compilation Error (CE):** Chương trình không thể biên dịch thành công.

Việc hiểu các trạng thái này sẽ giúp người học phân biệt lỗi về mặt thuật toán, lỗi trong quá trình hiện thực hóa và những vấn đề liên quan đến hiệu năng.
