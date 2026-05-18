## Phần 1 – Phân tích lỗi

Junior dev viết:
```java
@PostMapping("/products/{productId}")
public Product updateProduct(
        @PathVariable String productId,
        @RequestBody Product p) {
    ...
}

```

Có ít nhất **2 lỗi thiết kế REST API**.

### Lỗi 1 — Dùng sai HTTP Method

Junior dùng `@PostMapping` cho chức năng update. Đây là sai semantics (ngữ nghĩa) của HTTP.

#### Vì sao sai?

* **POST** chủ yếu dùng để: Tạo mới resource, submit dữ liệu tạo entity mới.
* Trong khi nghiệp vụ yêu cầu: Cập nhật toàn bộ sản phẩm theo ID.
* **→ Phải dùng:** `@PutMapping`

#### PUT phù hợp hơn vì:

PUT mang ý nghĩa: *Replace/update resource tại URI xác định.*

Ví dụ:

```http
PUT /api/v1/products/P001

```

Nghĩa là: Cập nhật toàn bộ Product `P001`.

### Lỗi 2 — URI không RESTful nếu dùng POST cho update

URI `/products/{productId}` bản thân không sai. Nhưng khi kết hợp với `@PostMapping` thì semantics trở nên mơ hồ:

* **POST** thường tạo mới vào collection `/products`.
* Nhưng lại có `{productId}` như đại diện cho một resource cụ thể của hành vi update.

Điều này gây confusion (nhầm lẫn) trong thiết kế API.

### Thiết kế đúng RESTful

* **Update:**
```http
PUT /api/v1/products/P001

```
* **Delete:**
```http
DELETE /api/v1/products/P001
```

### Lỗi logic tiềm ẩn thứ 3 (thường gặp)

Junior không xử lý:

* `productId` không tồn tại.
* Validation dữ liệu đầu vào.
* HTTP status code phù hợp (ví dụ: trả về `404 Not Found` nếu không tìm thấy ID).

Nếu update ID không tồn tại mà hệ thống vẫn trả về success (thành công) thì sẽ sai nghiệp vụ.
