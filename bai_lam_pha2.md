# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [X] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
KẾT QUẢ THỰC TẾ (lần chạy trước khi roi_hang được thêm vào đúng hang_doi.py):
2 failed in 0.06s
AttributeError: 'LinkedQueue' object has no attribute 'roi_hang'
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
KẾT QUẢ THỰC TẾ (lần chạy trước khi roi_hang được thêm vào đúng hang_doi.py):
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   Lỗi: AttributeError 'LinkedQueue' object has no attribute 'roi_hang'
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   Lỗi: AttributeError 'LinkedQueue' object has no attribute 'roi_hang'
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   Lỗi: AttributeError 'LinkedQueue' object has no attribute 'roi_hang'
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   Lỗi: AttributeError 'LinkedQueue' object has no attribute 'roi_hang'
```

| Trường hợp                                                          | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| ---------------------------------------------------------------------- | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                                       |                             |                    |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng       |                             |                    |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới |                             |                    |
| TH4. Mã tiêm chủng không có trong hàng                           |                             |                    |

### b) Độ phức tạp của roi_hang

| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu) |
| ------------------------------------------------------------------- | ---------------------------- | ------------------ |
| Tìm node có giá trị value                                       |                              |                    |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) |                              |                    |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

(Viết 1-2 câu – xoá dòng này)
