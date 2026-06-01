# Tài Liệu API Quản Lý Sản Phẩm (ProductAPI)

**Base URL:** `http://localhost:8080`

| Endpoint | Method | Mô tả | Request body mẫu | Response body mẫu (Thành công) | Status codes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/products` | **GET** | Lấy tất cả | Không có | `[{"id":1, "name":"Sách", "price":5000}]` | 200, 500 |
| `/products/{id}` | **GET** | Lấy theo id | Không có | `{"id":1, "name":"Sách", "price":5000}` | 200, 404 |
| `/products` | **POST** | Tạo mới | `{"name":"Sách","price":30000}` | `{"id":2, "name":"Sách", "price":30000}` | 201, 400 |
| `/products/{id}` | **PUT** | Cập nhật toàn bộ | `{"name":"Bút","price":10000}` | `{"id":1, "name":"Bút", "price":10000}` | 200, 404, 400 |
| `/products/{id}` | **PATCH** | Cập nhật một phần | `{"price":12000}` | `{"id":1, "name":"Bút", "price":12000}` | 200, 404, 400 |
| `/products/{id}` | **DELETE** | Xóa sản phẩm | Không có | Không có | 204, 404 |
