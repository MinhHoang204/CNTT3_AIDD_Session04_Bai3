# Lời giao cho từng bước

Họ tên: ...
Lớp: ...

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Mở rộng lệnh `add` để tùy chọn nhận `--han <YYYY-MM-DD>`, lưu hạn của việc và xác thực ngày.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal; tệp chính là `todo.js`, dữ liệu trong `todos.json`, các lệnh hiện có là `add`, `list`, `done`. Đây là bước đầu trên bản app cũ, chưa có hỗ trợ hạn. Tên việc có thể gồm nhiều từ không cần dấu nháy.
Ràng buộc: Chỉ sửa `todo.js`, không cài gói npm và không đổi cấu trúc dữ liệu cũ ngoài việc thêm trường `due` cho việc có hạn. `--han <ngày>` ở cuối lệnh; nếu không có `--han`, `add` phải giữ nguyên hành vi và việc không có trường `due`. Trong bước này chưa đổi cách `list` hiển thị và chưa thêm lệnh `due`. Lỗi ngày sai định dạng, ngày không có thật hoặc thiếu giá trị sau `--han` phải in một dòng, thoát mã 1 và giữ nguyên dữ liệu.
Tiêu chí hoàn thành:
- Khi `node kiem_tra.js 1` chạy trong thư mục dự án, cả nhóm lệnh cũ và nhóm `add` có hạn đều đạt 10/10; đối chiếu trực tiếp `node todo.js add Đặt phòng họp --han 2026-12-20` thấy `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)`.
- Sau `node todo.js add Gửi lịch demo --han 2026-12-21`, `todos.json` lưu tên `Gửi lịch demo` và trường `due` là `2026-12-21`.
- Với `node todo.js add A --han 20-12-2026` và `node todo.js add A --han 2026-02-30`, mỗi lệnh in một dòng lý do, thoát mã 1 và không đổi `todos.json`.
- Với `node todo.js add A --han`, lệnh in một dòng lý do, thoát mã 1 và không đổi `todos.json`.
- `node todo.js add A` vẫn in `Đã thêm #1: A` và việc vừa tạo không có trường `due`.
```

## Bước 2

```text
Mục tiêu: Cập nhật lệnh `list` để hiện hạn của việc có trường `due`, đồng thời giữ đúng cách hiển thị việc không có hạn.
Bối cảnh: Bước 1 đã hoàn tất: `add` nhận `--han <YYYY-MM-DD>`, kiểm tra định dạng và ngày có thật, lưu ngày trong trường `due`; không có `--han` thì lệnh cũ vẫn chạy và không thêm trường này. App vẫn có các lệnh `add`, `list`, `done`, dữ liệu ở `todos.json` cùng thư mục với `todo.js`.
Ràng buộc: Chỉ sửa `todo.js`, không cài gói npm và không đổi cách lưu hiện có. Giữ nguyên xử lý `add` có/không có hạn ở bước 1. `list` chỉ thêm phần `(hạn <ngày>)` cho việc có `due`; việc không có `due`, kể cả dữ liệu cũ, phải hiển thị như trước. Không thêm lệnh `due` trong bước này.
Tiêu chí hoàn thành:
- Khi `node kiem_tra.js 2` chạy trong thư mục dự án, các nhóm từ lệnh cũ đến `list` hiện hạn đều đạt 14/14; kiểm trực tiếp `node todo.js list` với #1 có hạn `2026-12-20` và #2 không hạn thấy `#1 [ ] A (hạn 2026-12-20)` rồi `#2 [ ] B`.
- Với #1 "A" có hạn `2026-12-20`, `node todo.js done 1` vẫn đánh dấu xong và `node todo.js list` in `#1 [x] A (hạn 2026-12-20)`.
- Khi dùng dữ liệu cũ từ `mau_du_lieu/todos_cu.json`, `node todo.js list` in đúng `#1 [ ] Đặt phòng họp`, `#2 [x] Gửi lịch demo` và `#3 [ ] Soát lại báo cáo tuần`, không bị sập.
- Với một việc được thêm bằng `node todo.js add B`, `node todo.js list` vẫn in `#<số> [ ] B` không kèm `(hạn ...)`.
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<ngày>]` để liệt kê các việc chưa xong đến hạn hoặc quá hạn theo ngày yêu cầu.
Bối cảnh: Bước 1 đã thêm `add --han <YYYY-MM-DD>` với kiểm tra ngày và lưu trường `due`; bước 2 đã cập nhật `list` để hiện hạn, giữ nguyên cách hiển thị việc không hạn và đọc được dữ liệu cũ. Các lệnh `add`, `list`, `done` vẫn hoạt động; app chạy bằng Node 22, dữ liệu ở `todos.json` cùng thư mục với `todo.js`.
Ràng buộc: Chỉ sửa `todo.js`, không cài gói npm và không đổi cách lưu dữ liệu. `due` chỉ đọc, không ghi `todos.json`; chỉ liệt kê việc chưa xong có hạn nhỏ hơn hoặc bằng ngày lọc, sắp hạn tăng dần rồi số tăng dần. Nếu không truyền ngày thì dùng ngày hôm nay của máy. Ngày sai định dạng hoặc không có thật phải cho một dòng lý do và mã thoát 1; không có việc phù hợp phải in đúng thông báo và thoát mã 0. Giữ nguyên hành vi của các lệnh đã có.
Tiêu chí hoàn thành:
- Khi `node kiem_tra.js 3` chạy trong thư mục dự án, cả bốn nhóm kiểm tra đạt 20/20; kiểm trực tiếp `node todo.js due 2026-12-20` với dữ liệu nhóm mẫu thấy việc hạn `2026-12-18` trước việc hạn `2026-12-20`, việc cùng hạn xếp theo số, và việc quá hạn có `, quá hạn`.
- Với dữ liệu chỉ có việc hạn `2026-12-30`, `node todo.js due 2026-12-01` in `Không có việc đến hạn.` và thoát mã 0.
- Với một việc có hạn đúng hôm nay và một việc có hạn ngày mai, `node todo.js due` chỉ in việc đến hạn hôm nay, theo đúng mẫu dòng của hợp đồng.
- Với `node todo.js due 2026-13-40` và `node todo.js due abc`, mỗi lệnh in một dòng lý do và thoát mã 1.
- Ghi lại `todos.json`, chạy `node todo.js due 2026-12-31`, rồi so sánh tệp; nội dung dữ liệu phải không đổi.
- Với dữ liệu cũ không có `due`, `node todo.js list` vẫn in danh sách như trước và `node todo.js due 2026-12-31` không làm app bị sập.
```
