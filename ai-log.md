# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc docs/incident.md, tái hiện đúng hai bước (anh Minh đặt lịch lẻ 29/03/2027, chị Hà đặt lịch lặp từ 22/03/2027 tại Phòng Sen 09:00–10:00), chạy node scripts/find-overlaps.js, rồi thử đổi thứ tự (lịch lặp trước, lịch lẻ sau) để thu hẹp chỗ nghi." | Chạy tái hiện thuận thứ tự trên `server/data.db` (`201` + `201`, `find-overlaps.js` báo 1 cặp trùng `id=4` và `id=6` ngày `2027-03-29`), chạy đảo thứ tự trên DB tạm (`201` + `409`), chỉ ra lỗi nằm ở nhánh đặt lịch lặp (`repeatWeekly = true`). | Xem kết quả JSON từng bước API và bảng đầu ra của `node scripts/find-overlaps.js`. Lưu vào `evidence/01-repro-and-find-overlaps.txt`. |
| 2 | "Giao agent: thêm test trượt trước, giải thích nguyên nhân gốc rễ, rồi mới sửa. Tách thành hai commit riêng." | Commit 1 (`8687943`): thêm test tái hiện vào `tests/booking.api.test.js` và chạy `node --test` xác nhận fail (`201 !== 409`). Nguyên nhân: `server/index.js` truyền `date` thay vì `candidateDate` vào `clashStmt.get(...)`. Commit 2 (`19e6fd2`): sửa đúng 1 dòng (`date` → `candidateDate`), chạy `node --test` xác nhận 28/28 pass. | Kiểm tra `git log` có đúng 2 commit tách biệt cho test và fix; kiểm tra `node --test` fail ở commit 1 và pass ở commit 2. Lưu vào `evidence/02-test-red.txt` và `evidence/03-test-green-and-find-overlaps.txt`. |
| 3 | "Chạy lại node scripts/find-overlaps.js sau khi sửa và viết vài dòng cho lễ tân: bản sửa có làm mất cặp trùng đã có không, nên xử lý thế nào." | Chạy lại `find-overlaps.js` vẫn báo `1 overlapping pair(s)` (`id=4` vs `id=6`), viết hướng dẫn cho lễ tân liên hệ hai nhóm và chuyển phòng/hủy buổi đơn lẻ. | Đối chiếu đầu ra `find-overlaps.js` trước và sau khi sửa (đều giữ nguyên 1 cặp trùng, không xóa dữ liệu người dùng). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở lần chạy tái hiện đầu tiên bằng PowerShell (`Invoke-WebRequest`), lệnh gặp lỗi `Win32 internal error "Access is denied" 0x5` sau khi đã kịp gửi Bước 1 (anh Minh) vào `server/data.db`, khiến lần chạy lại thứ hai bằng Node `fetch` thấy Bước 1 trả về `409` thay vì `201`.
- **Phát hiện bằng cách nào:** Đọc dòng kết quả `Step 1 (Minh single 2027-03-29) 409` thay vì `201` như mong đợi trên CSDL mới.
- **Đã xử lý và kiểm lại ra sao:** Xóa file `server/data.db` do chính lần thử tạo ra và chạy lại toàn bộ kịch bản tái hiện bằng Node `fetch` trên CSDL sạch. Kết quả đúng: Bước 1 `201`, Bước 2 `201` (4 tuần), `find-overlaps.js` báo đúng 1 cặp trùng (`firstId=4`, `secondId=6`, `roomId=1`, `2027-03-29`, `09:00-10:00`).
