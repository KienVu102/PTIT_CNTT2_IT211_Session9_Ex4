# Phân tích: Thiết lập Logback đa môi trường (Dev vs Production) & Cơ chế Log Rotation

Việc phân tách cấu hình log giữa các môi trường hoạt động là bắt buộc đối với một ứng dụng enterprise nhằm cân bằng giữa sự tiện lợi khi lập trình và tính an toàn, hiệu năng khi chạy thực tế.

### 1. Sự khác biệt về mục đích cấu hình giữa môi trường Dev và Production

| Tiêu chí | Môi trường Development (Dev) | Môi trường Production (Prod) |
| :--- | :--- | :--- |
| **Mục đích chính** | Hỗ trợ lập trình viên theo dõi luồng dữ liệu liên tục, tìm lỗi nhanh chóng trong quá trình viết code. | Lưu trữ vết hệ thống dài hạn để điều tra sự cố, bảo mật và kiểm toán (audit) mà không làm ảnh hưởng hiệu năng. |
| **Đầu ra (Appender)** | **ConsoleAppender:** Đẩy dữ liệu trực tiếp lên màn hình Console của IDE (IntelliJ, VS Code) để quan sát tức thời. | **RollingFileAppender:** Ghi dữ liệu trực tiếp vào các file log tĩnh nằm trên ổ cứng của Server hoặc đẩy lên hệ thống quản lý log tập trung. |
| **Cấp độ Log (Log Level)**| Mức **DEBUG** (hoặc TRACE): In ra rất chi tiết, bao gồm cả câu lệnh SQL thuần, các tham số đầu vào/đầu ra của hàm để tiện debug. | Mức **INFO**: Chỉ ghi lại các mốc sự kiện quan trọng và lỗi (`WARN`, `ERROR`). Bật `DEBUG` ở Prod sẽ làm tràn ngập ổ cứng và kéo tụt hiệu năng. |

### 2. Ý nghĩa của cơ chế Log Rotation (Cắt và nén file log) trên Production
Nếu một file log ghi liên tục ngày này qua ngày khác, dung lượng file sẽ tăng lên hàng GB, gây ra hai hậu quả nghiêm trọng:
* **Làm đầy ổ cứng (Disk Full):** Khiến Server bị crash toàn bộ hệ thống do không còn không gian lưu trữ cho DB hay OS.
* **Không thể mở file:** Các công cụ đọc log thông thường không thể mở hoặc tìm kiếm văn bản trong một file text nặng vài GB.

**Giải pháp:** Áp dụng cơ chế **Rolling Policy**:
* **Cắt file theo dung lượng (10MB):** Khi file hiện tại đạt 10MB, hệ thống tự động đổi tên thành file cũ (ví dụ: `app-2026-05-25.0.log.gz`) và tạo file `app.log` mới để ghi tiếp.
* **Nén file (.gz):** Tự động nén các file cũ lại để giảm dung lượng lưu trữ trên đĩa xuống tối đa (tiết kiệm tới 80-90% không gian).
* **Giới hạn thời gian (30 ngày):** Các file log cũ quá 30 ngày sẽ tự động bị xóa bỏ để giải phóng không gian, đảm bảo ổ cứng server luôn an toàn.