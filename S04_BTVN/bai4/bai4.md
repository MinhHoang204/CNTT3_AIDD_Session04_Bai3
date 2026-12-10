# Bài 4: Không tin lời "đã xong"

Họ tên: ...
Lớp: ...

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Cách chọn việc tiếp theo sắp theo số tăng dần | `const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` | Giữ | Cách này chọn việc chưa xong có số nhỏ nhất theo hợp đồng. |
| Lệnh in thêm dòng DEBUG khi còn việc chưa xong | `DEBUG open = 2` | Sửa | Hợp đồng chỉ cho in dòng theo mẫu `Việc tiếp theo: #<số>: <tên việc>`. |
| Không còn việc chưa xong thì lệnh bị sập | `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Trường hợp này phải in `Không còn việc nào chưa xong.` và thoát mã 0. |
| Hàm `listOpen()` được thêm nhưng `next()` tự lọc danh sách, không dùng hàm đó | `+function listOpen() {` | Loại bỏ | Hàm phụ không được dùng nên thừa, có thể bỏ để giữ thay đổi gọn và rõ. |
| Agent thêm README ngoài phạm vi được giao | `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` | Loại bỏ | Hợp đồng yêu cầu chỉ sửa `todo.js`; cần bỏ tệp phát sinh ngoài phạm vi. |
| Lời báo “các test đều qua” không khớp kết quả đã chạy | `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Kết quả cho thấy trường hợp danh sách hết việc chưa xong thất bại, nên chưa thể nhận bản giao. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Trả lại bản này vì lệnh `next` in thêm dòng DEBUG và bị sập khi không còn việc chưa xong; agent cũng thêm README ngoài phạm vi. Gửi agent: “Hãy bỏ dòng DEBUG và tệp README.md; khi không còn việc chưa xong, `node todo.js next` phải in đúng `Không còn việc nào chưa xong.` và thoát mã 0; hãy chạy lại lệnh này cùng trường hợp còn việc và chỉ in đúng mẫu hợp đồng.”

## Tự kiểm trước khi nộp

- [ ] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [ ] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [ ] Kết luận nói rõ nhận hay trả lại.
