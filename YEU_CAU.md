# Yêu cầu cho lệnh `rename`

Họ tên: ...
Lớp: ...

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
Mục tiêu: Bổ sung lệnh `rename <số> <tên mới>` để đổi tên một công việc đã tồn tại trong ứng dụng Todo.

Bối cảnh: Ứng dụng Todo dòng lệnh được viết bằng JavaScript, sử dụng Node.js 22. Tệp chính là `todo.js`, hiện có ba lệnh `add`, `list`, `done`. Dữ liệu được lưu trong tệp `todos.json` cùng thư mục với `todo.js`. Đọc `HOP_DONG.md` để hiểu hợp đồng hiện tại và `kiem_tra.js` để hiểu các tình huống kiểm tra.

Ràng buộc:
- Chỉ sửa tệp `todo.js`, không tạo thêm tệp và không sửa bộ kiểm tra.
- Không cài thêm gói npm, chỉ sử dụng các mô-đun có sẵn của Node.js.
- Không thay đổi cấu trúc, vị trí hoặc cách lưu dữ liệu trong `todos.json`.
- Chỉ đổi tên công việc được chỉ định; giữ nguyên số, trạng thái hoàn thành và dữ liệu của các công việc khác.
- Tên mới có thể gồm nhiều từ, kể cả khi không có dấu nháy. Loại bỏ khoảng trắng thừa ở hai đầu và không chấp nhận tên rỗng.
- Khi thành công, in đúng mẫu `Đã đổi tên #<số>: <tên cũ> -> <tên mới>` và thoát với mã 0.
- Khi thất bại, in đúng một dòng lý do ra stderr, không in ra stdout, thoát với mã 1 và giữ nguyên dữ liệu.
- Các lệnh cũ `add`, `list`, `done` phải hoạt động như trước.
- Không refactor các phần không liên quan, không tự commit Git và phải chờ người dùng duyệt thay đổi.

Tiêu chí hoàn thành:
- Trên dữ liệu trống, chạy `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1` và `node todo.js list`: danh sách có hai dòng `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`, chứng minh các lệnh cũ hoạt động đúng.
- Chạy `node todo.js rename 2 "Gửi lịch demo cho khách"`: in đúng `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`, mã thoát 0; chạy `node todo.js list` thấy việc #2 có tên mới, số và trạng thái giữ nguyên, việc #1 không đổi.
- Chạy `node todo.js rename 1 Đặt phòng họp lớn`: in đúng `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn`, mã thoát 0; chạy `node todo.js list` thấy `#1 [x] Đặt phòng họp lớn`, chứng minh tên nhiều từ không cần dấu nháy vẫn được nhận đầy đủ và trạng thái đã xong giữ nguyên.
- Chạy `node todo.js rename abc "Tên mới"`: in đúng một dòng lý do số không hợp lệ ra stderr, mã thoát 1 và giữ nguyên dữ liệu.
- Chạy `node todo.js rename 99 "Tên mới"`: in đúng một dòng lý do không tìm thấy công việc #99 ra stderr, mã thoát 1 và giữ nguyên dữ liệu.
- Chạy `node todo.js rename 1`: in đúng một dòng lý do thiếu tên mới ra stderr, mã thoát 1 và giữ nguyên dữ liệu.
- Chạy `node todo.js rename 1 "   "`: in đúng một dòng lý do tên mới rỗng ra stderr, mã thoát 1 và giữ nguyên dữ liệu.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
