# HĐĐT DPACC — Trợ lý Hóa đơn Điện tử & Kế toán Thuế (Windows)

[![Tải xuống DPACC.exe (Bản mới nhất)](https://img.shields.io/badge/T%E1%BA%A3i%20ngay-DPACC.exe%20(Windows%2064--bit)-0d6efd?style=for-the-badge&logo=windows)](https://github.com/ke1xra/dpacc-releases/releases/latest/download/DPACC.exe)
[![Phiên bản mới nhất](https://img.shields.io/github/v/release/ke1xra/dpacc-releases?label=Phi%C3%AAn%20b%E1%BA%A3n&style=for-the-badge&color=198754)](https://github.com/ke1xra/dpacc-releases/releases/latest)

**HĐĐT DPACC** là phần mềm kế toán thuế chạy cục bộ trên Windows, đóng gói gọn **duy nhất 1 file `DPACC.exe`** — không cần cài đặt, không bật cửa sổ dòng lệnh, dữ liệu doanh nghiệp lưu hoàn toàn trên máy người dùng.

---

## Tải xuống & Cài đặt nhanh (3 bước)

1. Bấm nút **Tải ngay DPACC.exe** ở trên (hoặc vào mục [Releases](https://github.com/ke1xra/dpacc-releases/releases/latest)).
2. Đặt `DPACC.exe` vào một thư mục riêng trên máy (ví dụ `D:\DPACC\DPACC.exe`).
3. Nhấp đúp `DPACC.exe` — ứng dụng tự chạy ngầm (không hiện CMD) và tự mở trình duyệt tại `http://127.0.0.1:3456`.
   - Khi dùng xong, bấm nút **⏻ (Thoát)** ở góc trên bên phải để tắt máy chủ nền.
   - Mọi dữ liệu công ty và kho hóa đơn SQLite được lưu an toàn trong thư mục `data/` ngay cạnh `DPACC.exe`.

> **Yêu cầu hệ thống:** Windows 10 / 11 (64-bit). Hỗ trợ tự động cập nhật ngay trong ứng dụng mà không mất dữ liệu.

---

## Tính năng nổi bật

- **Đồng bộ & Quản lý Hóa đơn Điện tử (Cổng Tổng cục Thuế)**
  - Đồng bộ hóa đơn **Mua vào / Bán ra** (gồm cả hóa đơn khởi tạo từ **Máy tính tiền**), lưu kho SQLite cục bộ không mất dữ liệu khi tải lại.
  - **Đồng bộ nhiều công ty** hàng loạt & **Lên lịch đồng bộ tự động** theo ngày/tuần/tháng.
  - **Tải nhanh dữ liệu hóa đơn** và **Xuất Excel & Hóa đơn gốc** (Excel tổng hợp, Excel chi tiết dòng hàng hóa chuẩn định dạng ngày `dd/mm/yyyy`, kèm thư mục `BANRA/` và `MUAVAO/` chứa HTML, XML, PDF).
- **Tải hàng loạt Hóa đơn gốc từ Nhà cung cấp**
  - Tự động nhận diện 34 cổng nhà cung cấp (MISA, BKAV, Viettel, VNPT, Sapo, Grab, VETC, ePass, WinMart, Fast, SmartSign, EasyInvoice, Thái Sơn, Hilo, FPT...).
  - Nhúng sẵn bộ OCR ngoại tuyến hỗ trợ tự giải CAPTCHA và giữ nguyên mẫu PDF gốc.
- **Đọc PDF Hóa đơn & Tự đổi tên / Đánh lại số HĐ**
  - Đọc lớp chữ Unicode + tự động OCR tiếng Việt cho file PDF scan (nhúng sẵn, 100% offline).
  - Rút tự động Ngày lập, Mẫu số, Ký hiệu, Số hóa đơn, MST người bán để đổi tên file hàng loạt và xuất Excel đối chiếu.
- **Nghiệp vụ Kế toán & Thuế**
  - **Kiểm tra Nhà cung cấp rủi ro**: kiểm tra tình trạng hoạt động MST trực tiếp, lọc phễu theo từng cột, xuất Excel trạng thái nhà cung cấp.
  - **Lập Tờ khai 01/GTGT + Bảng kê + File Import MISA** (AMIS / SME) theo Quý hoặc Tháng.
  - **Tra cứu Tờ khai thuế (DVC / eTax)** & **Tra cứu MST / Đồng bộ CCCD 2 bước hàng loạt** từ file Excel.
  - **Chuyển đổi thư mục XML/ZIP có sẵn sang Excel** hoàn toàn ngoại tuyến.
  - **Lịch pháp lý & Chuông thông báo** nhắc hạn nộp tờ khai/báo cáo định kỳ.

---

## Dùng thử & Bản quyền

- **Dùng thử miễn phí 7 ngày** đầy đủ toàn bộ tính năng.
- **Bản quyền Vĩnh viễn**: **599.000đ / máy** — thanh toán qua mã VietQR ngay trong mục **Cài đặt → Bản quyền**, kích hoạt tự động 24/7 trong vài giây.

---

## Hỗ trợ & Liên hệ

- **Facebook:** [facebook.com/ke1xra](https://www.facebook.com/ke1xra/)
- **GitHub Releases:** [github.com/ke1xra/dpacc-releases](https://github.com/ke1xra/dpacc-releases/releases)
