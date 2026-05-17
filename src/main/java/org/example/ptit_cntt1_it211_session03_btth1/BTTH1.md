## 1. Khái niệm Web Service
Web Service là một hệ thống cho phép các ứng dụng khác nhau giao tiếp và trao đổi dữ liệu với nhau thông qua mạng Internet hoặc mạng nội bộ.
Các ứng dụng có thể được viết bằng ngôn ngữ khác nhau (Java, Python, PHP, .NET,...) nhưng vẫn có thể trao đổi dữ liệu nhờ Web Service.
### Ví dụ thực tế:
* Ứng dụng đặt vé máy bay gọi API của ngân hàng để thanh toán online.
* Ứng dụng thời tiết lấy dữ liệu từ server dự báo thời tiết.
* Website bán hàng sử dụng API giao hàng để tính phí vận chuyển.

---
## 2. Bảng so sánh SOAP và REST

| Tiêu chí                        | SOAP                                    | REST                    |
| ------------------------------- | --------------------------------------- | ----------------------- |
| Giao thức truyền tải            | Chỉ dùng HTTP, SMTP,... theo chuẩn SOAP | Chủ yếu dùng HTTP       |
| Định dạng dữ liệu chính         | XML                                     | JSON, XML               |
| Trạng thái (stateful/stateless) | Có thể stateful                         | Stateless               |
| Tính dễ dàng triển khai         | Phức tạp hơn                            | Đơn giản, dễ triển khai |
| Hiệu năng                       | Chậm hơn do XML nặng                    | Nhanh hơn               |
| Mức độ phổ biến                 | Ít phổ biến hơn hiện nay                | Phổ biến rộng rãi       |

---
## 3. Chuyển JSON sang XML
### JSON:
```json
{
  "student": {
    "id": 1,
    "name": "Nguyen Van A",
    "email": "a@gmail.com"
  }
}
```
### XML tương ứng:
```xml
<student>
    <id>1</id>
    <name>Nguyen Van A</name>
    <email>a@gmail.com</email>
</student>
```

---

## 4. Ưu điểm của JSON so với XML
1. JSON ngắn gọn hơn XML nên dung lượng nhỏ hơn.
2. JSON dễ đọc và dễ viết hơn.
3. Tốc độ xử lý nhanh hơn do cấu trúc đơn giản.
4. JSON được hỗ trợ rất tốt trong JavaScript và các REST API hiện đại.
5. Giảm băng thông khi truyền dữ liệu qua mạng.
