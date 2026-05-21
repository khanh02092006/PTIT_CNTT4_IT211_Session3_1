1. Khái niệm Web Service
Web Service là hệ thống cho phép các ứng dụng giao tiếp với nhau qua mạng internet
thông qua các giao thức chuẩn như HTTP, XML, JSON.

Ví dụ: Ứng dụng đặt vé máy bay gọi Web Service của hãng bay để lấy lịch chuyến bay,
rồi gọi tiếp Web Service của VNPay để thanh toán.

2. So sánh SOAP và REST
   Giao thức truyền tải: SOAP dùng HTTP, SMTP, TCP. REST chủ yếu dùng HTTP/HTTPS.
   Định dạng dữ liệu: SOAP bắt buộc dùng XML. REST linh hoạt, thường dùng JSON.
   Trạng thái: SOAP hỗ trợ cả stateful lẫn stateless. REST là stateless.
   Tính dễ triển khai: SOAP phức tạp, cần WSDL và cấu trúc nghiêm ngặt. REST đơn giản, dễ dùng hơn.

3. Chuyển JSON sang XML:

   xml<?xml version="1.0" encoding="UTF-8"?>
   <sinhvien>
   <maso>SV001</maso>
   <hoten>Nguyen Văn A</hoten>
   <diem>8.5</diem>
   <diem>7.0</diem>
   <diem>9.0</diem>
   </sinhvien>

4. Ưu điểm của JSON so với XML
- JSON nhẹ hơn, cú pháp ngắn gọn hơn XML nên truyền tải nhanh hơn
- JSON dễ đọc và dễ xử lý hơn trong các ngôn ngữ lập trình hiện đại như JavaScript, Python.