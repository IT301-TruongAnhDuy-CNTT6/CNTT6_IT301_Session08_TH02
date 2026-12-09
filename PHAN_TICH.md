# Phân tích và thiết kế: Xem tiếp FPT Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem danh sách | Không có | In `to_text()` và `Có <n> chương trình` | Danh sách rỗng: `None` và `Có 0 chương trình` |
| Mở một chương trình (`watch`) | Tên chương trình (`str`) | In `Đang xem: <tên>.` | Tên rỗng hoặc dài hơn 40 ký tự: `Lỗi: Tên chương trình phải có từ 1 đến 40 ký tự`; mở lại chương trình ở đầu không tạo bản trùng; mở chương trình đã có thì chuyển node lên đầu; vượt 5 chương trình thì in `Đã bỏ chương trình cũ nhất: <tên>.` |
| Xem tiếp (`next_show`) | Không có | Trả về và in tên ở `head` | Danh sách rỗng: trả về `None`, in `Không có chương trình để xem tiếp.` |
| Đánh dấu đã xem xong (`finish`) | Tên chương trình (`str`) | In `Đã xem xong <tên>.` | Không có tên trong danh sách: `Lỗi: Không có <tên> trong danh sách xem tiếp`; tên rỗng hoặc dài hơn 40 ký tự: `Lỗi: Tên chương trình phải có từ 1 đến 40 ký tự` |
| Menu chính | Lựa chọn (`str` từ bàn phím) | Thực hiện chức năng 1–5 | Ngoài 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Gọi `make_list()` để tạo danh sách mẫu.
2. Hiển thị menu và nhận lựa chọn.
3. Nếu chọn 1, in danh sách từ `head` và số chương trình.
4. Nếu chọn 2, kiểm tra tên, gọi `watch()`, đưa chương trình lên đầu; nếu vượt giới hạn thì bỏ `tail` và thông báo.
5. Nếu chọn 3, gọi `next_show()` và hiển thị chương trình ở đầu.
6. Nếu chọn 4, gọi `finish()` để xóa chương trình; nếu không tìm thấy thì hiển thị lỗi.
7. Nếu chọn 5, in lời chào và kết thúc; lựa chọn sai thì báo lỗi rồi quay lại menu.

## 3. Sơ đồ head, tail

**Mở lại chương trình đang ở cuối:** ban đầu danh sách có A, B, C, D; D là `tail`.

```text
Trước:
head                                      tail
 |                                         |
 A  ->  B  ->  C  ->  D  ->  None

Gỡ D: cập nhật C.next = None và tail = C.
Thêm D vào đầu:
head                  tail
 |                     |
 D  ->  A  ->  B  ->  C  ->  None
```

**Khi mở chương trình thứ sáu:** danh sách đang đủ 5 chương trình A, B, C, D, E; E là cũ nhất. Thêm F vào đầu rồi bỏ E ở cuối.

```text
Trước:
head                              tail
 |                                 |
 A  ->  B  ->  C  ->  D  ->  E  ->  None

Thêm F vào đầu:
head                                    tail
 |                                       |
 F  ->  A  ->  B  ->  C  ->  D  ->  E  ->  None

Bỏ E: cập nhật D.next = None và tail = D.
Sau:
head                              tail
 |                                 |
 F  ->  A  ->  B  ->  C  ->  D  ->  None
```

## 4. Trường hợp biên

| Phương thức | Trường hợp | Trước | Sau / kết quả |
|---|---|---|---|
| `add_first` | Danh sách rỗng | `head = None`, `tail = None` | Node mới là cả `head` và `tail`; `node.next = None` |
| `add_first` | Đã có node | `head` đang trỏ node đầu | `node.next = head`, sau đó `head = node`; `tail` giữ nguyên |
| `remove` | Danh sách rỗng | `head = None`, `tail = None` | Không đổi, trả về `False` |
| `remove` | Một node duy nhất, tìm thấy | `head` và `tail` cùng trỏ node cần xóa | Đặt `head = None`, `tail = None`, trả về `True` |
| `remove` | Trúng `head` | Có nhiều node, node đầu cần xóa | Đặt `head = head.next`, `tail` giữ nguyên, trả về `True` |
| `remove` | Trúng `tail` | Node cuối cần xóa | Node trước nối tới `None`, cập nhật `tail` về node trước, trả về `True` |
| `remove` | Trúng node ở giữa | Có node trước và node sau | Nối `previous.next = target.next`, `head` và `tail` giữ nguyên, trả về `True` |
| `remove` | Không có giá trị cần xóa | Danh sách không chứa giá trị | Không đổi `head`, `tail` và các liên kết, trả về `False` |
| `watch` | Chương trình đang ở `head` | Chương trình đã đứng đầu | Giữ nguyên danh sách, không tạo node trùng |
| `watch` | Chương trình đang ở `tail` | Chương trình cần chuyển nằm cuối | Gỡ node, lùi `tail` về node trước, đưa node đó lên `head` |
| `watch` | Thêm chương trình thứ sáu | Danh sách đang có 5 node | Thêm node mới vào đầu, gỡ `tail`, cập nhật `tail`; còn 5 node |

## 5. Big-O

| Chức năng | Big-O | Lý do |
|---|---|---|
| `add_first` | O(1) | Chỉ tạo node và cập nhật `head`, `tail` nếu danh sách rỗng. |
| `remove` | O(n) | Trường hợp xấu nhất phải duyệt từ `head` để tìm node cần xóa hoặc node đứng trước `tail`. |
| `watch` | O(n) | Cần tìm chương trình đã có; khi vượt giới hạn phải tìm và xóa node cuối. Các thao tác thêm đầu là O(1). |
| `finish` | O(n) | Gọi `remove`, có thể phải duyệt toàn bộ danh sách để tìm chương trình. |
| `next_show` | O(1) | Chỉ đọc `head.value`, không duyệt danh sách. |
| `to_text` | O(n) | Duyệt toàn bộ n node để tạo chuỗi hiển thị. |
| `count` | O(n) | Duyệt toàn bộ n node để đếm. |
| `find` | O(n) | Trường hợp xấu nhất phải duyệt toàn bộ n node để tìm giá trị. |

Trong `watch`: bước O(n) là tìm node đã tồn tại và/hoặc tìm node cuối để bỏ khi vượt giới hạn. Bước O(1) là tạo node, nối node vào đầu và cập nhật `head`; nếu danh sách rỗng thì cập nhật thêm `tail`.
