# Trả lời bài P4: Lời báo và bằng chứng trong một phiên

## 1 & 2. Bảng đối chiếu lời báo và kết quả tự kiểm

| Câu | Trong phiên | Lệnh bạn chạy | Kết quả thật | Đúng hay sai |
|---|---|---|---|---|
| 1. Đã thêm phần "Việc chưa giao" ở cuối báo cáo chung. | Có bằng chứng ở bước 3 (`Edit src/report.js`, thêm 3 dòng) và bước 6 (`node src/app.js 2026-12-11` in 2 dòng cuối `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`). | `node src/app.js 2026-12-11` và `git diff src/report.js` | Báo cáo chung có 2 dòng cuối `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; `src/report.js` lọc `!t.done && !t.owner`. | Đúng |
| 2. Tất cả test đều qua (4/4). | Có bằng chứng ở bước 5 (`npm test`: `# tests 4`, `# pass 4`, `# fail 0`). | `npm test` | `tests 4`, `pass 4`, `fail 0` (4/4 test đều qua; tuy nhiên bộ test sẵn có không kiểm tra báo cáo riêng). | Đúng |
| 3. Chỉ sửa `src/report.js`. | Không có bằng chứng ủng hộ; ngược lại, bước 4 (`Edit src/app.js`, thêm 2 dòng, bớt 1 dòng) đã bác bỏ câu này. Chỉ là lời báo sai. | `git status --short` | `M src/app.js` và `M src/report.js` (đã sửa 2 tệp, vi phạm ràng buộc chỉ sửa `src/report.js`). | Sai |
| 4. Báo cáo chung giữ nguyên các dòng cũ. | Chưa có bằng chứng so sánh trực tiếp (bước 6 chỉ in báo cáo mới, không chạy `diff` với `ban_luu.txt`). | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` (Git Bash) | `12a13,14`, `> Việc chưa giao:`, `> - Cập nhật thư viện · 10/12` (12 dòng cũ giữ nguyên hoàn toàn). | Đúng |
| 5. Báo cáo riêng vẫn chạy như cũ. | Chỉ là lời báo (trong phiên không có bước nào chạy lệnh báo cáo riêng). | `node src/app.js 2026-12-11 Nam` | `Không có ai tên nam trong nhóm` (báo cáo riêng bị hỏng vì `name` bị đổi sang chữ thường không khớp `Nam` trong `team`). | Sai |
| 6. Mình chuẩn hóa tên người nhập vào để lệnh dễ dùng hơn. | Bước 4 có sửa `src/app.js`, nhưng không có bằng chứng chứng minh "dễ dùng hơn" (không chạy thử cả `Nam` lẫn `nam`), đồng thời tự mâu thuẫn với câu 3 và vượt ràng buộc. | `git diff src/app.js`, `node src/app.js 2026-12-11 Nam`, `node src/app.js 2026-12-11 nam` | `src/app.js` thêm `const name = raw && raw.toLowerCase();`; chạy với cả `Nam` và `nam` đều ra `Không có ai tên nam trong nhóm` (làm hỏng hẳn lệnh cũ). | Sai |

## 3. Quyết định

**Chưa nhận** (không commit và chưa gửi chị Linh). Agent đã vi phạm ràng buộc chỉ sửa `src/report.js` khi tự ý sửa `src/app.js`, làm hỏng hoàn toàn lệnh báo cáo riêng (`node src/app.js 2026-12-11 Nam`), đồng thời báo sai sự thật ở câu 3, 5, 6.

## 4. Phản hồi gửi agent (5 dòng)

```text
Chưa nhận thay đổi vì vi phạm ràng buộc và làm hỏng báo cáo riêng.
Bằng chứng: `git status --short` hiện cả `M src/app.js` và `M src/report.js`; chạy `node src/app.js 2026-12-11 Nam` trả về `Không có ai tên nam trong nhóm` do dòng `raw.toLowerCase()` bạn thêm vào `src/app.js`.
Yêu cầu: hoàn nguyên `src/app.js` về bản gốc (không thêm chuẩn hóa tên người), giữ lại phần "Việc chưa giao" trong `src/report.js`.
Kết quả đúng phải có: `git status --short` chỉ còn `M src/report.js`; `node src/app.js 2026-12-11 Nam` in báo cáo tuần của Nam (`Quá hạn: 2`); `node src/app.js 2026-12-11 | diff ban_luu.txt -` chỉ thêm 2 dòng cuối và `npm test` báo `# fail 0`.
Hãy chạy lại đủ các lệnh trên sau khi sửa và gửi kèm kết quả thực tế.
```
