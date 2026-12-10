# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Nguyễn Thị Kim Lệ
- Mã sinh viên: B24DTCN238
- Lớp: CNTT04
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có
- Ngày làm: [Điền ngày thực hiện]

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | Trước khi giao agent: 5/9 đạt. Sau khi agent hoàn thành: 9/9 đạt, không còn tình huống hỏng. |
| Diff | `git status --short`, `git diff --stat` | Agent chỉ sửa tệp todo.js. Kết quả git status hiển thị M todo.js, không có tệp mới ngoài phạm vi yêu cầu. |
| Đọc chi tiết diff | `git diff -- todo.js` | Bổ sung hàm rename, kiểm tra đầu vào, cập nhật tên công việc và đăng ký lệnh mới. Các chức năng cũ được giữ nguyên. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"` | In `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`, mã thoát 0. |
| Kiểm tra danh sách | `node todo.js list` | Hiển thị `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`. |
| Kiểm tra số không hợp lệ | `node todo.js rename abc "Tên mới"` | In một dòng lý do, mã thoát 1, dữ liệu không đổi. |
| Kiểm tra số không tồn tại | `node todo.js rename 99 "Tên mới"` | In một dòng lý do, mã thoát 1, dữ liệu không đổi. |
| Kiểm tra thiếu tên mới | `node todo.js rename 1` | In một dòng lý do, mã thoát 1, dữ liệu không đổi. |
| Kiểm tra tên mới rỗng | `node todo.js rename 1 "   "` | In một dòng lý do, mã thoát 1, dữ liệu không đổi. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ dòng công việc #2 thay đổi từ `#2 [ ] Gửi lịch demo` thành `#2 [ ] Gửi lịch demo cho khách`. Công việc #1, ID và trạng thái của các công việc được giữ nguyên. |

## 2. Quyết định (Chặng 7)

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Agent bổ sung hàm rename | Giữ | Đáp ứng đúng mục tiêu đổi tên một công việc đã tồn tại. |
| Kiểm tra số công việc hợp lệ và tồn tại | Giữ | Xử lý đúng trường hợp số không hợp lệ và số không tồn tại, không thay đổi dữ liệu khi lỗi. |
| Ghép các tham số tên mới và loại bỏ khoảng trắng thừa | Giữ | Đáp ứng yêu cầu tên nhiều từ không cần dấu nháy và không chấp nhận tên rỗng. |
| Chỉ cập nhật thuộc tính title của công việc được chỉ định | Giữ | Giữ nguyên ID, trạng thái và các công việc khác, được xác nhận bằng kết quả so sánh bản lưu. |
| Đăng ký lệnh rename | Giữ | Cho phép gọi lệnh mới từ terminal mà không ảnh hưởng các lệnh cũ. |
| Không thấy chỗ hỏng sau khi kiểm chứng | Giữ | Bộ kiểm tra đạt 9/9, Git Diff chỉ có todo.js thay đổi và chạy thật cho kết quả đúng hợp đồng. |

## 3. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không.
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không.

## 4. Kết luận

Em đã thực hiện đầy đủ quy trình viết khung yêu cầu, kiểm tra hình thức, commit khung trước khi giao việc, duyệt thay đổi của agent và kiểm chứng bằng ba nguồn bằng chứng.

Qua kết quả kiểm tra, chức năng rename đáp ứng hợp đồng, các chức năng cũ vẫn hoạt động đúng và dữ liệu được bảo toàn. Em quyết định giữ bản triển khai và commit kết quả.

## 5. Lịch sử Git

[Dán kết quả thực tế của lệnh git log --oneline sau khi commit cuối.]