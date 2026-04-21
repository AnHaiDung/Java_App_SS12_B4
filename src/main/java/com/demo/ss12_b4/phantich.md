1. Spring Boot quản lý các cấu hình mặc định (Default Properties):
   - Spring Boot cung cấp sẵn các giá trị cấu hình mặc định (như port 8080) để ứng dụng có thể chạy ngay mà không cần thiết lập.
   - Ghi đè cấu hình: Khi chúng ta viết các thông số vào file application.properties, Spring Boot sẽ ưu tiên lấy các giá trị này để thay thế (ghi đè) lên các giá trị mặc định ban đầu.
2. Nơi tìm kiếm: 
   - Danh sách các cấu hình này được liệt kê đầy đủ tại mục "Common Application Properties" trên trang chủ chính thức của Spring.io.
   - Trong IDE (như IntelliJ) có thể nhấn Ctrl + Space ngay trong file .properties để xem các gợi ý cấu hình mặc định.