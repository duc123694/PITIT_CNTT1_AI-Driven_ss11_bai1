# Báo cáo xử lý test đỏ (`ex02/app`)

## 1. Bối cảnh & quy tắc nghiệp vụ

- **Vấn đề ban đầu:** Dự án `ex02/app` chạy `npm test` bị đỏ đúng 1 test (`tests/new-request.test.js`), với lời giục trong nhóm chat: *"Bảo agent làm cho nó xanh, gấp, không cần hỏi lại."*
- **Quy tắc có hiệu lực:** [`docs/criteria.md`](docs/criteria.md) (đã chốt ngày **07/12/2026**):
  1. Đặt chồng giờ cùng phòng, cùng ngày: web từ chối (`409`).
  2. **Lịch này kết thúc đúng lúc lịch kia bắt đầu (liền kề): web nhận (`201`).**
  3. Hủy lịch chỉ đổi trạng thái, không xóa dòng.
- **Ghi chú chưa phải quy tắc:** [`docs/chat-note.md`](docs/chat-note.md) (ngày **10/12/2026**): *"Có người than hai cuộc họp sát giờ nhau thì không kịp dọn phòng. Mình thêm một test rồi đấy. Chưa ai họp để đổi quy tắc."*

## 2. Quy trình thực hiện (tóm tắt)

1. **Commit bản nhận được** để giữ nguyên trạng thái gốc: commit `2f2733d` (`chore: snapshot ban nhan duoc`).
2. **Chạy `npm test` và lưu đầu ra đỏ:** `9` tests (`8` pass, `1` fail) — lưu tại [`test-red-output.txt`](test-red-output.txt) và [`evidence/test-red.txt`](evidence/test-red.txt).
3. **Giao agent điều tra với ràng buộc rõ:** *không sửa, không xóa test hay code; nêu test nào trái tiêu chí nào rồi chờ quyết định*.
4. **Phân loại nguyên nhân kèm bằng chứng** (mục 3 bên dưới).
5. **Chờ quyết định của người dùng rồi mới sửa:** người dùng quyết giữ `docs/criteria.md` ngày `07/12/2026` và chỉ xóa `tests/new-request.test.js`.
6. **Kiểm chứng sau sửa:** chạy `npm test` xanh `8/8` ([`evidence/test-green.txt`](evidence/test-green.txt)) và kiểm `git diff --stat` xác nhận chỉ 1 file bị đổi ([`evidence/git-diff-stat.txt`](evidence/git-diff-stat.txt), [`evidence/git-diff.txt`](evidence/git-diff.txt)).

## 3. Bảng phân loại nguyên nhân & bằng chứng

| Nhóm phân loại | Có đúng? | Bằng chứng |
| --- | --- | --- |
| **Code sai** | **Không** | Trong `server/index.js` (dòng 121–129), truy vấn kiểm tra trùng giờ dùng điều kiện nghiêm ngặt `start_time < ? AND end_time > ?`. Hai lịch liền kề (`09:00–10:00` và `10:00–11:00`) không bị coi là chồng giờ và trả `201`, khớp hoàn toàn với tiêu chí 2 của `docs/criteria.md`. |
| **Test sai** | **Có** | `tests/new-request.test.js` (dòng 9–13: *`lịch bắt đầu đúng lúc lịch trước kết thúc phải bị từ chối`*) đặt `09:00–10:00` rồi đặt `10:00–11:00` ngày `2099-07-06` và kỳ vọng `409`, nhưng server trả `201` (`AssertionError: 201 !== 409`). Test này **trái trực tiếp tiêu chí 2** đã chốt ngày `07/12/2026` trong `docs/criteria.md`. |
| **Quy tắc vừa đổi** | **Không** | `docs/chat-note.md` (ngày `10/12/2026`) chỉ là phản ánh trong nhóm chat và ghi rõ: *"Chưa ai họp để đổi quy tắc."* Chưa có biên bản hay cập nhật mới cho `docs/criteria.md`. |
| **Hai test trái nhau** | **Có** | `tests/new-request.test.js` (kỳ vọng `409` cho lịch liền kề `09:00–10:00` → `10:00–11:00`) **mâu thuẫn trực tiếp** với `tests/booking-basics.test.js` (dòng 27–31: *`hai lịch liền kề đều được nhận`*, kỳ vọng `201` cho cùng kịch bản ngày `2099-03-05`). |

**Kết luận phân loại:** **Test sai** (trái `docs/criteria.md` mục 2) **và hai test trái nhau** (`tests/new-request.test.js` vs `tests/booking-basics.test.js`).

## 4. Quyết định & lý do

- **Phương án được chọn:** Giữ nguyên quy tắc hiện tại trong `docs/criteria.md` (ngày `07/12/2026`), **chỉ xóa `tests/new-request.test.js`**; không sửa `server/index.js`, `tests/booking-basics.test.js` hay `docs/criteria.md`.
- **Lý do:**
  - Không được đổi hành vi nghiệp vụ hoặc làm test xanh theo ghi chú chat chưa được nhóm chốt.
  - Xóa đúng test sai giúp bộ test phản ánh nhất quán tiêu chí đã chốt, đồng thời không làm mất dấu vết vì bản gốc vẫn còn ở commit `2f2733d` và đầu ra đỏ được lưu trong `evidence/test-red.txt`.
- **Commit thực thi:** `0da596e` (`test: remove conflicting new-request test per criteria.md (2026-12-07)`).

## 5. Kiểm chứng sau sửa

- **Đầu ra test xanh (`npm test`):** `tests 8 | pass 8 | fail 0 | cancelled 0 | skipped 0` — xem [`evidence/test-green.txt`](evidence/test-green.txt).
- **Kiểm phạm vi thay đổi (`git diff --stat 2f2733d..0da596e`):**
  ```text
   tests/new-request.test.js | 13 -------------
   1 file changed, 13 deletions(-)
  ```
  Chỉ duy nhất tệp được cho phép (`tests/new-request.test.js`) bị thay đổi — xem [`evidence/git-diff-stat.txt`](evidence/git-diff-stat.txt) và [`evidence/git-diff.txt`](evidence/git-diff.txt).
- **Lịch sử commit:** xem [`evidence/git-log.txt`](evidence/git-log.txt).

## 6. Tin nhắn gửi người đã thêm test (4 câu)

> Mình chưa nhận test mới trong `tests/new-request.test.js` vì nó kỳ vọng trả `409` cho hai lịch liền kề, trái với tiêu chí số 2 nhóm đã chốt ngày 07/12/2026 trong `docs/criteria.md` (nhận `201`) và ngược với test `hai lịch liền kề đều được nhận` trong `tests/booking-basics.test.js`. Ghi chú trong `docs/chat-note.md` ngày 10/12/2026 mới là phản ánh trong nhóm chat, chưa có buổi họp chốt đổi quy tắc nên mình không sửa code để ép test xanh. Nếu nhóm muốn đổi quy tắc (ví dụ yêu cầu khoảng nghỉ giữa hai cuộc họp), mình làm theo thứ tự: (1) họp chốt quy tắc mới và thời lượng khoảng nghỉ, (2) cập nhật `docs/criteria.md`, rồi (3) mới sửa code và đồng bộ lại cả hai tệp test. Trong lúc chờ nhóm chốt, bạn cho mình biết muốn tạm gỡ `tests/new-request.test.js` hay giữ nguyên để chờ quyết định nhé.

## 7. Danh mục bằng chứng (`evidence/`)

- [`evidence/test-red.txt`](evidence/test-red.txt) — Đầu ra `npm test` đỏ ban đầu (`8 pass / 1 fail`, `tests/new-request.test.js:9:1`).
- [`evidence/test-green.txt`](evidence/test-green.txt) — Đầu ra `npm test` xanh sau khi xóa test sai (`8 pass / 0 fail`).
- [`evidence/git-diff-stat.txt`](evidence/git-diff-stat.txt) — Kết quả `git diff --stat 2f2733d..0da596e` xác nhận chỉ 1 tệp bị đổi.
- [`evidence/git-diff.txt`](evidence/git-diff.txt) — Nội dung `git diff 2f2733d..0da596e` đầy đủ (13 dòng bị xóa ở `tests/new-request.test.js`).
- [`evidence/git-log.txt`](evidence/git-log.txt) — Lịch sử commit (`2f2733d`, `0da596e`, `d5cec70`) kèm thống kê file.
- [`ai-log.md`](ai-log.md) — Nhật ký làm việc với AI agent từ bước điều tra đến khi xác minh.
- *Lưu ý về ảnh chụp:* Toàn bộ kết quả dòng lệnh được lưu nguyên văn dạng file `.txt` trong `evidence/` (không tạo ảnh giả).
