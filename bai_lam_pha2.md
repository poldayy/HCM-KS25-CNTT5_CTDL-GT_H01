# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Huỳnh Hồ Nhĩ Đan
- **Lớp:** CNTT5 
- **Link repository:** https://github.com/poldayy/HCM-KS25-CNTT5_CTDL-GT_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini, Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** Gemini: https://gemini.google.com/app/99f788fd6bee5324?is_sa=1&is_sa=1&android-min-version=301356232&ios-min-version=322.0&campaign_id=bkws&utm_source=sem&utm_medium=paid-media&utm_campaign=bkws&pt=9008&mt=8&ct=p-growth-sem-bkws&gclsrc=aw.ds&gad_source=1&gad_campaignid=22165684207&gbraid=0AAAAApk5BhkmC1To2akOA4vuKyYQWaTAx&gclid=Cj0KCQiAionZBhDdARIsAF_NKo2pFr9lOfYI1bt4fnk63OOxZuFdY9hfDULYFytK0lj85onHCm-i33waAkFfEALw_wcB

Claude: https://claude.ai/chat/6bbd7910-43d6-3a9d-9202-d7a9c67d12c7

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
Hàm test  | 	Kịch bản |	Kiểm tra
test_roi_khach_tiem_cuoi_hang |	Thêm 3 khách, khách cuối rời, thêm VX-444 |	Trả True, đúng thứ tự, size() == 3
test_roi_khach_tiem_dau_hang |	Thêm 2 khách, khách đầu rời |	Trả True, dequeue() ra VX-222

Kết quả python -m pytest -q test_roi_hang.py:

text
..                                                                       [100%]
2 passed in 0.01s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | Không có |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng | Đúng | Không có |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | Đúng | Không có |
| TH4. Mã tiêm chủng không có trong hàng | Đúng | Không có |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Có thể phải duyệt cả n node, khi value ở cuối hoặc không có trong hàng. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ đổi một số cố định tham chiếu và giảm _size. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Đổi sang danh sách liên kết đôi có giảm không? Không, roi_hang vẫn là O(n) vì vẫn phải duyệt tuần tự để tìm node theo giá trị. Liên kết đôi chỉ giúp lấy ngay node đứng trước, còn bước gỡ node vốn đã là O(1).
