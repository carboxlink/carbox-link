# 🚗 CarBox Link — iPhone / Phone Web Remote for Android AI Box

**Turn your phone into a zero-install wireless remote, touchpad, navigation sender, split-screen controller, and Wi-Fi music uploader for any Android AI Box (CarlinKit Tbox, Ottocast, Binize, Vietmap BS10, Zestech, etc.).**

> Perfect for non-touchscreen cars (Mazda CX-30, Mazda 3, CX-5, BMW, Audi, Lexus...) — no App Store install needed! Just open `http://carbox.local:8080` in Safari or Chrome.
>
> 🎬 **Watch Live Demo on Mazda CX-30 (YouTube):** https://youtu.be/xJhycn7NZco
> 💬 **Need setup help or have feature requests?** Join [**r/CarBoxLink**](https://www.reddit.com/r/CarBoxLink) or [**Telegram Community (@CarBoxLinkGroup)**](https://t.me/CarBoxLinkGroup)!

### 📸 Real In-Car Photos (Mazda CX-30 Non-Touchscreen + iPhone)

| Wireless Touchpad in Cockpit | 1-Tap Split Screen | Offline Music (693 Tracks) & SmartTube |
| :---: | :---: | :---: |
| ![Wireless Touchpad on Mazda CX-30](01_cx30_cockpit_touchpad.jpg) | ![1-Tap Split Screen on Mazda CX-30](05_cx30_split_screen.jpg) | ![Offline Music and SmartTube Remote](04_cx30_music_smarttube.jpg) |

### 📱 v1.1.7 Interface Preview (Box Setup • Remote Keyboard • Auto Workflows)

| Android Box Quick Setup (QR + Auto-Start) | Phone Remote (60Hz Touchpad + Keyboard) | Dedicated Auto Tab (Morning / Evening Workflows) |
| :---: | :---: | :---: |
| ![CarBox Link Box Setup UI](v117_box_setup_en.png) | ![CarBox Link Phone Remote UI](v117_remote_en.png) | ![CarBox Link Auto Workflows UI](v117_auto_en.png) |

---

## 💡 Why CarBox Link?

- **Why an Android AI Box instead of Wireless CarPlay / Android Auto?**
  Running Wireless CarPlay / Android Auto on long trips makes your phone **run hot and drain battery fast**, and restricts you from full Android apps (YouTube, true split-screen, offline FLAC/MP3 libraries). An Android AI Box handles all the heavy lifting on the car screen while your phone stays cool.
- **The Problem with AI Boxes in Real Cars:**
  Even when an AI Box connects to your car screen, **non-touchscreen cars** (Mazda rotary knob, Lexus/Acura trackpad, BMW/Audi dials) can't easily tap, scroll, or type in full Android apps — forcing people to buy clunky Bluetooth air-mice or mini keyboards.
- **The CarBox Link Solution (100% Free & 100% Offline):**
  No extra mouse to buy and no phone app to install! Your Box simply creates a **local Wi-Fi hotspot** (zero SIM/mobile data required), and your phone becomes an instant wireless touchpad, 1-tap navigation sender, split-screen controller, and music remote in Safari/Chrome.

---

## ✨ Key Features

- **🧭 1-Tap Car Navigation**: Send addresses or Google Maps share links directly to **Google Maps**, **Waze**, **VIETMAP LIVE**, or **Navitel** with hands-free auto-start.
- **🖱️ Large Virtual Touchpad + Double-Tap Drag**: Smooth wireless mouse cursor + double-tap & hold to pan maps or scroll pages, plus draggable Floating Home Ball.
- **▣ 1-Tap Split Screen**: Launch any 2 apps side-by-side (`30/70`, `50/50`, `70/30`), swap left/right, and save favorite combos.
- **⚡ Boot Workflow Builder**: Automate multi-step sequences on car ignition (`Wait` → `Open Maps / Split Combo` → `Play Music` → `Home` / `Hotspot`) with 1-tap **Test Now**.
- **🎵 Offline Music Player & Wi-Fi Upload**: Built-in MP3/FLAC/M4A player with **steering-wheel media controls**, folder repeat/shuffle, and drag-and-drop Wi-Fi music upload from PC/phone.
- **🎬 Instant YouTube Playback**: Search and play directly on SmartTube, NewPipe, or YouTube.
- **🌐 Bilingual (`EN / VI`)**: Automatically matches your phone and Box language.
- **🔒 100% Offline & Privacy-First**: Zero GPS tracking, zero personal data collected. Works completely offline over your car's local Wi-Fi / Hotspot.

---

## 📥 Download & Install

1. Download **`CarBox-Link-vX.Y.Z.apk`** from the [**Releases**](../../releases) page.
2. Install the APK on your Android AI Box.
   - **⚠️ Note on Google Play Protect ("Unsafe app blocked")**: Because this APK is sideloaded outside Google Play and uses Android Accessibility for the virtual mouse, Play Protect may warn or block it:
     - Tap **`More details ∨` → `Install anyway`** (or **`Scan app` → `Install anyway`**).
     - *If your Box hides "Install anyway"*: open **Google Play Store → Profile icon (top-right) → Play Protect → ⚙️ Settings → temporarily turn OFF "Scan apps with Play Protect"**, install the APK, then turn Play Protect back ON *(or install via `adb install -r CarBox-Link-vX.Y.Z.apk`)*.
3. Open **CarBox Link** once on the Box and complete the **3-step Quick Setup**:
   - **Step 1**: Enable **Accessibility** *(if grayed out on Android 13–15, tap **`🔓 Grayed out?`** → tap **`⋮`** top-right → **Allow restricted settings** → return to Step 1)*.
   - **Step 2**: Tap **Allow Background Run** & disable **Pause app activity if unused** (keeps the background service running reliably).
   - **Step 3** *(Optional)*: Enable Notification Access to display Spotify/YouTube song titles.
4. Connect your phone and Box to the same Wi-Fi (Box Hotspot, iPhone Personal Hotspot, or car Wi-Fi), then open:
   **`http://carbox.local:8080`**
5. **📱 Pro Tip — Use It Like a Native Phone App (No App Store Needed!)**:
   - **iPhone (Safari)**: Open `http://carbox.local:8080` → tap the **Share** button (`⬆`) → tap **Add to Home Screen** → **Add**.
   - **Android (Chrome)**: Open `http://carbox.local:8080` → tap **`⋮`** (top-right) → tap **Add to Home screen** → **Add**.
   - Now you have a **1-tap full-screen CarBox Link icon** right on your phone's home screen!

---

## 🇻🇳 Hướng dẫn cài đặt nhanh (Tiếng Việt)

1. Tải file **`CarBox-Link-vX.Y.Z.apk`** ở mục [**Releases**](../../releases) và cài đặt lên Android Box.
   - **⚠️ Lưu ý cảnh báo Google Play Protect (*"Ứng dụng không an toàn bị chặn"*)**: Vì là file APK cài ngoài CH Play có quyền Trợ năng điều khiển chuột ảo, Google Play Protect có thể hiện cảnh báo:
     - Bấm **`Chi tiết khác ∨` → `Vẫn cài đặt`** (`More details` → `Install anyway`).
     - *Nếu Box bị ẩn nút "Vẫn cài đặt"*: mở **CH Play → Avatar góc trên phải → Play Protect → ⚙️ Cài đặt → tắt tạm "Quét ứng dụng bằng Play Protect"**, cài xong file APK rồi bật lại bình thường *(hoặc cài qua máy tính bằng `adb install -r CarBox-Link-vX.Y.Z.apk`)*.
2. Mở ứng dụng **CarBox Link** trên màn hình xe 1 lần duy nhất và bấm theo **3 bước trên màn hình**:
   - **Bước 1**: Bật **Trợ năng** *(nếu nút bị mờ trên Android 13–15, bấm **`🔓 Bị mờ?`** → dấu **`⋮`** góc trên phải → **Cho phép cài đặt bị hạn chế** → quay lại bật Bước 1)*.
   - **Bước 2**: Cho phép chạy nền & tắt *Tự thu hồi quyền*.
   - **Bước 3** *(Tùy chọn)*: Bật đọc tên bài hát Spotify/YouTube.
3. Nối điện thoại và Box chung Wi-Fi, mở trình duyệt Safari/Chrome truy cập:
   **`http://carbox.local:8080`**
4. **📱 Mẹo hay — Ghim ra màn hình chính dùng y hệt App thật (không cần App Store!)**:
   - **iPhone (Safari)**: Bấm nút **Chia sẻ (`⬆`)** → chọn **Thêm vào MH chính (Add to Home Screen)** → **Thêm**.
   - **Android (Chrome)**: Bấm dấu **`⋮`** góc trên phải → chọn **Thêm vào màn hình chính** → **Thêm**.
   - Từ nay mở xe lên chỉ cần bấm **1 chạm vào biểu tượng CarBox Link** trên màn hình chính điện thoại (toàn màn hình, mượt như app cài sẵn)!

<details>
<summary>🛠️ <b>Troubleshooting / Optional ADB Fixes</b> (Only if your AI Box blocks or revokes Accessibility)</summary>

Most Android AI Boxes work right out of the box with the 3-step setup above. However, some Android 13–15 Box firmwares hide the `⋮` *Allow restricted settings* menu or aggressively revoke Accessibility / kill background services.

If you have a PC/Mac with ADB (or Wireless ADB on the Box), you can run these standard Android commands once:

```bash
# 1. Unlock "Restricted Settings" (if Android 13-15 grays out Accessibility and hides the ⋮ menu)
adb shell appops set com.mazda.cx30.remote ACCESS_RESTRICTED_SETTINGS allow

# 2. Prevent Android from auto-revoking permissions or putting the service to sleep
adb shell appops set com.mazda.cx30.remote AUTO_REVOKE_PERMISSIONS_IF_UNUSED ignore
adb shell dumpsys deviceidle whitelist +com.mazda.cx30.remote

# 3. Auto-restore Accessibility on every car boot (built-in self-healing watchdog!)
# Grants WRITE_SECURE_SETTINGS so CarBox Link automatically re-enables Accessibility if your Box ROM clears it on reboot.
adb shell pm grant com.mazda.cx30.remote android.permission.WRITE_SECURE_SETTINGS

# 4. (Optional) Enable CarBox Link Accessibility Service immediately via ADB
# Note: Only run this if you cannot toggle it in Settings (overwrites other enabled accessibility services).
adb shell settings put secure enabled_accessibility_services com.mazda.cx30.remote/com.mazda.cx30.remote.RemoteAccessibilityService
adb shell settings put secure accessibility_enabled 1
```

> **🇻🇳 Ghi chú Tiếng Việt:** Chỉ cần dùng các lệnh ADB trên nếu ROM Android Box của bạn bị ẩn dấu `⋮` (*Cho phép cài đặt bị hạn chế*) trên Android 13–15, không bật được nút Trợ năng, hoặc ROM tự tắt Trợ năng mỗi lần khởi động lại xe (lệnh số **3** sẽ kích hoạt cơ chế **tự khôi phục Trợ năng tích hợp sẵn** trong CarBox Link sau mỗi lần nổ máy).

</details>

---

## 👑 Free vs. Pro

- **Free**: 100% of all features unlocked forever! Includes a brief optional support reminder when reopening the remote.
- **Pro (One-time lifetime unlock per Box)**: Permanently removes the reminder. Completely offline (one-way license verification at most once every 7 days — zero personal data sent).
- **Get a Pro License Key**:
  - 🌍 **Global ($5 lifetime)**: Support via [**Ko-fi (ko-fi.com/carboxlink)**](https://ko-fi.com/carboxlink) or message [**@CarBoxLinkBot**](https://t.me/CarBoxLinkBot) with your 8-character **Box ID**.
  - 🇻🇳 **Việt Nam (99.000đ trọn đời)**: Copy **Mã Box** trong mục `👑 Pro` rồi nhắn [**💬 Messenger**](https://m.me/61596766269149) hoặc [**✈️ Telegram Bot (@CarBoxLinkBot)**](https://t.me/CarBoxLinkBot) để kích hoạt!
- **Support & Community / Hỗ trợ & Cộng đồng**: [**💬 Telegram Group (@CarBoxLinkGroup)**](https://t.me/CarBoxLinkGroup) • [**🟠 Reddit (r/CarBoxLink)**](https://www.reddit.com/r/CarBoxLink) • [**💬 Messenger**](https://m.me/61596766269149) • [**📘 Facebook Fanpage**](https://www.facebook.com/profile.php?id=61596766269149) • [**GitHub Issues**](../../issues)
