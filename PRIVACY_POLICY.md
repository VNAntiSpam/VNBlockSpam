# Chính Sách Quyền Riêng Tư — VNBlockSpam (Privacy Policy)

*Cập nhật lần cuối / Last updated: 2026-12-25*

---

## Tiếng Việt

### 1. Giới thiệu & Tuyên bố độc lập
**VNBlockSpam** (`vn.antispam.blockspam`) là ứng dụng tiện ích cộng đồng miễn phí giúp người dân Việt Nam tự động lọc, chặn cuộc gọi rác/lừa đảo theo luật tùy chỉnh trên thiết bị, đồng thời lưu lại danh sách số gọi rác (kể cả số đã bị chặn) để nhanh chóng soạn/gửi phản ánh tới các tổng đài tiếp nhận chính thức (**5656** và **156**).

**Tuyên bố miễn trừ:** VNBlockSpam là dự án cộng đồng độc lập, **KHÔNG trực thuộc và KHÔNG đại diện cho bất kỳ cơ quan nhà nước hay nhà mạng viễn thông nào**.

### 2. Nguyên tắc "Không thu thập dữ liệu" (100% Ngoại tuyến)
- Ứng dụng **KHÔNG yêu cầu quyền truy cập Internet (`android.permission.INTERNET`)**.
- Mọi dữ liệu (luật chặn tùy chỉnh, danh sách ngoại lệ, nhật ký lọc cuộc gọi, lịch sử báo cáo) đều được xử lý và lưu trữ **cục bộ 100% ngay trên thiết bị của bạn**.
- Chúng tôi **KHÔNG** thu thập, **KHÔNG** truyền tải lên máy chủ, **KHÔNG** bán và **KHÔNG** chia sẻ bất kỳ dữ liệu cá nhân nào cho bên thứ ba.
- Ứng dụng tắt sao lưu đám mây (`android:allowBackup="false"`).
- Thông tin cú pháp phản ánh và đăng ký không quảng cáo được tham khảo từ cổng thông tin `https://nospam.vncert.vn/` của **Cục An ninh mạng (Bộ Công an)**.

### 3. Mục đích sử dụng các quyền Android
1. **Ứng dụng ID người gọi & Chặn rác mặc định (`ROLE_CALL_SCREENING` / `CallScreeningService`):** Chặn, tắt chuông hoặc cảnh báo cuộc gọi đến theo đúng các luật bạn tự cấu hình ngay trên điện thoại.
2. **`READ_CALL_LOG` (Đọc nhật ký cuộc gọi):** Gộp nhật ký cuộc gọi đến gần đây với nhật ký chặn nội bộ để chọn số báo cáo rác nhanh chóng.
3. **`READ_CONTACTS` (Đọc danh bạ):** Chỉ kiểm tra cục bộ để luôn cho phép người thân, cơ quan gọi qua (không chặn nhầm) và loại trừ khỏi danh sách báo cáo rác.
4. **`READ_PHONE_STATE` (Trạng thái SIM — tùy chọn):** Nhận diện cuộc gọi vào SIM 1 / SIM 2 để lọc và báo cáo đúng SIM đã nhận cuộc gọi.
5. **`SEND_SMS` (Gửi tin nhắn SMS — tùy chọn):** Chỉ dùng khi bạn chủ động bật chế độ gửi báo cáo hàng loạt tới tổng đài miễn phí chính thức (`5656`).
6. **`POST_NOTIFICATIONS` (Thông báo — tùy chọn, Android 13+):** Chỉ dùng khi bạn bật luật *Chỉ cảnh báo* hoặc tùy chọn thông báo nhỏ khi có cuộc gọi rác bị chặn.

---

## English

### 1. Overview & Non-Affiliation Disclaimer
**VNBlockSpam** (`vn.antispam.blockspam`) is a free, independent offline community utility for Vietnam that screens and blocks unwanted/scam incoming calls using user-defined local rules (`CallScreeningService`), while preserving blocked numbers for spam reporting to official Vietnamese shortcodes (**5656** and **156**).

**Disclaimer:** VNBlockSpam is an independent utility and is **NOT affiliated with, endorsed by, or representing any government agency or telecommunications carrier**.

### 2. Zero Data Collection (100% Offline)
- The app **does NOT request the `INTERNET` permission**.
- All blocking rules, screening logs, call lookups, and report histories are stored **strictly on your device** with cloud backup disabled (`android:allowBackup="false"`).
