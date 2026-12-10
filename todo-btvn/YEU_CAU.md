# Yêu cầu cho lệnh `rename`

Họ tên: Nguyễn Mạnh Hùng
Lớp: HN-K24-CNTT1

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

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chạy chính là `todo.js` ở thư mục gốc, hiện có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js` theo cấu trúc `{ nextId, tasks: [{ id, title, done }] }`. Khi chạy `list`, mỗi việc in theo mẫu `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong).

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi cấu trúc lưu của `todos.json`. Giữ nguyên số của việc, giữ nguyên trạng thái xong / chưa xong, và không đụng tới việc khác. Tên mới có thể gồm nhiều từ kể cả khi gõ không có dấu nháy. Ba lệnh cũ `add`, `list`, `done` chạy y như trước. Khi không làm được phải in đúng một dòng nêu lý do ra stderr, thoát với mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp": chạy `node todo.js rename 1 "Đặt phòng họp lớn"` in đúng `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn` và thoát mã 0.
- Có việc #1 "A" và #2 "B": chạy `node todo.js rename 2 "B mới"` rồi `node todo.js list` in `#1 [ ] A` và `#2 [ ] B mới` (số việc và việc khác giữ nguyên).
- Giữ nguyên trạng thái xong: với việc #1 đã `done`, chạy `node todo.js rename 1 "A mới"` rồi `node todo.js list` in `#1 [x] A mới`.
- Tên mới nhiều từ không có dấu nháy: chạy `node todo.js rename 1 Gửi lịch demo` rồi `node todo.js list` in `#1 [ ] Gửi lịch demo`.
- Số không hợp lệ hoặc không tồn tại: chạy `node todo.js rename abc "X"` hoặc `node todo.js rename 99 "X"` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Thiếu tên mới hoặc tên mới rỗng: chạy `node todo.js rename 1` hoặc `node todo.js rename 1 "   "` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: chạy `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` in đúng định dạng như hợp đồng ban đầu.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
