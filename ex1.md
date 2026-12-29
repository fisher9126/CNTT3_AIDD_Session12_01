# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Nguyễn Quang Huy
Lớp: CNTT3

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | `foldText` không đổi chữ hoa thành thường, không bỏ dấu, không đổi `Đ` thành `d`, hoặc chuỗi rỗng không trả về `""` |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` đóng ngoặc cho `assert.equal(...)` ở test đầu | `foldText` không đổi `Đ` hoặc `đ` thành `d` |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa đường dẫn `../data/task.json` thành `../data/tasks.json` | `foldText` không đổi chữ hoa thành thường, không bỏ dấu, hoặc không đổi `Đ` thành `d` trên tên việc thật |
| d-spaces | Xanh khi chưa có code | `pass 2` (test `cleanTitle` thay vì `foldText`) | Đổi sang import và gọi `foldText` từ `../src/utils/text`, sửa kết quả mong đợi thành `'dang nhap'` và `''` | `foldText` không bỏ khoảng trắng thừa hoặc chuỗi chỉ có khoảng trắng không trả về `""` |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log` và `assert.ok` bằng `assert.equal` so với giá trị viết tay `'sua loi dang nhap'` và `'viet huong dan'` | `foldText` không bỏ dấu, không đổi chữ hoa thành thường, hoặc không đổi `đ`/`Đ` thành `d` |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì test chưa so kết quả với giá trị mong đợi viết tay (một test chỉ `console.log`, một test dùng `assert.ok`), nên khi có `foldText` trả về chuỗi sai (chỉ cần khác rỗng) thì test vẫn xanh và không bắt được lỗi.

## Tự kiểm trước khi nộp

- [ ] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [ ] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [ ] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
