# QuizMe

QuizMe là một ứng dụng trắc nghiệm dành cho sinh viên và quản trị viên, được xây dựng trên nền tảng .NET Windows Forms (WinForms) bằng ngôn ngữ C#.

## Chức năng chính
- **Đăng nhập và Đăng ký**: Hỗ trợ đăng nhập phân quyền cho Sinh viên (Student) và Quản trị viên (Admin).
- **Hệ thống cơ sở dữ liệu**: Kết nối trực tiếp với SQL Server (`quizme_db`).
- **Giao diện thân thiện**: Được thiết kế đơn giản và dễ sử dụng thông qua các biểu mẫu (Forms) của Windows.

## Yêu cầu hệ thống
- .NET Framework (phiên bản tương thích với dự án)
- SQL Server (LocalDB hoặc Server) để chạy cơ sở dữ liệu `quizme_db`.

## Cài đặt và Sử dụng
1. Clone dự án về máy tính.
2. Mở file giải pháp `QuizMe.sln` bằng Visual Studio.
3. Chạy các script SQL (nếu có, xem file `query.txt`) để khởi tạo cơ sở dữ liệu `quizme_db` trong SQL Server của bạn.
4. Điều chỉnh chuỗi kết nối (Connection String) trong file `Data.cs` hoặc `App.config` nếu cấu hình SQL Server của bạn khác với cấu hình mặc định:
   ```csharp
   @"Server=localhost;Database=quizme_db;Integrated Security=True;"
   ```
5. Nhấn `Start` (F5) trong Visual Studio để chạy ứng dụng.

## Cấu trúc thư mục
- `/QuizMe` - Thư mục mã nguồn chính chứa các file giao diện (Forms), thư mục `Storage`, `Admin`, `dto`...
- `QuizMe.sln` - File solution của Visual Studio.

## Tác giả
Quang Nhật Hưng (quangnhathung)
