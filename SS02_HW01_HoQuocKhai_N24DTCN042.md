# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

## 1. Đáp án lựa chọn
**Phương án C:** Sử dụng Web Chat để phác thảo tài liệu API; sử dụng Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) để phân tích toàn bộ dự án và tự động cập nhật đồng bộ cấu trúc Book trên 4 tệp tin; sử dụng Trợ lý lập trình tiêu chuẩn (Inline completion) để sửa nhanh lỗi cú pháp tại chỗ.

## 2. Phân tích sự tối ưu của phương án C
Phương án C là sự phân bổ công cụ hoàn hảo nhất, tuân thủ nguyên tắc "dùng đúng công cụ cho đúng việc" giúp tối đa hóa năng suất và quản trị tốt ngữ cảnh:
- **Tài liệu API (Web Chat):** Web Chat vượt trội trong khả năng sinh văn bản và lập luận ngôn ngữ tự nhiên. Việc dùng nó để viết tài liệu độc lập giúp tách biệt phần tài liệu khỏi logic mã nguồn.
- **Tái cấu trúc nhiều tệp (Agentic Assistant):** Agentic AI có khả năng đọc hiểu ngữ cảnh toàn bộ dự án (repository-wide context window). Nó tự động nhận diện mối quan hệ giữa `Book.java`, `BookService.java`, `BookController.java` và `BookRepository.java` để chỉnh sửa đồng loạt. Lập trình viên không phải tốn thời gian mở từng file, qua đó triệt tiêu sự mệt mỏi do chuyển đổi ngữ cảnh (context switching).
- **Sửa lỗi cú pháp (Inline Assistant):** Hoạt động ngay tại vị trí con trỏ chuột. Lập trình viên có thể fix lỗi ngay lập tức (real-time) mà không bị đứt gãy luồng suy nghĩ (flow state).

## 3. Nhược điểm và giới hạn của các phương án còn lại
- **Phương án A (Chỉ sử dụng Web Chat):** 
  - Gây ra tác hại cực lớn về mặt **Context Switching**. Lập trình viên phải liên tục Alt+Tab, copy code từ 4 tệp tin trong IDE dán lên trình duyệt, rồi lại copy kết quả dán ngược về IDE. Điều này không những mất thời gian mà còn dễ gây lỗi copy nhầm hoặc sót code. 
  - Khi dán quá nhiều code của 4 file vào cùng một lúc, có rủi ro vượt quá giới hạn **Context Window** của cửa sổ chat, khiến AI quên mất thông tin ban đầu hoặc trả lời sai lệch.

- **Phương án B (Chỉ sử dụng Trợ lý Inline):**
  - **Giới hạn về Context Window:** Trợ lý tiêu chuẩn (Inline Assistant) thường chỉ có phạm vi ngữ cảnh hẹp, xoay quanh các dòng code liền kề hoặc tệp tin đang mở. Nó không đủ khả năng nắm bắt kiến trúc toàn dự án để đảm bảo an toàn khi thay đổi cấu trúc `Book` ảnh hưởng chéo đến các tệp khác.
  - Ngoài ra, công cụ inline không phù hợp và cũng không tối ưu cho việc sinh ra hàng loạt đoạn văn bản dài có cấu trúc phức tạp như tài liệu hướng dẫn API.
