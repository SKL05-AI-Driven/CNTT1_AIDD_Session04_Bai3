# Yêu cầu cho lệnh `undone`

Họ tên: Trần Đức Anh
Lớp: CNTT1

## Khung yêu cầu

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong về trạng thái chưa xong.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục với cấu trúc `{ nextId, tasks }` (mỗi task có `id`, `title`, `done`). Khi `list`, việc chưa xong in `#<số> [ ] <tên việc>`, việc đã xong in `#<số> [x] <tên việc>`.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không tạo thêm tệp mới, không đổi tên hay đổi cấu trúc `todos.json`. Không in dòng debug thừa. Chỉ thay đổi đúng việc được chỉ định, giữ nguyên các việc khác và giữ nguyên hành vi của ba lệnh cũ `add`, `list`, `done`.
Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã xong và việc #2 "Gửi lịch demo" đã xong: `node todo.js undone 1` in đúng `Đã mở lại #1: Đặt phòng họp` và thoát mã 0.
- Sau khi chạy `node todo.js undone 1`, lệnh `node todo.js list` in `#1 [ ] Đặt phòng họp` và giữ nguyên `#2 [x] Gửi lịch demo`.
- Thiếu số hoặc số không hợp lệ: `node todo.js undone` và `node todo.js undone abc` mỗi lệnh in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Số không tồn tại hoặc việc chưa xong: `node todo.js undone 99` và `node todo.js undone 2` (khi #2 chưa xong) mỗi lệnh in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` lần lượt in `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`.
```
