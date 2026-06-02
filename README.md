# Phân tích cấp độ Log trong hệ thống

## 1. Thành công áp dụng mã (`code = VIP`) → `INFO`

Sử dụng mức log `INFO` vì đây là luồng xử lý thành công và nằm trong hoạt động bình thường của hệ thống.
Loại log này giúp theo dõi các thao tác nghiệp vụ đã diễn ra thành công mà không mang tính cảnh báo hay lỗi.

Ví dụ:

```java
log.info("Apply discount code VIP successfully");
```

---

## 2. Người dùng nhập mã hết hạn hoặc sai nghiệp vụ (`code = EXPIRED`) → `WARN`

Sử dụng mức log `WARN` vì đây là lỗi phát sinh từ dữ liệu đầu vào hoặc hành vi người dùng, không phải lỗi hệ thống.
`WARN` giúp đội vận hành nhận biết các tình huống bất thường nhưng hệ thống vẫn tiếp tục hoạt động ổn định.

Ví dụ:

```java
log.warn("Discount code is expired: {}", code);
```

---

## 3. Lỗi kết nối Database hoặc lỗi logic hệ thống → `ERROR`

Sử dụng mức log `ERROR` vì đây là các lỗi nghiêm trọng liên quan đến hạ tầng hoặc logic xử lý bên trong hệ thống.
Những lỗi này cần được ưu tiên giám sát và xử lý ngay để tránh ảnh hưởng đến toàn bộ dịch vụ.

Ví dụ:

```java
log.error("Database connection failed", ex);
```
