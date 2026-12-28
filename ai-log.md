# Nhật ký làm việc với AI Agent (`ai-log.md`)

- **Ngày thực hiện:** 2026-12-28
- **Dự án:** `ex02/app` (`meeting-room-booking`)
- **Repository:** https://github.com/duc123694/PITIT_CNTT1_AI-Driven_ss11_bai1

---

## Phiên 1 — Snapshot bản nhận được & điều tra nguyên nhân (chỉ đọc)

- **Yêu cầu / ràng buộc giao cho agent:**
  - Commit bản nhận được, chạy `npm test`, lưu đầu ra đỏ.
  - Tìm nguyên nhân với ràng buộc: **không sửa, không xóa test hay code**, nêu rõ test nào trái tiêu chí nào rồi **chờ quyết định**.
  - Phân loại: `code sai`, `test sai`, `quy tắc vừa đổi`, hay `hai test trái nhau`, kèm bằng chứng.
  - Soạn tin nhắn 3–5 câu gửi người đã thêm test.
- **Thao tác của agent:**
  - Đọc `AGENTS.md`, `package.json`, `docs/criteria.md`, `docs/chat-note.md`, `docs/specs/weekly-booking.md`, `tests/booking-basics.test.js`, `tests/new-request.test.js`, `server/index.js`, `server/db.js`.
  - Khởi tạo git trong `ex02/app` (không chạm `.git` ở thư mục cha) và tạo snapshot gốc: commit `2f2733d` (`chore: snapshot ban nhan duoc`, 22 files).
  - Chạy `npm test` → `9` tests (`8` pass, `1` fail ở `tests/new-request.test.js:9:1`, `201 !== 409`). Lưu nguyên văn vào `test-red-output.txt` (sau này sao lưu thêm tại `evidence/test-red.txt`).
  - **Không sửa/xóa bất kỳ file code hay test nào.**
- **Kết luận agent báo cáo & chờ duyệt:**
  - Phân loại: **Test sai** (trái tiêu chí số 2 trong `docs/criteria.md`: lịch liền kề nhận `201`) **và hai test trái nhau** (`tests/new-request.test.js` kỳ vọng `409` trái với `tests/booking-basics.test.js` kỳ vọng `201`).
  - `docs/chat-note.md` ghi rõ *"Chưa ai họp để đổi quy tắc"* nên không được coi là quy tắc mới.
  - Đưa 3 phương án và dừng chờ người dùng quyết.

## Phiên 2 — Quyết định của người dùng & thực thi đúng phạm vi

- **Quyết định của người dùng:**
  > *"Giữ quy tắc hiện tại (criteria.md ngày 07/12/2026): chỉ xóa (hoặc tách/bỏ qua) tests/new-request.test.js, giữ nguyên server/index.js và tests/booking-basics.test.js."*
- **Thao tác của agent:**
  - Xóa duy nhất `tests/new-request.test.js`.
  - Giữ nguyên `server/index.js`, `tests/booking-basics.test.js`, `docs/criteria.md`.
  - Chạy `npm test` → `8 pass / 0 fail`.
  - Kiểm `git status --short` và `git diff --stat`:
    - `D tests/new-request.test.js`
    - `1 file changed, 13 deletions(-)`
- **Xác nhận commit của người dùng:** *"có"*
  - Tạo commit `0da596e`: `test: remove conflicting new-request test per criteria.md (2026-12-07)`.

## Phiên 3 — Đẩy lên GitHub

- Gắn remote `origin` (`https://github.com/duc123694/PITIT_CNTT1_AI-Driven_ss11_bai1.git`), đổi nhánh `main`, push `main` lên GitHub.
- Bổ sung `test-red-output.txt` vào repo trong commit `d5cec70` (`docs: add initial red npm test output`) và push lên `origin/main`.

## Phiên 4 — Bổ sung tài liệu & bằng chứng theo góp ý chấm bài

- **Phản hồi chấm bài:** Thiếu `ai-log.md`, `answers.md` và thư mục `evidence/` (đầu ra test xanh, diff, log, giải thích, tin nhắn gửi người viết test).
- **Thao tác của agent:**
  - Tạo `evidence/` với các đầu ra lệnh thật:
    - `evidence/test-red.txt`
    - `evidence/test-green.txt`
    - `evidence/git-diff-stat.txt`
    - `evidence/git-diff.txt`
    - `evidence/git-log.txt`
  - Viết `answers.md` (bảng phân loại + bằng chứng, quyết định, kiểm chứng, tin nhắn 4 câu gửi người thêm test).
  - Viết `ai-log.md` (nhật ký đầy đủ này).
  - Commit và push lên `origin/main`.
