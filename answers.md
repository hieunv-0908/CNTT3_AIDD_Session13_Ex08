# Kết quả bài tập — [Nâng cao] Hai nhóm cùng đến một phòng (ex08)

## 1. Tái hiện lỗi theo lời kể và rà dữ liệu trùng

Thực hiện đúng hai bước trong [docs/incident.md](docs/incident.md) trên Phòng Sen (`roomId = 1`), khung giờ `09:00–10:00`:

| Bước | Người đặt | Loại lịch | Ngày / Chuỗi | Kết quả HTTP | Phản hồi API |
|---|---|---|---|---|---|
| 1 | Anh Minh | Lịch lẻ | `29/03/2027` (`2027-03-29`) | `201` | `{"ok":true}` |
| 2 | Chị Hà | Lịch lặp hằng tuần (4 tuần) | Từ `22/03/2027` (`22/03`, `29/03`, `05/04`, `12/04`) | `201` | `{"ok":true,"createdCount":4,"dates":["2027-03-22","2027-03-29","2027-04-05","2027-04-12"]}` (không hỏi xác nhận) |

Chạy `node scripts/find-overlaps.js` trên `server/data.db`:

| firstId | secondId | roomId | date | firstSlot | secondSlot |
|---|---|---|---|---|---|
| 4 | 6 | 1 | `2027-03-29` | `09:00-10:00` | `09:00-10:00` |

Kết luận: có `1 overlapping pair(s)` — đúng như lời kể của lễ tân (hai nhóm đều có lịch đã đặt ngày `29/03/2027` lúc `09:00–10:00` tại Phòng Sen).

## 2. Thử đổi thứ tự (đặt lịch lặp trước, lịch lẻ sau)

Thực hiện trên CSDL tạm tách biệt (`DB_PATH` tạm) để không làm bẩn dữ liệu tái hiện ban đầu:

| Thứ tự thử | Bước 1 | Bước 2 | Có trùng giờ? | Kết luận thu hẹp chỗ nghi |
|---|---|---|---|---|
| Thuận (như lời kể) | Lịch lẻ `29/03` → `201` | Lịch lặp từ `22/03` (4 tuần) → `201` (không hỏi) | Có (`id=4` và `id=6`) | Nhánh lịch lặp không phát hiện được trùng ở tuần sau (`29/03`). |
| Đảo ngược | Lịch lặp từ `22/03` (4 tuần) → `201` | Lịch lẻ `29/03` → `409` (`"Phòng đã có người đặt trong giờ này"`) | Không | Nhánh lịch lẻ kiểm tra trùng đúng; lỗi nằm trong nhánh lịch lặp hằng tuần (`repeatWeekly = true`). |

## 3. Nguyên nhân gốc rễ và quy trình sửa (2 commit)

- **Nguyên nhân:** Tại `server/index.js` (trong `POST /api/bookings`, nhánh `repeatWeekly = true`), vòng lặp kiểm tra từng tuần `for (const candidateDate of candidateDates)` lại truyền nhầm `date` (ngày bắt đầu chuỗi, ví dụ `2027-03-22`) thay vì `candidateDate` vào câu truy vấn `clashStmt.get(roomId, date, endTime, startTime)`.
  - Vì ngày `2027-03-22` còn trống, `clashStmt.get(...)` trả về `undefined` ở cả 4 vòng lặp nên API không phát hiện xung đột ngày `2027-03-29` và lưu đè luôn.
- **Hai commit thực hiện:**
  1. `8687943` — `test: add failing test for recurring booking overlap check`: thêm test tái hiện trong `tests/booking.api.test.js` (lịch lẻ `2027-03-29` rồi lịch lặp 4 tuần từ `2027-03-22`), xác nhận test **trượt** (`201 !== 409`).
  2. `19e6fd2` — `fix: check candidateDate for conflicts in recurring bookings`: đổi `date` → `candidateDate` trong `clashStmt.get(...)`, xác nhận toàn bộ **28/28 test xanh**.

## 4. Chạy lại `find-overlaps.js` sau khi sửa

```text
firstId: 4, secondId: 6, roomId: 1, date: '2027-03-29', firstSlot: '09:00-10:00', secondSlot: '09:00-10:00'
1 overlapping pair(s)
```

## 5. Vài dòng gửi lễ tân

Bản sửa đã chặn được lỗi từ bây giờ (khi đặt lịch lặp trùng một số tuần, hệ thống sẽ báo ngày trùng và hỏi trước khi đặt các tuần còn lại), **nhưng bản sửa không làm mất các cặp lịch trùng đã lỡ lưu trước đó** — đúng theo quy tắc không tự ý xóa lịch của người dùng.

Hiện trong dữ liệu vẫn còn **1 cặp trùng** tại **Phòng Sen (`roomId = 1`), ngày `29/03/2027`, khung giờ `09:00–10:00`** giữa hai lịch `id = 4` (anh Minh) và `id = 6` (chị Hà).

**Đề xuất xử lý:**
1. Lễ tân liên hệ trực tiếp anh Minh và chị Hà để thống nhất ai giữ Phòng Sen lúc `09:00–10:00` ngày `29/03/2027`.
2. Người còn lại có thể chuyển sang **Phòng Trúc** hoặc **Phòng Mai** (hoặc đổi sang khung giờ khác), sau đó hủy đúng buổi ngày `29/03/2027` (chỉ hủy đơn lẻ, không hủy cả chuỗi lặp của chị Hà nếu chị vẫn họp các tuần khác).
3. Sau khi xử lý xong, chạy lại `node scripts/find-overlaps.js` để xác nhận kết quả về `0 overlapping pair(s)`.
