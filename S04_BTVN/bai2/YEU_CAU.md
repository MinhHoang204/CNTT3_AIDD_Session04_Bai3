# Yêu cầu cho lệnh `undone`

Họ tên: ...
Lớp: ...

Trong thư mục này còn có: `todo.js` (app hiện tại, chạy thử để biết app in ra gì), `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác) và `kiem_khung.js` (công cụ kiểm hình thức khung).

Chạy thử (không bắt buộc): `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list`, và thử `node todo.js done abc` để xem một thông báo lỗi trông thế nào.

Nhiệm vụ: viết khung bốn phần cho lệnh mới `undone <số>`, dựa trên `HOP_DONG.md` (hợp đồng app Todo hiện tại) và mục "Việc cần làm" bên dưới. Chỉ viết, chưa giao cho agent (việc giao là Bài 3).

## Việc cần làm (đề bài)

Thêm lệnh `undone <số>`: mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

- Làm được: in `Đã mở lại #<số>: <tên việc>`, việc đó trở lại `[ ]` khi `list`.
- Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên.
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: thiếu số, số không hợp lệ (ví dụ `abc`), số không có trong danh sách, việc đó chưa xong.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành từ 4 đến 6 gạch, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi (nhớ có cả trường hợp lỗi và lệnh cũ).

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại việc đã xong thành việc chưa xong.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal theo cú pháp `node todo.js <lệnh> [tham số]`. Tệp chính là `todo.js`, hiện có các lệnh `add`, `list`, `done`; dữ liệu nằm trong `todos.json` cùng thư mục. Mỗi việc có số thứ tự, tên và trạng thái, hiển thị bằng `list` dưới dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`. Khi lệnh không làm được, app in một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay đổi cách lưu của `todos.json`. Chỉ đổi trạng thái việc được chỉ định; các việc khác giữ nguyên. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
Tiêu chí hoàn thành:
- Với #1 "Đặt phòng họp" đã xong và #2 "Gửi lịch demo" chưa xong, `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp`; sau đó `node todo.js list` cho #1 là `#1 [ ] Đặt phòng họp` và #2 vẫn là `#2 [ ] Gửi lịch demo`.
- Khi thiếu số, `node todo.js undone` in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Khi số không hợp lệ, `node todo.js undone abc` in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Khi số không có trong danh sách, `node todo.js undone 99` in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Khi việc được chỉ định chưa xong, `node todo.js undone 1` in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Các lệnh cũ vẫn cho kết quả như trước: `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`; `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`; `node todo.js list` in `#1 [x] Đặt phòng họp`.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 4 6`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Đủ bốn trường hợp lỗi và cả lệnh cũ.
