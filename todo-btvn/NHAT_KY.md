# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Nguyễn Mạnh Hùng
- Lớp: HN-K24-CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi duyệt từng lệnh terminal và từng thay đổi tệp)
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | `9/9 tình huống đạt.` (mã thoát `0`; đạt cả lệnh cũ `add`/`list`/`done`, đổi tên có/không dấu nháy, giữ nguyên số & trạng thái, và 4 trường hợp lỗi) |
| Diff | `git status --short`, `git diff --stat`, `git diff` | Agent chỉ đụng 1 tệp: `M todo.js` (`1 file changed, 16 insertions(+), 2 deletions(-)`). Thêm hàm `rename(args)`, đăng ký vào `commands` và cập nhật chuỗi `Cách dùng: ...`; không có tệp lạ, không có dòng debug, không sửa 3 lệnh cũ |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list`, và các lệnh lỗi (`rename abc "X"`, `rename 99 "X"`, `rename 1 "   "`) | `rename 2` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách` (mã `0`); `list` in `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`; cả 3 lệnh lỗi in 1 dòng lý do và thoát mã `1` (`Số việc không hợp lệ: "abc".`, `Không có việc #99.`, `Tên mới không được rỗng.`) |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ thay đổi đúng 1 dòng của việc #2: `-#2 [ ] Gửi lịch demo` thành `+#2 [ ] Gửi lịch demo cho khách`; dòng `#1 [x] Đặt phòng họp` giữ nguyên |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `rename` thêm vào `todo.js` xử lý đúng việc đổi tên (kể cả nhiều từ không dấu nháy), giữ nguyên số/trạng thái và đủ 4 trường hợp lỗi | Giữ | Bộ kiểm tra `node kiem_tra.js` đạt `9/9`, chạy thật hợp lệ và lỗi đều khớp hợp đồng trong `YEU_CAU.md` |
| Phạm vi thay đổi chỉ nằm trong `todo.js`, không thêm tệp ngoài hay dòng debug | Giữ | `git status --short` chỉ hiện `M todo.js` và `git diff --stat` ghi `1 file changed, 16 insertions(+), 2 deletions(-)` đúng ràng buộc |
| Không thấy chỗ hỏng ở 3 lệnh cũ và chức năng mới | Giữ | Tình huống 1 trong `kiem_tra.js` đạt, và `git diff --no-index ../ban_luu.txt ../ban_sau.txt` chỉ đổi đúng dòng `#2` |

## 3. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không
