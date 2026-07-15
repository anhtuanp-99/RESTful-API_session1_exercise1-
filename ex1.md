Giới thiệu
Trong mô hình Client - Server, ứng dụng web hoạt động theo cơ chế Request - Response:
Client (trình duyệt) gửi yêu cầu đến Server.
Server (Spring Boot) xử lý yêu cầu, gọi dữ liệu từ Database và trả về phản hồi.
Database lưu trữ dữ liệu (ở giai đoạn đầu có thể giả lập bằng bộ nhớ RAM).

Quy trình Request - Response
1. Client (Trình duyệt) gửi Request
Thành phần	    Giá trị	                                  Giải thích
URL     	    http://localhost:8080/api/products	    Đường dẫn đến API danh sách sản phẩm
HTTP Method	    GET	                                  Dùng để lấy dữ liệu (không thay đổi trạng thái server)
Headers	    Accept: application/json	                Yêu cầu server trả về JSON thay vì HTML
Body	          (Không có)	                            GET request không có body

GET /api/products HTTP/1.1
Host: localhost:8080
Accept: application/json

2. Server (Spring Boot) xử lý Request
Server (Spring Boot) nhận request và xử lý theo các bước sau:
Bước 2.1: Controller nhận request
Bước 2.2: Service xử lý logic nghiệp vụ
Bước 2.3: Repository truy xuất Database


3. Database
Vai trò	            Mô tả
Lưu trữ dữ liệu	    Bảng products chứa thông tin sản phẩm: id, name, price, title, catalog, status...
Trả về dữ liệu	    Repository gọi JPA, JPA sinh câu lệnh SQL SELECT * FROM products và trả về danh sách.
Giả lập	            Ở giai đoạn đầu, có thể giả lập bằng List<Product> trong bộ nhớ RAM thay vì Database thật.


4. Server trả về Response
Thành phần	    Giá trị	                        Giải thích
HTTP Status	    200 OK	                        Thành công
Content-Type	application/json	            Dữ liệu trả về dạng JSON
Body	        Danh sách sản phẩm (JSON)	    Dữ liệu client nhận được


┌─────────────┐        ┌─────────────────────────────────────────────┐        ┌─────────────┐
│   CLIENT    │        │                  SERVER                     │        │  DATABASE   │
│ (Browser)   │        │  (Spring Boot)                              │        │ (PostgreSQL)│
└─────────────┘        └─────────────────────────────────────────────┘        └─────────────┘
      │                                │                                              │
      │  1. GET /api/products          │                                              │
      │───────────────────────────────>│                                              │
      │                                │                                              │
      │                                │  2. Controller nhận request                  │
      │                                │  (@GetMapping nhận request)                  │
      │                                │                                              │
      │                                │  3. Gọi Service                              │
      │                                │  (Xử lí business logic)                      │
      │                                │                                              │
      │                                │  4. Gọi Repository                           │
      │                                │  (Truy vấn dữ liệu)                          │
      │                                │                                              │
      │                                │  5. Truy vấn Database                        │
      │                                │─────────────────────────────────────────────>│
      │                                │                                              │
      │                                │  6. Trả về danh sách sản phẩm                │
      │                                │<─────────────────────────────────────────────│
      │                                │                                              │
      │                                │  7. Chuyển đổi thành JSON                    │
      │                                │  (Jackson tự động serialize)                 │
      │                                │                                              │
      │  8. Response JSON              │                                              │
      │<───────────────────────────────│                                              │
      │                                │                                              │
┌─────────────┐        ┌─────────────────────────────────────────────┐        ┌─────────────┐
│   CLIENT    │        │                  SERVER                     │        │  DATABASE   │
└─────────────┘        └─────────────────────────────────────────────┘        └─────────────┘