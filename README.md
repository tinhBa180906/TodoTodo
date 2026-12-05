# 📝 Todo Web App (Java Servlet / JSP)

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Apache Tomcat](https://img.shields.io/badge/Tomcat-10.1-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL_Server-SSMS-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVC-007ACC?style=for-the-badge)

## 📖 Giới thiệu

**Todo Web App** là ứng dụng web quản lý công việc cá nhân được xây dựng theo kiến trúc **MVC (Model – View – Controller)** sử dụng Java Backend thuần (Servlet/JSP) kết hợp với cơ sở dữ liệu Microsoft SQL Server. 

Ứng dụng hỗ trợ đa người dùng với cơ chế xác thực, cô lập dữ liệu theo từng tài khoản, phân loại công việc theo danh mục và theo dõi tiến độ trực quan.

---

## ✨ Tính năng chính

*   **Quản lý tài khoản (`Users`):**
    *   Đăng ký, đăng nhập, đăng xuất sử dụng `HttpSession`.
    *   Bảo vệ các đường dẫn nội bộ bằng `Servlet Filter` (Authentication Filter).
    *   Mã hóa mật khẩu trước khi lưu xuống cơ sở dữ liệu.
*   **Quản lý danh mục (`Categories`):**
    *   Thêm, sửa, xóa danh mục kèm mã màu đại diện.
    *   Tự động chuyển công việc về trạng thái *"Chưa phân loại"* khi danh mục bị xóa (`ON DELETE SET NULL`).
*   **Quản lý công việc (`Tasks`):**
    *   CRUD đầy đủ công việc với tiêu đề, mô tả, độ ưu tiên (`Low`, `Medium`, `High`) và hạn chót (`due_date`).
    *   Đánh dấu hoàn thành / chưa hoàn thành nhanh chóng.
*   **Tìm kiếm, lọc & thống kê:**
    *   Tìm kiếm theo từ khóa; lọc đa điều kiện theo danh mục, trạng thái và độ ưu tiên.
    *   Sắp xếp theo hạn chót, độ ưu tiên hoặc ngày tạo.
    *   Thống kê nhanh tổng số công việc, đã xong, đang làm và quá hạn.

---

## 🛠️ Công nghệ sử dụng

| Thành phần | Công nghệ / Thư viện |
|---|---|
| **Ngôn ngữ Backend** | Java (JDK 17+) |
| **Web Server** | Apache Tomcat 10.1.x (`jakarta.servlet.*`) |
| **View Engine** | JSP, JSTL (`jakarta.servlet.jsp.jstl`) |
| **Frontend** | HTML5, CSS3, JavaScript (Bootstrap / Tailwind CSS) |
| **Cơ sở dữ liệu** | Microsoft SQL Server (quản lý qua SSMS) |
| **Kết nối DB** | JDBC Driver (`mssql-jdbc`) |
| **Mô hình kiến trúc** | MVC (Model – DAO – Servlet – JSP) |

---

## 🗄️ Thiết kế Cơ sở dữ liệu

Hệ thống sử dụng 3 bảng quan hệ chính:
*   `Users` **1 – N** `Categories`: Mỗi người dùng tự quản lý bộ danh mục riêng.
*   `Users` **1 – N** `Tasks`: Mỗi công việc thuộc quyền sở hữu của một người dùng cụ thể.
*   `Categories` **1 – N** `Tasks`: Phân loại công việc theo danh mục (cho phép `NULL`).

---

## 📂 Cấu trúc thư mục dự án

```text
todo-web-app/
├── database/
│   └── schema.sql              # Script khởi tạo CSDL SQL Server
├── src/
│   └── main/
│       ├── java/
│       │   ├── controller/     # Các Servlet xử lý request (Auth, Task, Category)
│       │   ├── dao/            # Các lớp truy vấn SQL (PreparedStatement)
│       │   ├── filter/         # AuthenticationFilter, EncodingFilter (UTF-8)
│       │   ├── model/          # Entity (User, Category, Task)
│       │   └── util/           # DBContext, PasswordUtil
│       └── webapp/
│           ├── assets/         # CSS, JS, Images
│           ├── views/          # Các trang JSP (login, register, dashboard...)
│           └── WEB-INF/
│               └── web.xml     # Cấu hình ứng dụng và trang lỗi (404, 500)
└── pom.xml                     # Quản lý dependencies (nếu dùng Maven)