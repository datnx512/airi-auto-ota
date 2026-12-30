# AIRI-Auto

**AIRI-Auto** là trợ lý lái xe giọng nói thuần Android Auto dùng **Gemini Live** kết hợp chế độ **offline** trên thiết bị. Repository này là kênh phát hành APK chính thức và kênh cập nhật OTA công khai của AIRI-Auto.

**AIRI-Auto** is a native Android Auto voice driving companion powered by **Gemini Live** with an on-device **offline** fallback. This repository hosts official release APKs and public OTA update channels.

---

## Tải Xuống Bản Chính Thức / Download Official Release

- **Bản ổn định mới nhất (Latest Stable)**: [GitHub Releases — Latest](https://github.com/datnx512/airi-auto-ota/releases/latest)
- **Tải trực tiếp APK ổn định (Direct Stable APK)**: [`AIRI-Auto-stable-latest.apk`](https://github.com/datnx512/airi-auto-ota/releases/download/ota-stable/AIRI-Auto-stable-latest.apk)
- **Kiểm tra toàn vẹn (Checksum)**: Mỗi bản phát hành `vX.Y.Z` đều đi kèm file `.sha256` để đối chiếu trước khi cài.

### Kênh Cập Nhật OTA / OTA Channels

| Kênh / Channel | Mục đích / Purpose | Manifest URL |
| --- | --- | --- |
| **`ota-stable`** *(Khuyên dùng / Recommended)* | Bản phát hành chính thức dạng Release APK đã ký | `https://github.com/datnx512/airi-auto-ota/releases/download/ota-stable/ota.json` |
| **`ota-dev`** *(Thử nghiệm / Preview)* | Bản dựng phát triển cho người dùng thử nghiệm | `https://github.com/datnx512/airi-auto-ota/releases/download/ota-dev/ota.json` |

---

## Tính Năng Nổi Bật / Key Features

- **Gemini Live Native Audio**: Đàm thoại tự nhiên hai chiều ngay cả khi khóa màn hình điện thoại, tự nối lại phiên kết nối và xử lý âm thanh khoang xe (AEC/NS, Silero VAD).
- **Kích hoạt "Hey Airi"**: Hiệu ứng ánh sáng aurora, glass capsule và âm báo hài hòa; hỗ trợ lọc ngưỡng điểm wake và thử lại từ bộ đệm âm thanh.
- **Holo-Companion & Car HUD**: Chọn giữa màn hình sóng âm tài xế (Driver HUD) hoặc avatar biểu cảm Holo-Companion dựng thuần trên Android Auto.
- **Chế độ Offline & Local Fast-Path**: Tự động chuyển sang bộ nhận diện giọng nói nội bộ hỗ trợ ngữ âm tiếng Việt khi mất mạng để mở bản đồ, phát nhạc, gọi điện, hẹn giờ, đặt báo thức, lọc tin nhắn và tự nhớ vị trí đỗ xe.
- **Đa hồ sơ tài xế & Chế độ Khách**: Nhận diện giọng nói tài xế trên thiết bị (`CAM++`), bộ nhớ ngữ cảnh theo chuyến đi và sao lưu cấu hình v2.
- **Cập nhật OTA an toàn trong ứng dụng**: Xác thực mã băm `SHA-256`, xác thực chứng chỉ chữ ký APK, và chỉ cho phép cài đặt khi xe đang đỗ.

---

## Hướng Dẫn Cài Đặt Lần Đầu / First-Time Installation

### 1. Cài APK trên điện thoại Android (Android 8.0+ / API 26+)

1. Tải file `AIRI-Auto-1.0.0.apk` từ trang [Releases](https://github.com/datnx512/airi-auto-ota/releases/latest).
2. Mở file APK vừa tải và cho phép **Cài đặt ứng dụng không xác định (Install unknown apps)** nếu hệ thống yêu cầu.
3. Mở **AIRI-Auto**, nhập Gemini API key trong tab **Cài đặt (Settings)** và cấp các quyền cần thiết trong tab **Hệ thống (System)** (Micro, Thông báo, Hiển thị trên ứng dụng khác, Vị trí, Danh bạ).

### 2. Bật hiển thị trên Android Auto (Bắt buộc cho bản cài ngoài Play Store)

Vì AIRI-Auto được phát hành trực tiếp dạng APK ngoài Google Play Store, Android Auto yêu cầu bật tùy chọn **Nguồn không xác định** một lần duy nhất:

1. Mở ứng dụng **Android Auto** trên điện thoại (hoặc *Cài đặt → Thiết bị đã kết nối → Android Auto*).
2. Cuộn xuống mục **Phiên bản (Version)** và chạm liên tục **10 lần** để mở **Cài đặt cho nhà phát triển (Developer settings)**.
3. Nhấn biểu tượng menu **⋮** ở góc trên bên phải → chọn **Cài đặt cho nhà phát triển (Developer settings)**.
4. Tích chọn **Nguồn không xác định (Unknown sources)**.
5. Kết nối điện thoại với màn hình xe — **AIRI-Auto** sẽ xuất hiện trong danh sách ứng dụng Android Auto.

*(English: Open Android Auto settings on your phone, tap **Version** 10 times to unlock **Developer settings**, open the top-right **⋮** menu → **Developer settings**, and enable **Unknown sources**.)*

---

## Cập Nhật Tự Động (OTA) / In-App OTA Updates

1. Khi xe đã đỗ an toàn, mở **AIRI-Auto** trên điện thoại → chọn tab **Hệ thống (System)** → mở mục **Cập nhật ứng dụng (App updates)**.
2. Nhấn **Kiểm tra cập nhật** → **Tải xuống** → **Cài đặt**.
3. Dữ liệu cá nhân (API key, hồ sơ tài xế, giọng nói, bộ nhớ, sao lưu) được giữ nguyên sau mỗi lần nâng cấp.
4. **Người dùng đang cài `ota-dev`**: Cài bản `v1.0.0` hiện ra trên kênh `ota-dev` để tự động chuyển sang kênh ổn định **`ota-stable`** mà không cần gỡ ứng dụng.
