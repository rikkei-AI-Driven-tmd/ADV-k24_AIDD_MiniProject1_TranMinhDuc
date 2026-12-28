# Nhật ký Mini project 1

Đề đã chọn (`library`, `expenses` hoặc `room-booking`): `library`
Bản Antigravity: Antigravity Desktop (Windows)
Mô hình agent đã dùng: Gemini Helium (High) (`gemini-helium-high`); lượt 1-2 thử nghiệm ban đầu trên Gemini Web notebook AIDD (`Neon Cao`)
Preset quyền (Settings > General > Global Permissions > Permission preset): Request Review (không đổi sang Turbo)
Hết hạn mức (nếu có, ghi từ lượt nào, phần nào tự làm): Không hết hạn mức. Ghi chú trung thực về ngôn ngữ Lượt 1: phiên hỏi đáp trực tiếp `f51eb454-27f2-42ad-9cbb-c57beb24ee17` (đã xuất tại `evidence/brainstorm-f51eb454.md`) gửi bản dịch tiếng Anh tương đương kèm `/brainstorming`; mục `### Lượt 1` dưới đây giữ nguyên văn lời giao gốc trong `starter/requirements/library.md` để khớp script `check.mjs`.

## 1. Nhật ký làm việc với agent (AI-2)

| Lượt | Bước | Mình gửi gì (tóm tắt) | Agent đáp: hỏi gì, đề xuất gì, làm gì | Quyết định chốt |
|---|---|---|---|---|
| 1 | Brainstorm | Gửi lời giao mở hỏi đáp nguyên văn cho đề `library` | Agent đọc toàn bộ repo (`AGENTS.md`, `docs/contract.md`, `src/*.js`, `scripts/try.js`, `test/contract.test.js`, `data/*.json`). Câu 1 hỏi chọn lệnh mới nào: A `find <từ khóa>`, B thêm cả `reader`, C `search <từ khóa>`? Khuyên A. | Chờ trả lời |
| 2 | Brainstorm | Chọn A: thêm lệnh `find <từ khóa>`, nối các đối số sau `find` thành một chuỗi | Agent ghi nhận `find <từ khóa>`. Câu 2 hỏi tìm ở trường nào (`name`, `author`, hay cả `code`)? Khuyên B (`name` và `author`). | Thêm duy nhất lệnh `find <từ khóa>`, nối nhiều từ bằng dấu cách |
| 3 | Brainstorm | Chọn B: chỉ tìm trên `name` và `author` | Agent ghi nhận. Câu 3 hỏi quy tắc khớp chữ hoa thường, dấu tiếng Việt và khoảng trắng? Khuyên A (không phân biệt hoa thường, bỏ dấu, đổi `đ`/`Đ` thành `d`, cắt và gộp khoảng trắng). | Chỉ tìm trong `name` và `author`, không thêm tag, không tìm theo `code` |
| 4 | Brainstorm | Chọn A: không phân biệt hoa thường, bỏ dấu tiếng Việt, đổi `đ`/`Đ` thành `d`, cắt và gộp khoảng trắng | Agent ghi nhận. Câu 4 hỏi cách in kết quả, có ẩn sách hết bản hay không? Khuyên A (hiện tất cả kể cả `còn 0/1`, theo thứ tự `books.json`, đúng định dạng `books`). | Khớp không phân biệt hoa thường và dấu tiếng Việt, cắt và gộp khoảng trắng |
| 5 | Brainstorm | Chọn A: hiện cả sách `còn 0/1`, thứ tự `books.json`, đúng định dạng `books`, không phân trang | Agent ghi nhận. Câu 5 hỏi in gì khi không tìm thấy sách khớp? Khuyên A (`Không tìm thấy sách khớp "<từ khóa>"` trên `console.log`, mã thoát 0). | Hiện cả sách hết bản, đúng định dạng `books`, không phân trang |
| 6 | Brainstorm | Chọn A: không khớp thì in `Không tìm thấy sách khớp "<từ khóa>"` qua `console.log`, mã thoát 0 | Agent ghi nhận. Câu 6 hỏi xử lý khi thiếu từ khóa hoặc chỉ gõ khoảng trắng? Khuyên A (báo `Cách dùng: node src/app.js find <từ khóa>` qua `console.error`, mã thoát 1). | Không khớp trả thông báo qua `console.log`, mã thoát 0 |
| 7 | Brainstorm | Chọn A: thiếu hoặc rỗng từ khóa thì báo `Cách dùng: node src/app.js find <từ khóa>`, mã thoát 1; đề nghị nêu các cách làm | Agent nêu 3 cách làm (A1 một tệp `src/app.js` kèm helper thuần, A2 tách nhiều module, A3 tạo file chỉ mục tìm kiếm), khuyên cách 1, trình bày lại toàn bộ thiết kế và hỏi "What is wrong or missing?" (Điều gì sai hoặc còn thiếu?). | Báo lỗi cách dùng với mã thoát 1 khi thiếu/rỗng từ khóa |
| 8 | Brainstorm | Xác nhận đúng, chọn Approach 1, yêu cầu ghi `docs/specs/library.md` với đủ tiêu chí và Ngoài phạm vi | Agent ghi `docs/specs/library.md` (22 tiêu chí, 4 mục Ngoài phạm vi, trạng thái `chờ duyệt`), không sửa tệp khác, không commit, dừng trước khi lập plan. | Chọn cách 1 (một tệp `src/app.js`), chốt spec bản nháp để tự duyệt ở Chặng 3 |
| 9 | Plan | Gửi lời giao lập plan cố định từ `docs/specs/library.md` đã duyệt | Agent lập `docs/plans/library.md` gồm 5 task nhỏ (`Task 1` đến `Task 5`), mỗi task có `Files:`, `Interfaces:`, `Run:`, `Expected:` cụ thể và dừng đọc diff, không có bước commit. | Giữ plan 5 task sau khi soát thứ tự phụ thuộc và độ phủ tiêu chí |
| 10 | Task 1 | Giao làm Task 1 trong `docs/plans/library.md` | Agent thêm `normalizeCode`, `countAvailable`, `formatBookLine`, `handleBooks` và điều phối `books` trong `src/app.js`. Chạy `node scripts/try.js books` qua mã thoát 0 và `npm test` đạt `4/18`. | Hoàn thành Task 1, không sửa `data/` |
| 11 | Task 2 | Giao làm Task 2 trong `docs/plans/library.md` | Agent thêm `nextLoanCode`, `handleBorrow` với đủ 6 kiểm lỗi theo đúng thứ tự trong `src/app.js`. Chạy 9 lệnh `borrow` và `npm test` đạt `12/18`. | Hoàn thành Task 2, không sửa `data/` |
| 12 | Task 3 | Giao làm Task 3 trong `docs/plans/library.md` | Agent thêm `handleReturn` (3 kiểm lỗi theo thứ tự, tính số ngày trễ bằng `daysBetween`) trong `src/app.js`. Chạy 4 lệnh `return` và `npm test` đạt `16/18`. | Hoàn thành Task 3, không sửa `data/` |
| 13 | Task 4 | Giao làm Task 4 trong `docs/plans/library.md` | Agent thêm `handleOverdue` (lọc `return_date === null` và `due_date < today()`, sắp theo `due_date` rồi `code`) trong `src/app.js`. Chạy 2 lệnh `overdue` và `npm test` đạt `18/18`. | Hoàn thành Task 4, không sửa `data/` |
| 14 | Task 5 | Giao làm Task 5 trong `docs/plans/library.md` | Agent thêm `normalizeText`, `handleFind`, thêm dòng `find` vào `USAGE` trong `src/app.js` và cập nhật mục `## Lệnh` của `AGENTS.md`. Chạy 8 lệnh `find` và `npm test` đạt `18/18`. | Hoàn thành Task 5, không sửa `data/` |

## 2. Duyệt spec và plan (AI-0)

| STT | Tài liệu | Chỗ | Quyết định | Lý do |
|---|---|---|---|---|
| 1 | Spec | Dòng trạng thái dưới tiêu đề | Sửa | Agent để `Người duyệt: (chờ) · Trạng thái: chờ duyệt`; đổi sang `Người duyệt: Trần Minh Đức · Trạng thái: đã duyệt` sau khi đọc từng dòng. |
| 2 | Spec | Dấu backtick trong ghi chú của tiêu chí 2, 8, 9, 11–22 | Sửa | `check.mjs` gom mọi đoạn trong backtick (ngoài lệnh) vào chuỗi phải xuất hiện trong stdout; bỏ backtick ở chữ chú thích (`PM008`, `books.json`, `console.error`...) để script không báo trượt sai. |
| 3 | Spec | Mã viết thường cho `borrow` | Sửa | `docs/contract.md` quy định mã không phân biệt hoa thường nhưng in ra viết hoa, riêng lỗi `Không có ...` in lại chữ đã cắt khoảng trắng. Thêm tiêu chí 13 (`borrow s03 bd05`) và 14 (`borrow s99 bd01`). |
| 4 | Spec | Mục `## Ngoài phạm vi` | Sửa | Thêm dòng chưa có lệnh thêm/sửa thông tin sách (chị Ngọc tự cập nhật `data/books.json`) cho khớp tin nhắn thêm của đề. |
| 5 | Spec | Tiêu chí 1–6 (4 lệnh hợp đồng) | Giữ | Đối chiếu từng dòng với `data/books.json`, `data/loans.json`, `test/contract.test.js` ngày `2026-12-18`: `PM008` hạn đúng `18/12/2026` nên chưa quá hạn, `PM003` trễ 8 ngày, `PM009` trễ 3 ngày. |
| 6 | Plan | Chia 5 task và `Interfaces:` | Giữ | Thứ tự `Task 1` (helper + `books`) -> `Task 2` (`borrow`) -> `Task 3` (`return`) -> `Task 4` (`overdue`) -> `Task 5` (`find` + `USAGE` + `AGENTS.md`) không phụ thuộc ngược, mỗi task đều sửa `src/app.js`. |
| 7 | Plan | Lệnh `Run:` / `Expected:` và không có bước commit | Giữ | Đã chạy `checkPlan` cho kết quả `task: []`, `checks: []`, `orderErrors: []`; đủ độ phủ cho cả 24 tiêu chí trong spec và không có bước `git commit` hay `npm install`. |

## 3. Kiểm từng task (AI-0)

| Task | Commit | Ai làm | Lệnh kiểm đã chạy | Kết quả | Quyết định | Ghi chú |
|---|---|---|---|---|---|---|
| Task 1 | `8cd1e74` | Agent | `node scripts/try.js books`, `npm test` | `books` in đúng 8 dòng mã thoát 0; `npm test` đạt `4/18` (`fail 14`) | Giữ | Đã đọc diff `src/app.js` (+25/-1 dòng). Qua thêm ca test 10 (`borrow: báo lỗi thì dữ liệu giữ nguyên`) vì stub `borrow` trả mã thoát 1 và giữ nguyên dữ liệu; kế hoạch ghi dự kiến `3/18`, thực tế `4/18` do ca này. |
| Task 2 | `46686df` | Agent | `node scripts/try.js borrow S03 BD05`, `borrow s03 bd05`, `borrow s99 bd01`, `borrow S99 BD01`, `borrow S01 BD09`, `borrow S05 BD04`, `borrow S03 BD03`, `borrow S02 BD05`, `borrow S01`, `npm test` | Cả 9 lệnh khớp đúng từng chữ và mã thoát (`0`/`1`); `npm test` đạt `12/18` (`fail 6`) | Giữ | Đã đọc diff `src/app.js` (+58/-2 dòng), kiểm đủ thứ tự 6 lỗi theo `docs/contract.md`, không đụng `data/`. |
| Task 3 | `1656eb3` | Agent | `node scripts/try.js return PM004`, `return PM003`, `return PM999`, `return PM001`, `npm test` | Cả 4 lệnh khớp đúng từng chữ và mã thoát (`0`/`1`); `npm test` đạt `16/18` (`fail 2`) | Giữ | Đã đọc diff `src/app.js` (+25/-1 dòng), tính `lateDays` bằng `daysBetween` của `src/dates.js`. |
| Task 4 | `ceb8a92` | Agent | `node scripts/try.js overdue`, `node scripts/try.js return PM003 + return PM009 + overdue`, `npm test` | Đúng 2 phiếu quá hạn `PM003` (8 ngày) và `PM009` (3 ngày); trả hết in `Không có phiếu quá hạn`; `npm test` đạt `18/18` (`fail 0`) | Giữ | Đã đọc diff `src/app.js` (+16 dòng), kiểm `due_date < currentToday` để không tính `PM008` hạn đúng hôm nay. |
| Task 5 | `f495ccc` | Agent | `node scripts/try.js find lap trinh`, `find du lieu`, `find do hoang`, `find "  co   so  "`, `find python`, `find S01`, `find`, `find "   "`, `npm test` | Cả 8 lệnh `find` khớp đúng spec và mã thoát (`0`/`1`); `npm test` đạt `18/18` (`fail 0`) | Giữ | Đã đọc diff `src/app.js` (+28 dòng) và `AGENTS.md` (+1 dòng). Thêm dòng `find` vào `USAGE` và `AGENTS.md`; `data/` nguyên vẹn. |

## 4. Yêu cầu đã gửi

### Lượt 1

```text
Mình muốn hỏi đáp trước khi làm, chưa viết code. Repo đã có hợp đồng 4 lệnh trong docs/contract.md (giữ nguyên, không đổi) và file quy ước AGENTS.md. Yêu cầu của chị Ngọc: "Thư viện câu lạc bộ đang ghi mượn trả bằng sổ tay, cuối tuần chị dò sổ mới biết ai giữ sách quá hạn. Em làm giúp chị chương trình mượn, trả sách theo quy định của câu lạc bộ. À, các bạn hay nhắn hỏi thư viện có sách về chủ đề này chủ đề kia không, chị toàn phải mở sổ dò từng dòng."
Hãy đọc dự án rồi hỏi mình từng câu một về phần chưa rõ, mỗi câu kèm vài phương án và phương án bạn khuyên. Dừng lại chờ mình trả lời; mình trả lời ngắn.
Khi đã đủ, nêu các cách làm kèm đề xuất để mình chọn, rồi trình bày lại thiết kế; cuối phần trình bày hỏi "Điều gì sai hoặc còn thiếu?".
Chỉ khi mình xác nhận mới ghi spec vào docs/specs/library.md. Dưới tiêu đề ghi một dòng "Người duyệt: (chờ) · Trạng thái: chờ duyệt". Ba mục: User story ("Là ..., mình muốn ..., để ..."); Tiêu chí chấp nhận (đánh số; mỗi tiêu chí ghi lệnh node scripts/try.js trong dấu backtick → kết quả in ra đúng từng chữ trong dấu backtick → mã thoát; có cả trường hợp lỗi); Ngoài phạm vi.
Không sửa tệp nào khác, không commit. Ghi spec xong thì dừng, chưa lập plan.
```

### Lượt 2

```text
Option A: add `find <từ khóa>` only. Join all arguments after `find` into one query string so users do not need quotes.
```

### Lượt 3

```text
Option B: search both `name` and `author`. Do not add a separate tag field or search by code.
```

### Lượt 4

```text
Option A: case-insensitive and Vietnamese diacritic-insensitive (map đ/Đ to d), trim outer spaces, and collapse repeated spaces.
```

### Lượt 5

```text
Option A: show all matching books including `còn 0/1`, in `books.json` order, using the exact `books` line format. No pagination.
```

### Lượt 6

```text
Option A: print `Không tìm thấy sách khớp "<từ khóa>"` on `console.log` with exit code 0, echoing the trimmed and collapsed query as typed.
```

### Lượt 7

```text
Option A: print `Cách dùng: node src/app.js find <từ khóa>` on `console.error`, exit code 1. That covers all unclear points; please propose approaches and summarize the design.
```

### Lượt 8

```text
Looks right, nothing missing. Pick Approach 1. Write docs/specs/library.md now: User story, 12+ numbered criteria (4 contract commands, 3+ find cases, 4+ error cases exit 1, each with node scripts/try.js command, exact output in backticks, exit code), and 2+ Ngoài phạm vi bullets. Stop after writing.
```

### Lượt 9

```text
Lập plan cho spec đã duyệt docs/specs/library.md (mình đã sửa trực tiếp trong tệp và đã commit). Đọc lại spec, docs/contract.md và AGENTS.md rồi lưu plan vào docs/plans/library.md.
Đầu plan ghi một dòng **Spec:** `docs/specs/library.md`. Chia thành các task nhỏ, mỗi task có tiêu đề "### Task N: tên", mục **Files:** (Create hoặc Modify từng tệp), mục **Interfaces:** (Consumes chỉ nhắc task đứng trước; Produces), rồi các bước. Task nào cũng có dòng Run: với lệnh trong dấu backtick và dòng Expected: với kết quả cụ thể; không viết "chạy ổn", "đảm bảo...". Mỗi tiêu chí của spec phải có lệnh kiểm ở một task nào đó. Bước cuối của mỗi task là dừng để mình đọc diff, không có bước commit.
Không viết mã, không sửa tệp nào khác, không commit. Viết plan xong thì dừng, chưa làm theo plan.
```

### Lượt 10

```text
Làm Task 1 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 11

```text
Làm Task 2 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 12

```text
Làm Task 3 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 13

```text
Làm Task 4 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 14

```text
Làm Task 5 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```
