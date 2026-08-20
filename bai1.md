# BÀI 1: Phân tích & Lựa chọn - Giải quyết lỗi không tương thích số chiều vector (Dimension Mismatch)

**Khung làm bài của sinh viên:**

**Đáp án lựa chọn:** **Phương án C** (Giữ nguyên cấu hình bảng `vector_store` với số chiều `1536` ở cả hai môi trường, sử dụng mô hình local 1536 chiều hoặc API Key Dev).

**Giải thích lý do lựa chọn:**
Phương án C là tối ưu nhất vì đảm bảo được nguyên tắc **Dev/Prod Parity** (Sự đồng nhất giữa môi trường phát triển và vận hành):

1. **Dưới góc nhìn thiết kế CSDL và quản lý hạ tầng:** Đảm bảo tính nhất quán của lược đồ cơ sở dữ liệu (Schema Consistency). Ta chỉ cần duy trì một phiên bản script khởi tạo database duy nhất (ví dụ qua Flyway/Liquibase) với cột `vector(1536)` cho mọi môi trường, không cần viết code cấu hình rẽ nhánh phức tạp.
2. **Dưới góc nhìn so khớp ngữ nghĩa (Semantic Matching):** Chất lượng tìm kiếm của mô hình RAG phụ thuộc hoàn toàn vào Vector Embedding. Nếu test bằng model 384 chiều ở Local nhưng chạy thật bằng model 1536 chiều ở Prod, kết quả đánh giá (evaluation) độ chính xác của ngữ cảnh sẽ bị sai lệch hoàn toàn. Việc dùng model có cùng số chiều 1536 trên Local giúp hành vi trích xuất dữ liệu sát với thực tế nhất.

**Phân tích các phương án loại trừ:**

- **Phương án A (ALTER TABLE liên tục):** - **Nhược điểm & Rủi ro lớn nhất:** Việc thay đổi kiểu dữ liệu (từ 1536 -> 384 -> 1536) bằng SQL có thể làm mất toàn bộ dữ liệu vector đang có, dẫn đến downtime hệ thống. Ngoài ra, cách làm này thủ công, dễ gây lỗi trên Production và phá vỡ quy trình triển khai tự động (CI/CD).
- **Phương án B (Tạo 2 bảng riêng biệt & cấu hình Profile):**
  - **Nhược điểm & Rủi ro lớn nhất:** Làm phức tạp hóa mã nguồn và cấu hình (Anti-pattern trong thiết kế CSDL). Các môi trường nên sử dụng các database instance/schema khác nhau thay vì tạo 2 bảng trong cùng một database. Hơn nữa, phương án này vẫn mắc lỗi sai lệch ngữ nghĩa (chạy test trên model 384 không phản ánh đúng chất lượng của model 1536 trên Prod).
