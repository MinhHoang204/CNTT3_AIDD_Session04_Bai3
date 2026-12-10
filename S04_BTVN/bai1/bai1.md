# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: ...
Lớp: ...

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán lệnh `count` cần làm gì và kết quả cụ thể cần in ra. |
| Bối cảnh | Chưa đạt | Agent phải đoán tệp chính, nơi lưu dữ liệu, các lệnh hiện có và cách nhận biết việc đã xong. |
| Ràng buộc | Chưa đạt | Agent phải đoán được sửa tệp nào, có được cài gói hay ghi dữ liệu không, và có cần giữ nguyên các lệnh cũ không. |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán cách kiểm tra kết quả vì “chạy được” và “không lỗi” không nêu lệnh kiểm thử hay đầu ra mong đợi. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo để in số việc chưa xong theo mẫu `Còn <số> việc chưa xong.`
Bối cảnh: App Todo chạy bằng Node 22 trong terminal với cú pháp `node todo.js <lệnh> [tham số]`. Tệp chính là `todo.js`; dữ liệu nằm trong `todos.json` cùng thư mục. Các lệnh hiện có là `add`, `list`, `done`; mỗi việc có số thứ tự và trạng thái chưa xong hoặc đã xong.
Ràng buộc: Chỉ sửa `todo.js`. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không đổi cách lưu dữ liệu. Lệnh `count` chỉ đọc dữ liệu, không được ghi đè `todos.json`. Ba lệnh cũ phải chạy y như trước.
Tiêu chí hoàn thành:
- Với `todos.json` có 3 việc chưa xong, `node todo.js count` in đúng `Còn 3 việc chưa xong.`
- Khi chưa có việc nào trong `todos.json`, `node todo.js count` in đúng `Còn 0 việc chưa xong.`
- Khi mọi việc trong `todos.json` đã xong, `node todo.js count` in đúng `Còn 0 việc chưa xong.`
- Ghi lại nội dung `todos.json`, chạy `node todo.js count` với dữ liệu có việc chưa xong rồi đối chiếu; tệp phải giữ nguyên nội dung.
- Với dữ liệu mới, `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`; `node todo.js list` in `#1 [ ] Đặt phòng họp`; `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`; chạy lại `node todo.js list` in `#1 [x] Đặt phòng họp`.
```

## Tự kiểm trước khi nộp

- [ ] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Có đủ bốn nhãn, đúng thứ tự.
- [ ] Mục tiêu chỉ nói một việc.
- [ ] Ràng buộc nói rõ cái gì không được đụng tới.
- [ ] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
