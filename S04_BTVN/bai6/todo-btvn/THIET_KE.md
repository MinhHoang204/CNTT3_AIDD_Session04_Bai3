# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: ...
Lớp: ...

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Thêm khả năng đặt hạn cho việc Todo: nhận và lưu ngày hạn khi thêm việc, hiển thị hạn trong danh sách, và tra cứu các việc đến hạn hoặc quá hạn bằng lệnh `due`.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal, tệp chính `todo.js`, dữ liệu trong `todos.json` cùng thư mục. Bản hiện tại có các lệnh `add`, `list`, `done`; mỗi việc có số, tên và trạng thái. Dữ liệu cũ không có trường `due` vẫn phải được đọc và hiển thị như trước. Quy tắc đầy đủ cho ngày và lệnh mới nằm trong `HOP_DONG_V2.md`.
Ràng buộc: Chỉ sửa `todo.js`, chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không làm mất dữ liệu cũ hoặc đổi cách lưu các trường hiện có; việc không có hạn không được tự thêm trường `due`. Ngày phải đúng dạng `YYYY-MM-DD` và là ngày có thật. Lỗi phải in một dòng, thoát mã 1 và giữ nguyên dữ liệu; lệnh `due` chỉ đọc dữ liệu. Các lệnh cũ không có hạn phải giữ nguyên hành vi.
Tiêu chí hoàn thành:
- Với dữ liệu cũ, `node todo.js add "Đặt phòng họp"`, `node todo.js done 1` và `node todo.js list` vẫn lần lượt cho kết quả `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`.
- Khi dùng `mau_du_lieu/todos_cu.json`, `node todo.js list` in đúng `#1 [ ] Đặt phòng họp`, `#2 [x] Gửi lịch demo` và `#3 [ ] Soát lại báo cáo tuần`.
- `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu trường `due` là `2026-12-20`.
- `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-21)`, giữ đủ tên nhiều từ dù không đặt trong dấu nháy.
- `node todo.js add A` vẫn in `Đã thêm #1: A` và việc được lưu không có trường `due`.
- `node todo.js add A --han 20-12-2026` in một dòng lý do, thoát mã 1 và không đổi dữ liệu.
- `node todo.js add A --han 2026-02-30` và `node todo.js add A --han` đều in một dòng lý do, thoát mã 1 và giữ nguyên dữ liệu.
- Với một việc có hạn và một việc không hạn, `node todo.js list` thêm `(hạn <ngày>)` chỉ cho việc có hạn; nếu việc đó đã xong thì vẫn hiện hạn cùng dấu `[x]`.
- Với các việc chưa xong #1 và #4 cùng hạn `2026-12-18`, #2 hạn `2026-12-20`, một việc không hạn và một việc đã xong có hạn `2026-12-15`, `node todo.js due 2026-12-20` chỉ in #1, #4, #2 theo đúng thứ tự; #1 và #4 có `, quá hạn`.
- Với một việc đến hạn hôm nay và một việc hạn ngày mai, `node todo.js due` chỉ in việc đến hạn hôm nay; nếu không có việc phù hợp thì `node todo.js due 2026-12-01` in `Không có việc đến hạn.` mã 0; `node todo.js due 2026-13-40` in một dòng lý do, mã 1, và dữ liệu không đổi.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Mở rộng `add` để nhận `--han <YYYY-MM-DD>`, kiểm tra ngày, lưu trường `due`; không thay đổi định dạng `list` ở bước này. | `node kiem_tra.js 1` đạt 10/10; `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due`. | Đây là nền tảng để lưu hạn; giới hạn vào `add` giúp kiểm tra riêng cách phân tích tham số, xác thực ngày, dữ liệu mới và tương thích lệnh cũ. |
| 2 | Cập nhật `list` hiện hạn cho việc có `due`, giữ nguyên hiển thị việc không hạn và dữ liệu cũ. | `node kiem_tra.js 2` đạt 14/14; `node todo.js list` hiện `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B` khi #1 có hạn, #2 không hạn. | Chỉ sau khi dữ liệu hạn đã được lưu mới cần thay đổi cách trình bày; phạm vi là một lệnh nên diff nhỏ, kiểm ngay được. |
| 3 | Thêm lệnh chỉ đọc `due [<ngày>]` để lọc và sắp xếp việc đến hạn/quá hạn. | `node kiem_tra.js 3` đạt 20/20; `node todo.js due 2026-12-20` lọc đúng việc chưa xong có hạn, sắp theo hạn rồi số, ghi chú việc quá hạn. | Lệnh này phụ thuộc trường `due` và định dạng list đã có; để cuối giúp giới hạn thay đổi nghiệp vụ phức tạp vào một bước, trong khi các bước trước vẫn chạy được. |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Duyệt từng thay đổi tệp | Việc tập trung vào một lệnh; duyệt thay đổi trong `todo.js` giúp phát hiện sửa nhầm lệnh cũ hoặc thêm trường `due` cho việc không hạn. |
| 2 | Fast | Duyệt từng thay đổi tệp | Thay đổi chỉ nằm ở cách `list` trình bày; xem diff đủ để xác nhận không làm mất hạn hoặc đổi dòng của dữ liệu cũ. |
| 3 | Planning | Xin duyệt từng lệnh và duyệt từng thay đổi tệp | Lọc ngày, thứ tự, việc đã xong và tính chỉ đọc có nhiều nhánh; kiểm soát cả lệnh chạy lẫn diff giảm nguy cơ ghi dữ liệu hoặc lệch quy tắc. |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Chấp nhận ngày đúng dạng nhưng không có thật | Kiểm tra regex riêng có thể cho `2026-02-30` đi qua | Chạy `node todo.js add A --han 2026-02-30`; phải báo một dòng, mã 1 và dữ liệu giữ nguyên. |
| Cắt sai tên nhiều từ hoặc xử lý sai vị trí `--han` | Tên được ghép từ nhiều tham số, còn hạn phải nằm cuối lệnh | Chạy `node todo.js add Gửi lịch demo --han 2026-12-20`; đầu ra phải giữ đủ tên `Gửi lịch demo` và đúng ngày. |
| Làm hỏng dữ liệu cũ hoặc thêm `due` cho việc không hạn | Bản ghi cũ không có trường mới; lệnh `add` cũ phải tương thích | Nạp `mau_du_lieu/todos_cu.json`, chạy `node todo.js list` và đối chiếu đúng ba dòng cũ; chạy `node todo.js add A` rồi xác nhận không có trường `due`. |
| `list` làm mất trạng thái hoặc chỉ hiện hạn cho việc chưa xong | Việc đã xong vẫn phải hiện hạn nếu có | Tạo việc có hạn, chạy `node todo.js done 1` rồi `node todo.js list`; phải thấy `#1 [x] A (hạn 2026-12-20)`. |
| `due` lấy nhầm việc, sắp xếp sai hoặc đánh dấu nhầm việc đúng hạn là quá hạn | Lệnh kết hợp lọc trạng thái, ngày, thứ tự và ranh giới ngày | Chạy `node todo.js due 2026-12-20` với dữ liệu mẫu; chỉ các việc chưa xong có hạn không muộn hơn ngày đó xuất hiện, hạn nhỏ trước, cùng hạn số nhỏ trước, ngày bằng mốc không có `, quá hạn`. |
| `due` vô tình ghi lại dữ liệu hoặc xử lý sai ngày không hợp lệ | Đây là lệnh tra cứu và cần giữ nguyên dữ liệu ở cả khi lỗi | Lưu bản sao `todos.json`, chạy `node todo.js due 2026-13-40` và `node todo.js due 2026-12-31`; lệnh sai ngày phải trả mã 1, lệnh hợp lệ chạy xong, nội dung tệp không đổi. |
