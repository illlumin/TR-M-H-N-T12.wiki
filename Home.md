# 📌 Hướng dẫn sử dụng trạm hàn T12 thông minh

Dự án trạm hàn T12 này được thiết kế nhằm cung cấp khả năng điều khiển chính xác nhiệt độ đầu hàn bằng thuật toán PID, màn hình OLED thân thiện và nhiều tính năng thông minh giúp nâng cao trải nghiệm người dùng.

---

## ⚙️ Tính năng nổi bật

- 🔥 **Đo nhiệt độ đầu hàn theo thời gian thực**
  - Cảm biến bên trong tip T12 được đọc liên tục để cập nhật nhiệt độ chính xác tức thì.

- 🎯 **Điều khiển nhiệt độ bằng thuật toán PID**
  - Duy trì nhiệt độ ổn định, phản hồi nhanh và giảm dao động.

- 🎛️ **Điều chỉnh nhiệt độ bằng encoder quay**
  - Vặn encoder để thay đổi nhiệt độ một cách trực quan và chính xác.

- 🚀 **Chế độ tăng nhiệt nhanh (Boost Mode)**
  - Nhấn **ngắn** encoder để kích hoạt tăng nhiệt tạm thời (ví dụ lên 400°C).

- ⚙️ **Truy cập menu cài đặt**
  - Nhấn **giữ encoder vài giây** để mở menu cấu hình chuyên sâu.

- 🧲 **Phát hiện tay cầm nhấc lên hoặc đặt xuống**
  - Dựa trên cảm biến rung (nếu có) hoặc công tắc bi, tự động sleep hoặc đánh thức.

- 🔌 **Phát hiện kết nối đầu hàn**
  - Kiểm tra xem đầu hàn có đang kết nối không dựa vào khả năng đọc nhiệt độ.

- 💤 **Chế độ ngủ / tắt sau thời gian không hoạt động**
  - Cài đặt thời gian nghỉ (sleep) hoặc tắt máy nếu không phát hiện hoạt động.

- ⚡ **Giám sát điện áp và nhiệt độ hệ thống**
  - Đo điện áp đầu vào, Vcc, và nhiệt độ nội bộ vi điều khiển (ATmega328P).

- 🖥️ **Giao diện OLED tùy chỉnh**
  - Hiển thị nhiệt độ, trạng thái hoạt động, điện áp, tip đang dùng...

- 🔊 **Hỗ trợ buzzer không chủ động**
  - Còi báo hiệu khi có thao tác như vào menu, lỗi, hoàn thành boost...

- 💡 **Quản lý và hiệu chỉnh nhiều loại tip T12**
  - Lưu cấu hình riêng cho từng loại tip: T12-K, T12-ILS, T12-BC2,...

- 💾 **Lưu cấu hình vào EEPROM**
  - Tự động lưu cài đặt người dùng để khôi phục sau khi tắt nguồn.

- 🔄 **Hỗ trợ thay tip nóng (Hot-plug)**
  - Khi thay đầu hàn, hệ thống tự động hiện menu chọn loại tip tương ứng.

- 💡 **Tương thích MOSFET kênh N và P**
  - Linh hoạt thiết kế mạch công suất tùy theo yêu cầu của người dùng.

---

## ⏱️ Thao tác nhanh

| Thao tác                | Tác dụng                             |
|-------------------------|---------------------------------------|
| Vặn encoder             | Tăng/giảm nhiệt độ                   |
| Nhấn **ngắn** encoder   | Kích hoạt chế độ **Boost** (tăng nhiệt tạm thời) |
| Nhấn **giữ** encoder    | Mở **menu cài đặt chính**            |
| Tay cầm đặt lên giá     | Vào chế độ **sleep** tự động         |
| Thay tip khi đang bật   | Hiện **menu chọn đầu hàn**           |

---

## ⚠️ Lưu ý

- Không chạm tay vào đầu hàn khi đang hoạt động – nhiệt độ có thể vượt quá 400°C.
- Khi sử dụng module rung hoặc công tắc bi, đảm bảo kết nối đúng để tránh sleep sai.
- Kiểm tra nguồn cấp 24V ổn định và lọc nhiễu tốt để đảm bảo PID hoạt động chính xác.

---

## 📎 Thông tin thêm

- Màn hình OLED: SH1106/SSD1306, 128x64, I2C
- Vi điều khiển: ATmega328P
- Tương thích mạch công suất sử dụng MOSFET IRLR7843 hoặc tương đương
- Hỗ trợ nâng cấp firmware và mở rộng thêm tính năng

---