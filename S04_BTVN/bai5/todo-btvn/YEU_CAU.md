# Yêu cầu cho lệnh `rename`

Họ tên: ...
Lớp: ...

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một việc đã có.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal theo cú pháp `node todo.js <lệnh> [tham số]`. Tệp chính là `todo.js`, hiện có các lệnh `add`, `list`, `done`; dữ liệu nằm trong `todos.json` cùng thư mục. Mỗi việc có số, tên và trạng thái, được `list` hiển thị theo mẫu `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm và không đổi cách lưu của `todos.json`. Giữ nguyên số và trạng thái của việc được đổi tên, không sửa các việc khác. Tên mới lấy từ toàn bộ tham số còn lại sau số, kể cả khi có nhiều từ và không đặt trong dấu nháy. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
Tiêu chí hoàn thành:
- Với #1 "Đặt phòng họp" đã xong và #2 "Gửi lịch demo" chưa xong, `node todo.js rename 2 Gửi lịch demo cho khách` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; `node todo.js list` cho #1 là `#1 [x] Đặt phòng họp` và #2 là `#2 [ ] Gửi lịch demo cho khách`.
- Khi số không hợp lệ, `node todo.js rename abc Tên mới` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Khi số không có trong danh sách, `node todo.js rename 99 Tên mới` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Khi thiếu tên mới, `node todo.js rename 1` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Khi tên mới rỗng, `node todo.js rename 1 ""` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Các lệnh cũ giữ nguyên kết quả: `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`; `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`; `node todo.js list` in `#1 [x] Đặt phòng họp`.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
