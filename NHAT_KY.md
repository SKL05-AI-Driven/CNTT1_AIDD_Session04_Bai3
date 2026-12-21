# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Trần Đức Anh
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast (giao trực tiếp qua Antigravity agent theo khung đã commit ở `YEU_CAU.md`, không dùng Planning)
- Cài đặt hỏi trước đã bật: Thực hiện trực tiếp qua phiên Antigravity có hiển thị từng chỉnh sửa và lệnh để kiểm tra trước khi commit
- Ngày làm: 21/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Kiểm tra ban đầu | `node kiem_tra.js` | `5/8 tình huống đạt.` (3 tình huống `undone` hỏng vì chưa cài đặt) |
| Kiểm tra khung yêu cầu | `node ..\..\bai2\kiem_khung.js YEU_CAU.md 4 6` | Mọi dòng `ĐẠT` (`Hình thức khung ổn.`) |
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"` / `node todo.js add "Gửi lịch demo"` / `node todo.js done 1` / lưu `node todo.js list` > `../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Xem tệp bị đổi | `git status --short` | `M todo.js` (chỉ sửa duy nhất `todo.js`) |
| Xem thống kê diff | `git diff --stat` | `todo.js \| 17 +++++++++++++++--` (`1 file changed, 15 insertions(+), 2 deletions(-)`) |
| Chạy thật (thành công) | `node todo.js undone 1` rồi `node todo.js list` | `Đã mở lại #1: Đặt phòng họp`; `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Chạy thật (các trường hợp lỗi) | `node todo.js undone 2`, `node todo.js undone abc`, `node todo.js undone 99`, `node todo.js undone` | Lần lượt in 1 dòng ra stderr (`Việc #2 chưa xong.`, `Số việc không hợp lệ: "abc".`, `Không có việc #99.`, `Thiếu số việc.`), đều thoát mã `1` |
| Đưa về trạng thái bản lưu & bản sau | `node todo.js done 1` rồi lưu `node todo.js list` > `../ban_sau.txt` | `Đã xong #1: Đặt phòng họp` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in khác biệt (`DIFF_EXIT:0`, hai bản giống hệt nhau) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` sau khi sửa `todo.js` | `8/8 tình huống đạt.` — lệnh cũ giữ nguyên, `undone` mở lại đúng việc, đủ 4 trường hợp lỗi trả mã 1 và giữ nguyên dữ liệu |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `M todo.js` (`+15 / -2` dòng), không tạo tệp mới, không đụng `.gitignore`, `HOP_DONG.md`, `kiem_tra.js`, `YEU_CAU.md`; `todos.json` được bỏ qua bởi `.gitignore` |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, 4 lệnh lỗi (`undone 2`, `undone abc`, `undone 99`, `undone`), và so sánh `../ban_luu.txt` với `../ban_sau.txt` | In đúng chữ theo `HOP_DONG.md`, mỗi lỗi đúng 1 dòng ra stderr và mã thoát 1; bản lưu trước và sau giống hệt nhau (`DIFF_EXIT:0`) |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` thêm vào `todo.js` chỉ sửa `task.done = false` cho đúng việc được chỉ định, xử lý đủ 4 trường hợp lỗi (thiếu số, không phải số, không tồn tại, chưa xong) | Giữ | Đạt `8/8` ở `kiem_tra.js`, khớp từng chữ với `YEU_CAU.md` và `HOP_DONG.md` |
| Phạm vi diff chỉ gồm `todo.js` (`+15 / -2` dòng), cập nhật thêm `undone` trong `commands` và dòng hướng dẫn sử dụng | Giữ | Không có tệp thừa, không có dòng debug, không sửa `add`, `list`, `done` |
| Không thấy chỗ hỏng | Giữ | Ba nguồn bằng chứng (bộ kiểm tra `8/8`, `git diff --stat`, chạy thật + so bản lưu `DIFF_EXIT:0`) đều xác nhận đúng yêu cầu |

## 4. Số liệu

- Số lượt em gửi cho agent: 1 (một lượt giao theo khung `YEU_CAU.md`)
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`, ngoài việc điền `NHAT_KY.md` để ghi nhận kết quả)

## 5. Lịch sử commit (`git log --oneline`)

Kết quả chạy `git log --oneline` ngay trước khi tạo commit cuối `Thêm lệnh undone`:

```text
547c14d Yêu cầu: lệnh undone
5bc7274 Điểm xuất phát
```

*(Commit kế tiếp ngay sau đó là commit `Thêm lệnh undone`, chứa `todo.js` và `NHAT_KY.md` — tổng cộng 3 commit đúng thứ tự yêu cầu của đề.)*
