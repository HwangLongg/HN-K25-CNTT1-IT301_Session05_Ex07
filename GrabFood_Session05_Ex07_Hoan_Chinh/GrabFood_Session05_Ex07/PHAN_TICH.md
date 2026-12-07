# Phân tích lỗi: bỏ món khỏi giỏ hàng GrabFood

## 1. Chạy tay `pop(0)` trên `["A", "B", "C"]`

Ban đầu: `_data = ["A", "B", "C"]`, `_size = 3`, `_capacity = 3`.

- Lấy `value = "A"`.
- Với `j = 0`: chép ô 1 vào ô 0, `_data = ["B", "B", "C"]`, `moves = 1`.
- Với `j = 1`: chép ô 2 vào ô 1, `_data = ["B", "C", "C"]`, `moves = 2`.
- Mã cũ trả về `"A"` nhưng `_size` **vẫn bằng 3**. Vì vậy `items()` cho `["B", "C", "C"]`.

Thiếu hai bước: `_size -= 1` để số món còn 2, và `_data[_size] = None` để xóa tham chiếu thừa ở ô cuối. Sau khi sửa, mảng vật lý là `["B", "C", None]`, còn `items()` là `["B", "C"]`.

## 2. Vì sao "Chè" vẫn trong giỏ?

`pop()` mặc định là `pop(-1)`, đổi thành vị trí cuối (`index = 4`). Không có phần tử nào ở sau nên vòng dịch không chạy. Mã cũ trả về đúng `"Chè"` nhưng không giảm `_size` và không xóa ô cuối. Vì vậy "Chè" vẫn xuất hiện trong `items()`.

## 3. Chạy tay `remove("Trà đá")` của mã cũ

Sau hai lần `pop` lỗi, `_data` là `["Trà đá", "Bánh mì", "Trà đá", "Chè", "Chè"]`, `_size = 5`. Mã cũ chạy `for j in range(self._size)` và không `return` khi tìm thấy:

| j | Có khớp? | `_size` sau vòng | `_data` sau vòng |
|---|---|---|---|
| 0 | Có, gọi `pop(0)` | 5 | `["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"]` |
| 1 | Có, gọi `pop(1)` | 5 | `["Bánh mì", "Chè", "Chè", "Chè", "Chè"]` |
| 2 | Không | 5 | `["Bánh mì", "Chè", "Chè", "Chè", "Chè"]` |
| 3 | Không | 5 | `["Bánh mì", "Chè", "Chè", "Chè", "Chè"]` |
| 4 | Không | 5 | `["Bánh mì", "Chè", "Chè", "Chè", "Chè"]` |

Vòng lặp không dừng vì sau `self.pop(j)` không có `return` hoặc `break`, nên tiếp tục tìm và xóa thêm lần xuất hiện khác. Mã cũ còn thiếu `raise ValueError(...)` khi không có món.

## 4. Hai món trùng liền nhau

Giả sử giỏ `["Trà đá", "Trà đá", "Chè"]`. Nếu `pop` đã sửa nhưng `remove` vẫn không dừng, sau khi xóa ly đầu, ly thứ hai dồn vào vị trí 0. Vòng lặp lại tăng `j` thành 1, nên **bỏ qua ly Trà đá vừa dồn vào vị trí 0**. Với cách lặp theo `_size` ban đầu, các chỉ số về cuối còn có nguy cơ truy cập phần tử ngoài vùng đang dùng. Vì thế cách đúng là tìm từ đầu, gọi `pop(j)` một lần và `return` ngay.

## 5. Số lượt `checks`, `moves` và Big-O

Xét giỏ `n` món trước khi gọi `remove`, và chỉ số đầu tiên khớp là `i` (đếm từ 0). Bộ đếm bắt đầu từ 0:

| Vị trí món | `checks` (so sánh) | `moves` (dịch tham chiếu) | Độ phức tạp |
|---|---:|---:|---|
| Đầu (`i = 0`) | 1 | `n - 1` | O(n) |
| Cuối (`i = n - 1`) | n | 0 | O(n) |
| Không có | n | 0 | O(n) |

Khi không có món, `remove` duyệt hết giỏ rồi báo `ValueError("không tìm thấy món")`. Với `pop(i)`, số lần dịch là `n - i - 1`, nên trường hợp xóa đầu là O(n), xóa cuối là O(1). `checks` và `moves` cộng dồn sau nhiều thao tác, không tự đặt lại về 0.

## 6. Bộ dữ liệu thử

| Dữ liệu thử | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `Basket(["A"]).pop()` | Trả `"A"`; giỏ `[]`, `_size = 0`, `_data[0] is None` | Đúng |
| `Basket([]).pop()` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Đúng |
| `Basket(["Trà", "Trà", "Chè"]).remove("Trà")` | Giỏ `["Trà", "Chè"]`, `checks = 1`, `moves = 2` | Đúng |
| `Basket(["Phở"]).remove("Cơm")` | Báo `ValueError("không tìm thấy món")`, giỏ vẫn `["Phở"]`, `checks = 1` | Đúng |

## 7. Kết luận cách sửa

Trong `pop`, sau khi dồn các món cần giảm `_size` và đặt ô cuối vừa bỏ trống bằng `None`. Trong `remove`, phải dừng ngay sau lần xóa đầu tiên, và báo lỗi khi không tìm thấy món. Không dùng `list.pop` hoặc `list.remove` trên `_data` vì đây là mảng động tự quản lý.
