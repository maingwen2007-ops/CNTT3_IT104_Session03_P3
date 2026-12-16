| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | 0 vùng | 0 lỗi, 0 cảnh báo | Giống y hệt bản B |
| B | 5 vùng | 5 vùng (`banner`, `navigation`, `main`, `complementary`, `contentinfo`) | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng | 3 vùng `banner`, `navigation`, `main` | 0 lỗi, 0 cảnh báo | Giống y hệt bản B |

# 3

* **Bản C ít vùng hơn bản B dù dùng cùng các thẻ vì:** Thẻ `<footer>` nằm bên trong `<main>`, thẻ `<aside>` nằm bên trong `<article>` nên bản C đã mất 2 vùng `contentinfo` và `complementary` -> Ít hơn bản B 2 vùng.

* **Trình kiểm W3C không giúp chọn được bản tốt vì:**
  Trình kiểm W3C chỉ kiểm tra thẻ HTML có đúng cú pháp hay không. Cú pháp của cả 3 bản đều không có lỗi nên sử dụng W3C sẽ không giúp chọn được bản tốt nhất.

# 4
 Chọn giữ lại **bản B** vì 5 vùng phân chia tiêu chuẩn giúp người dùng dễ dàng nhận diện được cấu trúc của trang.