<div align="center">

# Gemini Guard

**Giữ Gemini làm trợ lý mặc định trên Xiaomi HyperOS bản nội địa, không bị mất sau một thời gian.**

[![Download APK](https://img.shields.io/badge/Download-APK-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/minhdat5122010-dev/GeminiGuard/releases/latest)
[![Release](https://img.shields.io/github/v/release/minhdat5122010-dev/GeminiGuard?style=for-the-badge)](https://github.com/minhdat5122010-dev/GeminiGuard/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/minhdat5122010-dev/GeminiGuard/total?style=for-the-badge)](https://github.com/minhdat5122010-dev/GeminiGuard/releases)

[Video hướng dẫn](#-video-hướng-dẫn) · [Tải về](#-tải-về) · [Cài đặt](#-cài-đặt-4-bước) · [Tính năng](#-tính-năng) · [Câu hỏi thường gặp](#-câu-hỏi-thường-gặp) · [English](#-english)

</div>

---

## 🎬 Video hướng dẫn

▶️ **[Xem video hướng dẫn trên TikTok](https://www.tiktok.com/@dodut0512/video/7705754254736215304)** (tiếng Việt)

> Video hiện chỉ có **tiếng Việt**, chưa có phụ đề hoặc bản tiếng Anh. Người dùng tiếng Anh xem các bước viết bên dưới và phần [English](#-english).

## 📥 Tải về

1. Mở trang **[Releases](https://github.com/minhdat5122010-dev/GeminiGuard/releases/latest)**.
2. Ở mục **Assets**, bấm vào file `.apk` (ví dụ `GeminiGuard-4.1.apk`) để tải về.
3. Mở file vừa tải và cài đặt. Nếu máy hỏi, cho phép **cài ứng dụng từ nguồn này**.

> Cập nhật bản mới: **cài đè lên bản cũ, đừng gỡ app**. Gỡ app sẽ làm mất quyền ADB và bạn phải cấp lại.

## ✨ Tính năng

| | |
|---|---|
| **Giữ Gemini làm trợ lý** | Canh nền và tự khôi phục lại Google làm trợ lý mặc định mỗi khi HyperOS đổi lại. |
| **Tắt → bật lại Google** | Làm giống app Gemini Restore để nút nguồn gọi Google thay vì Mi AI. Tự chạy sau khi khởi động máy. |
| **Gọi Gemini khi Mi AI bật lên** | Nói "Xiao Ai", app nhận ra lớp phủ Mi AI, tự đóng nó rồi hiện Gemini. |
| **Chọn trợ lý đích** | Gemini hoặc ChatGPT. Có thể đặt ChatGPT làm trợ lý hệ thống nếu muốn. |
| **Thanh điều hướng AI** | Thanh nổi nhỏ: giữ để mở Circle to Search (MiCTS), chạm đúp để gọi trợ lý. |
| **Âm thanh và rung** | Phát âm thanh, rung nhẹ khi Gemini hiện lên. |
| **Phím tắt Trợ năng** | Ô trong Control Center và phím tắt khi giữ icon app, để tắt/bật Trợ năng nhanh trước khi dùng app ngân hàng, VNeID. |
| **Chẩn đoán** | Sao chép trạng thái và nhật ký gọi Mi AI để gửi khi cần hỗ trợ. |

Giao diện có tiếng Việt và tiếng Anh (đổi trong app: *Language / Ngôn ngữ*).

<!-- Thêm ảnh chụp màn hình: tạo thư mục docs/ rồi bỏ comment dòng dưới
<p align="center"><img src="docs/screenshot1.png" width="260"> <img src="docs/screenshot2.png" width="260"></p>
-->

## 📱 Yêu cầu

- Android 8.0 trở lên.
- Thiết kế và thử trên **Xiaomi HyperOS bản nội địa (Trung Quốc)**. Các ROM khác chưa được kiểm tra.
- Máy đã cài app **Google** (có Gemini) và dùng được.
- Một lần cấp quyền qua **ADB** (xem bên dưới). Có thể làm hoàn toàn trên điện thoại.

## 🛠 Cài đặt (4 bước)

### Bước 1: Cài APK
Tải và cài như phần [Tải về](#-tải-về).

### Bước 2: Cấp quyền `WRITE_SECURE_SETTINGS` (chỉ làm 1 lần)
Quyền này cho phép app đổi cài đặt trợ lý. Nó không thể cấp bằng giao diện thường, phải dùng ADB.

**Cách A: dùng máy tính**
```
adb shell pm grant com.gemini.guard android.permission.WRITE_SECURE_SETTINGS
```

**Cách B: chỉ dùng điện thoại (Android 11 trở lên, cần Wi-Fi)**
1. Vào *Cài đặt → Giới thiệu điện thoại*, bấm 7 lần vào số phiên bản để bật chế độ nhà phát triển.
2. Vào *Tùy chọn nhà phát triển* và bật:
   - **Gỡ lỗi qua USB**
   - **Gỡ lỗi USB (Cài đặt bảo mật)** (mục riêng của Xiaomi)
   - **Gỡ lỗi qua Wi-Fi**
3. Cài app **[LADB](https://github.com/tytydraco/LADB)**.
4. Trong *Gỡ lỗi qua Wi-Fi*, chọn **Ghép nối thiết bị bằng mã ghép nối**. Nhập mã 6 số và cổng vào LADB (dùng chế độ chia đôi màn hình nếu bảng mã bị mất).
5. Trong LADB, chạy:
   ```
   pm grant com.gemini.guard android.permission.WRITE_SECURE_SETTINGS
   ```

Không báo lỗi gì là thành công. Mở Gemini Guard, dòng quyền sẽ hiện **OK**.

### Bước 3: Cấp các quyền còn lại trong app
- **Hiển thị trên ứng dụng khác** (cho thanh điều hướng AI).
- **Tự khởi động** (để chạy lại sau khi khởi động máy).
- Tiết kiệm pin của app: chọn **Không hạn chế**.
- **Khóa app trong đa nhiệm**, nếu không HyperOS sẽ dừng app khi bạn vuốt đóng.

### Bước 4: Bật tính năng bạn cần
Mở app, bấm **Tắt → bật lại Google**, rồi thử giữ nút nguồn. Muốn gọi Gemini khi nói "Xiao Ai", bật mục **Gọi Gemini khi Mi AI bật lên**.

## 🔐 Quyền và quyền riêng tư

Ứng dụng **không xin quyền INTERNET**, nên không thể gửi dữ liệu ra ngoài.

| Quyền | Dùng để |
|---|---|
| `WRITE_SECURE_SETTINGS` | Đặt trợ lý mặc định, bật/tắt dịch vụ Trợ năng của chính app |
| Dịch vụ Trợ năng | Nhận ra khi lớp phủ Mi AI hiện lên, bấm Back / chạm để đóng nó. Chỉ xem cửa sổ của Mi AI và trợ lý đích |
| `SYSTEM_ALERT_WINDOW` | Vẽ thanh điều hướng AI nổi |
| `QUERY_ALL_PACKAGES` | Tìm app Google, ChatGPT, MiCTS đã cài |
| `KILL_BACKGROUND_PROCESSES` | Thử dừng tiến trình Mi AI chạy nền |
| `FOREGROUND_SERVICE`, `POST_NOTIFICATIONS` | Giữ dịch vụ canh nền chạy, hiện thông báo |
| `RECEIVE_BOOT_COMPLETED` | Tự chạy sau khi khởi động máy |
| `VIBRATE` | Rung nhẹ khi Gemini hiện lên |

## ❓ Câu hỏi thường gặp

<details>
<summary><b>Giữ nút nguồn vẫn ra Mi AI?</b></summary>

Bấm nút **Tắt → bật lại Google** trong app. Nếu hay bị lại sau khởi động, kiểm tra đã bật Tự khởi động và quyền ADB chưa.
</details>

<details>
<summary><b>Báo thiếu quyền, hoặc quyền bị mất?</b></summary>

Gỡ rồi cài lại app sẽ làm mất quyền ADB. Hãy cấp lại ở Bước 2, và lần sau luôn **cài đè**.
</details>

<details>
<summary><b>Dịch vụ Trợ năng bị tắt sau khi vuốt đóng app?</b></summary>

HyperOS tắt Trợ năng của app bị buộc dừng. Khóa app trong đa nhiệm. Khi đã cấp quyền ADB, app sẽ tự bật lại Trợ năng lúc bạn mở app.
</details>

<details>
<summary><b>App ngân hàng hoặc VNeID báo "rủi ro" khi Trợ năng đang bật?</b></summary>

Dùng ô **Trợ năng Gemini Guard** trong Control Center (hoặc nhấn giữ icon app, chọn *Bật/tắt Trợ năng*) để tắt **trước khi** mở app đó. Dùng xong bấm lại để bật. Các dịch vụ Trợ năng khác của bạn không bị ảnh hưởng, nhưng app ngân hàng vẫn có thể phát hiện chúng.
</details>

<details>
<summary><b>Không thấy ô trong Control Center?</b></summary>

Mở Control Center, bấm Chỉnh sửa, cuộn xuống mục **Phím nhanh ứng dụng**. Nếu vẫn không có, nhấn giữ icon app và dùng phím tắt *Bật/tắt Trợ năng*, có thể kéo ra màn hình chính.
</details>

<details>
<summary><b>Gọi "Xiao Ai" nhưng lớp phủ Mi AI vẫn nằm trên Gemini?</b></summary>

Trong thẻ *Gọi Gemini khi Mi AI bật lên*, bật chạm để đóng thanh Mi AI và chỉnh vị trí chạm. Bấm các nút **Học** để app nhận đúng cửa sổ giọng nói của Mi AI. Chưa được thì bấm *Sao chép trạng thái* trong app và gửi kèm khi báo lỗi.
</details>

<details>
<summary><b>Có khôi phục lại như ban đầu được không?</b></summary>

Gỡ app, rồi vào *Cài đặt → Ứng dụng mặc định → Trợ lý kỹ thuật số* để chọn lại trợ lý bạn muốn.
</details>

## 🧱 Tự build từ mã nguồn

Dự án dùng Kotlin và Gradle 8.9, JDK 17, `minSdk 26`, `targetSdk 34`.

```
gradle assembleDebug
```

APK nằm ở `app/build/outputs/apk/debug/app-debug.apk`. Repo cũng có sẵn workflow **GitHub Actions** để tự build: vào tab **Actions**, mở lần chạy mới nhất và tải artifact `GeminiGuard-apk`.

## ⚠️ Lưu ý

- Đây là dự án cá nhân, **không liên kết** với Google, Xiaomi hay OpenAI. Các tên thương hiệu thuộc về chủ sở hữu tương ứng.
- App đổi một số cài đặt hệ thống (trợ lý mặc định, nút nguồn). **Tự chịu rủi ro** khi sử dụng.
- Hành vi có thể thay đổi theo từng bản HyperOS.

## 🇬🇧 English

**Gemini Guard** keeps Gemini as the default assistant on Xiaomi HyperOS **China ROM** phones so it isn't silently reset, and can launch Gemini (or ChatGPT) when the Mi AI / Xiao Ai voice overlay appears.

**Video tutorial:** [TikTok](https://www.tiktok.com/@dodut0512/video/7705754254736215304) (Vietnamese only, no English version yet). The written steps below cover the same setup.

**Install**
1. Download the `.apk` from [Releases](https://github.com/minhdat5122010-dev/GeminiGuard/releases/latest) and install it. When updating, install **over** the old version, don't uninstall.
2. Grant the permission once (PC with ADB, or on-device with [LADB](https://github.com/tytydraco/LADB)):
   ```
   adb shell pm grant com.gemini.guard android.permission.WRITE_SECURE_SETTINGS
   ```
3. Open the app, grant overlay / autostart, set battery to *No restrictions*, lock the app in recents, then tap **Turn off → on again (Google)**.

The app has **no INTERNET permission**, so it cannot send data anywhere. It is unofficial and not affiliated with Google, Xiaomi or OpenAI. Use at your own risk.

---

<div align="center">

Nếu app hữu ích, hãy cho repo một ⭐ để ủng hộ.

</div>
