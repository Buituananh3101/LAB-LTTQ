# CONTEXT — LAB-LTTQ

## 1. Mục tiêu & Tech stack
- **Mục tiêu:** Ứng dụng quản lý bán hàng / thực hành Lập trình Trực quan (LAB-LTTQ).
- **Ngôn ngữ & Framework:** C# WinForms (.NET Framework `v4.7.2`).
- **Cơ sở dữ liệu:** SQL Server (`localhost\SQLEXPRESS`, DB `lttqclass8`, Integrated Security) qua `System.Data.SqlClient`.
- **IDE / Build:** Visual Studio (`LAB-LTTQ.slnx` / MSBuild).

## 2. Cấu trúc & File trọng tâm
- `LAB-LTTQ.slnx` — Solution chính.
- `LAB-LTTQ/LAB-LTTQ.csproj` — File cấu hình project WinForms.
- `LAB-LTTQ/Program.cs` — Điểm khởi chạy (`Main`), lưu biến phiên `maNV` và mở `frmMain`.
- `LAB-LTTQ/frmMain.cs` — Form giao diện chính.
- `LAB-LTTQ/frmDangNhap.cs` — Form đăng nhập.
- `LAB-LTTQ/frmHDBan.cs` — Form hóa đơn bán hàng.
- `LAB-LTTQ/Classes/DataProcessing.cs` — Lớp kết nối & thao tác SQL Server (`strConnect`).
- `LAB-LTTQ/Classes/Function.cs` — Các hàm tiện ích dùng chung.

## 3. Quy ước bắt buộc
- **Build & Chạy:** Mở `LAB-LTTQ.slnx` bằng Visual Studio hoặc build bằng `msbuild LAB-LTTQ.slnx`.
- **Database:** Cần có SQL Server instance `localhost\SQLEXPRESS` với database `lttqclass8` trước khi chạy app.
- **Git:** Không commit các thư mục build/IDE như `.vs/`, `bin/`, `obj/` (đã cấu hình trong `.gitignore`).
- **Context:** Tuân thủ quy tắc trong `GEMINI.md`; không dán code dài vào file này.

## 4. Đã hoàn thành gần đây
- Khởi tạo project C# WinForms (.NET Framework 4.7.2) và cấu trúc thư mục `LAB-LTTQ/`.
- Xây dựng lớp kết nối SQL Server (`Classes/DataProcessing.cs`) và tiện ích (`Classes/Function.cs`).
- Tạo các form cơ bản: `frmMain`, `frmDangNhap`, `frmHDBan`, `Form1`.
- Thiết lập hệ thống quản lý context lưu trên Git (`GEMINI.md`, `CONTEXT.md`, `CHANGELOG.md`).

## 5. Đang làm dở / Lỗi cần xử lý
- `LAB-LTTQ/Program.cs` (dòng 11): Đang gán cứng `maNV = "NV01"` để test nhanh; chưa tích hợp luồng kiểm tra rỗng để mở `frmDangNhap` và khóa menu khi chưa đăng nhập.

## 6. Bước tiếp theo (Next steps)
1. Hoàn thiện luồng đăng nhập trong `Program.cs` và `frmDangNhap.cs` (thay thế `maNV = "NV01"` gán cứng).
2. Kiểm tra & hoàn thiện các chức năng nghiệp vụ trên `frmHDBan.cs` và các form liên quan.
3. Đẩy chuỗi kết nối SQL (`strConnect` trong `DataProcessing.cs`) sang `App.config` nếu cần chạy trên nhiều máy khác nhau.

## 7. Tài liệu tham chiếu (`docs/`)
- *(Chưa có tài liệu tách riêng trong `docs/`)*
