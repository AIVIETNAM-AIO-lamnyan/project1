# Project 1 — Xây dựng ứng dụng tra cứu và tóm tắt bài viết công nghệ

## 1. Mô tả ứng dụng

Ứng dụng phục vụ người đọc một kho bài viết kỹ thuật tiếng Việt thuộc các chủ đề như lập trình, mạng máy tính và cơ sở dữ liệu. Người đọc nhập từ khóa để tìm bài, mở một kết quả và xem các câu tiêu biểu trước khi quyết định đọc toàn văn. Người viết có thể đóng góp bài mới ngay trên giao diện web.

Trọng tâm của đồ án là cài đặt bằng C hai thao tác xử lý văn bản: tìm bài trên toàn bộ kho bằng **chỉ mục đảo và BM25**, sau đó tóm tắt một bài bằng **đồ thị câu và TextRank**. Cả hai sử dụng trực tiếp dữ liệu trong thư mục của ứng dụng và chạy được trên máy cá nhân.

## 2. Dữ liệu đầu vào

Thư mục `data/articles/` chứa các bài viết dạng văn bản thuần UTF-8. Mỗi file là một bài. Tên file có dạng `<article_id>.txt`, trong đó ID do ứng dụng sinh và độc lập với tiêu đề. Dòng đầu chứa tiêu đề, dòng thứ hai để trống, phần còn lại là nội dung. Ví dụ về nội dung một file:

```text
Xử lý va chạm trong bảng băm

Va chạm xảy ra khi hai khóa được ánh xạ vào cùng một vị trí.
Với phương pháp nối chuỗi, các phần tử cùng vị trí được lưu trong một danh sách.
Một cách xử lý khác là dò tìm vị trí trống ngay trong mảng.
```

Ứng dụng giữ nguyên văn bản gốc để hiển thị. Bản dùng để so khớp được chuẩn hóa Unicode NFC, chuyển về chữ thường và tách token theo khoảng trắng cùng dấu câu. Quy tắc tách giữ các thuật ngữ có ký hiệu như `C++` và `C#`. Truy vấn và bài viết dùng chung bộ tách token.

## 3. Ba tính năng

### 3.1. Tìm bài viết theo từ khóa

**Đầu vào** là truy vấn, ví dụ `xử lý va chạm bảng băm`. **Đầu ra** là tối đa 5 bài có token khớp, xếp theo độ liên quan. Mỗi kết quả hiển thị tiêu đề và liên kết mở bài.

1. Khi khởi động, chương trình duyệt thư mục, đọc tiêu đề và nội dung từng bài. Dùng bảng băm đếm số lần mỗi token xuất hiện trong bài.
2. Xây **chỉ mục đảo** dưới dạng bảng băm ánh xạ mỗi token sang một mảng động gồm các cặp `(article_id, tần suất)`. Mỗi bài chỉ xuất hiện một lần trong danh sách của một token, nên độ dài danh sách chính là số bài chứa token đó. Lưu thêm độ dài từng bài và tổng số token trong kho.
3. Với mỗi token phân biệt của truy vấn, tra danh sách tương ứng và cộng điểm **BM25** cho các bài trong danh sách. Điểm phụ thuộc vào tần suất token trong bài, số bài có chứa token và độ dài bài so với trung bình.
4. Duyệt các bài đã có điểm và giữ 5 bài tốt nhất bằng **min-heap**. Nếu truy vấn không khớp token nào, trả về danh sách rỗng.

### 3.2. Tóm tắt bài viết đang đọc

**Đầu vào** là ID bài và số câu mong muốn, mặc định 3. **Đầu ra** là các câu được trích nguyên văn, sắp theo thứ tự xuất hiện trong bài.

1. Tách phần nội dung thành câu, lưu vị trí và văn bản gốc trong mảng. Với mỗi câu, tạo tập hợp token sau khi loại các từ phổ biến như “và”, “là”, “của”.
2. Xây **đồ thị vô hướng có trọng số** bằng danh sách kề. Mỗi câu là một đỉnh. Với hai câu khác nhau, lấy số token chung chia cho số token phân biệt trong hợp của hai tập để tính độ tương đồng Jaccard. Thêm cạnh nếu hai câu có token chung.
3. Chạy **TextRank** bằng hai mảng điểm. Mỗi vòng, một câu phân phối điểm cho các câu kề theo tỷ lệ trọng số cạnh. Dừng khi điểm thay đổi dưới ngưỡng hoặc đạt số vòng tối đa. Với đồ thị không có cạnh, lấy các câu đầu theo thứ tự gốc.
4. Lấy các câu điểm cao nhất, sau đó sắp theo vị trí ban đầu. Nếu bài ngắn hơn số câu yêu cầu, hiển thị toàn bộ các câu. Việc so từng cặp câu chỉ thực hiện trên bài đang mở.

### 3.3. Tạo và đưa bài mới vào kho

**Đầu vào** là tiêu đề một dòng và nội dung nhập qua biểu mẫu. **Đầu ra** là trang bài vừa tạo. Bài có thể được tìm kiếm và tóm tắt ngay.

Ứng dụng kiểm tra hai trường bắt buộc, sinh ID riêng rồi ghi file UTF-8 theo định dạng ở mục 2. File được ghi hoàn chỉnh dưới tên tạm rồi đổi tên trong cùng thư mục. Sau khi lưu, chương trình dùng lại hàm lập chỉ mục cho riêng bài mới, cập nhật danh sách bài, số bài và tổng độ dài trước khi báo thành công. Khi khởi động lại, ứng dụng dựng chỉ mục từ các file đã lưu.

## 4. Công nghệ và triển khai

| Thành phần | Công nghệ dự kiến | Vai trò |
|---|---|---|
| Xử lý và lưu trữ | C17, GCC, thư mục file UTF-8 | Tự cài bảng băm, mảng động, min-heap, danh sách kề, BM25 và TextRank. Biên dịch thành thư viện dùng chung trên Linux. |
| Lớp web | Python, Flask, ctypes | Nhận form, chuẩn hóa Unicode bằng thư viện chuẩn và gọi thư viện C. Các thuật toán đều chạy cục bộ, không cần API AI hay khóa dịch vụ. |
| Giao diện | HTML, CSS, mẫu Jinja | Ba màn hình gồm trang tìm kiếm, trang đọc bài có nút tóm tắt và biểu mẫu tạo bài. |
| Deploy bản demo | PythonAnywhere Free | Chạy Flask qua WSGI, đặt thư viện C và thư mục bài viết trong thư mục cá nhân của tài khoản. Khi chạy local, cấu hình đường dẫn trỏ về thư mục trên máy. |
