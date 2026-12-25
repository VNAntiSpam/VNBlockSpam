# Lịch Sử Phiên Bản — VNBlockSpam

## v2.0.0 (2026-12-25)
- Ra mắt **VNBlockSpam** (hỗ trợ **Android 12+ / API 31+**, giao diện **Material You Dynamic Color** phong cách Google Phone / Google Messages).
- Tích hợp bộ lọc cuộc gọi tự động cục bộ (**`CallScreeningService`**) với 3 mức phản ứng đồng bộ: **Dập máy**, **Im lặng**, **Cảnh báo**.
- Hỗ trợ **Cài đặt Luật mẫu** (*Chặn số máy bàn*, *Chặn cuộc gọi từ nước ngoài*, *Chặn tổng đài dịch vụ 1900*, *Chặn số ngoài Danh bạ*), **Danh sách Ngoại lệ**, và luật tùy chỉnh chính xác / wildcard / Regex (Anti-ReDoS).
- Tự động miễn trừ tuyệt đối số khẩn cấp (`111–115`), tổng đài nhà nước & nhà mạng, **Danh bạ**, và ngoại lệ gọi lại lần 2.
- Lưu vết mọi cuộc gọi bị chặn kèm **SIM 1 / SIM 2** sang tab **Cuộc gọi** để chọn gửi báo cáo **Lừa đảo** (`LD`) hoặc **Làm phiền** (`V`) tới **`5656`**, gọi thoại **`156`**, và đăng ký/hủy **`DK DNC` / `HUY DNC`**.
- Hoạt động **100% ngoại tuyến** (không xin quyền Internet, tắt sao lưu đám mây).
