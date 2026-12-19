# Quy tắc vận hành Context cho AI

## 1. Khi bắt đầu phiên làm việc
- Khi bắt đầu phiên làm việc mới hoặc khi người dùng nói **"tiếp tục"**, **LUÔN đọc `CONTEXT.md` trước tiên**.
- **Chỉ đọc** các file trong `docs/` hoặc `CHANGELOG.md` khi nhiệm vụ hiện tại liên quan trực tiếp đến phần đó. Không đọc tràn lan để tiết kiệm context.

## 2. Khi cập nhật Context
Khi người dùng yêu cầu **"lưu context"** hoặc khi hoàn thành một tính năng lớn, hãy cập nhật `CONTEXT.md` theo các nguyên tắc sau:
- **Giới hạn độ dài:** Giữ `CONTEXT.md` **dưới 150 dòng**.
- **Dạng Snapshot:** Chỉ lưu **TRẠNG THÁI HIỆN TẠI & QUYẾT ĐỊNH**, không viết nhật ký dài dòng.
- **Không dán code dài:** Chỉ ghi đường dẫn file và tên hàm/lớp liên quan (ví dụ: `LAB-LTTQ/Classes/DataProcessing.cs`).
- **Luân chuyển lịch sử:** Đẩy các mục "Đã hoàn thành" cũ từ `CONTEXT.md` sang `CHANGELOG.md` để `CONTEXT.md` luôn gọn nhẹ.
- **Tách tài liệu dài:** Nếu một chủ đề (như DB schema, API spec, kiến trúc chi tiết) dài quá **30 dòng**, hãy tách ra một file riêng trong thư mục `docs/` và chỉ để link tham chiếu trong `CONTEXT.md`.
