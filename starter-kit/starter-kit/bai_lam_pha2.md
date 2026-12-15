# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:Hoang Cong Dung**
- **Lớp:HCM-KS25-CNTT7**
- **Link repository:https://github.com/duqz-24/HCM-KS25-CNTT7_CTDL-GT-H01_DE04**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.6. Ô tô rời hàng chờ

- [x] `roi_hang`

Phương thức `roi_hang(value)` tìm node có mã phiếu sửa tương ứng trong hàng đợi. Nếu tìm thấy, xóa node đầu tiên có giá trị bằng `value`, cập nhật lại liên kết `head`, `tail`, `_size` và trả về `True`. Nếu không tìm thấy, trả về `False` và giữ nguyên hàng đợi.

## 4.7. Kiểm thử roi_hang với pytest

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
FF                                                                       [100%]

FAILED test_roi_hang.py::test_roi_o_to_cuoi_hang
FAILED test_roi_hang.py::test_roi_o_to_dau_hang

2 failed in 0.21s
```

Nguyên nhân: Phương thức `roi_hang()` trả về `None` thay vì `True` khi tìm thấy mã phiếu sửa cần xóa.

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("PS-111")
   roi_hang trả None; to_list() = []; size() = None; head is None: True; tail is None: True

TH2. Hàng chỉ có PS-111, ô tô đó rời hàng
   roi_hang trả None; to_list() = []; size() = None; head is None: True; tail is None: True

TH3. Hàng PS-111, PS-222, PS-333; ô tô cuối rời hàng, sau đó thêm PS-444
   roi_hang trả None; to_list() = []; size() = None; head is None: True; tail is None: True
   Sau khi thêm PS-444: to_list() = []; size() = None; head is None: True; tail is None: True

TH4. Hàng PS-111, PS-222; gọi roi_hang("PS-999") (không có trong hàng)
   roi_hang trả None; to_list() = []; size() = None; head is None: True; tail is None: True
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Sai | Phải trả về False nhưng hiện tại trả về None. |
| TH2. Hàng chỉ có 1 ô tô, ô tô đó rời hàng | Sai | Phải xóa node duy nhất, cập nhật head và tail thành None, trả về True. |
| TH3. Ô tô cuối rời hàng, sau đó thêm 1 ô tô mới | Sai | Chưa kiểm chứng được việc cập nhật tail và thêm node mới do phương thức trả về None. |
| TH4. Mã phiếu sửa không có trong hàng | Sai | Phải trả về False và giữ nguyên hàng đợi. |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Có thể phải duyệt toàn bộ danh sách liên kết để tìm node có giá trị cần xóa. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cần thay đổi liên kết giữa các node và cập nhật head hoặc tail nếu cần. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, độ phức tạp của cả phương thức vẫn là O(n), vì vẫn phải duyệt qua các node để tìm giá trị cần xóa. Danh sách liên kết đôi chỉ giúp thao tác xóa node thuận tiện hơn khi đã biết node cần xóa nhờ có thêm liên kết đến node phía trước.