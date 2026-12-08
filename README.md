# Web-Server-Linux-x86-64
## Giới thiệu
- Đây là web server đơn giản được viết bằng ASM trên linux x86-64. Server có thể duyệt 2 request là GET và POST.
- Sử dụng `fork()` để tạo một child process xử lý mỗi kết nối. Process chính tiếp tục chờ kết nối mới.
## Luồng hoạt động của server
- `socket()` khởi tạo socket
- `bind()` gắn socket với địa chỉ và port
- `listen()` lắng nghe kết nối từ client
- `accept()` thiết lập kết nối
- `fork()` tạo luồng xử lý
### Xử lý GET
- Đọc req từ client vào section `read_request`
- Lấy URL bắt đầu sau `GET`
- Tìm byte `0x20` và thay thế thành `0x0` để tạo chuỗi kết thúc
- `open()` mở file theo URL
- `read()` đọc nội dung file vào `URL_PATH`
- `close()` file fd
- Gửi Header `HTTP/1.0 200 OK\r\n\r\n`
- Gửi nội dung file về client
### Xử lý POST
- Đọc req từ client vào `read_request`
- Lấy URL bắt đầu sau `POST`
- Tìm byte `0x20` và thay thế thành `0x0` (tương tự GET)
- `open()`
- Tìm byte `0x0A0D0A0D` theo little endian
- Tính toán độ dài Body
- Dùng `write()` ghi nội dung body vào file
- `close()` file fd
- Gửi Header `HTTP/1.0 200 OK\r\n\r\n` về client
## Setup
Đặt tên mã nguồn là đuôi .s (ví dụ: ASM.s)
### Biên dịch
```bash
as --64 -o name.o name.s
ld -o name name.o
```
### Run
```bash
sudo ./name
```
## Những điểm còn thiếu và giới hạn
Vì đây là server phục vụ mục đích học tập, mặc dù chương trình thể hiện được cách dùng syscall, fd, `fork()` và cách xử lý GET/POST cơ bản nhưng vẫn còn một số thiếu sót và giới hạn.


