# Khai báo sử dụng AI (AI Disclosure) — Lab 8a

- **Công cụ AI đã dùng:** Gemini (Antigravity)
- **Phần được AI hỗ trợ:**
  - Thiết lập cấu trúc dự án Gradle Kotlin DSL (`libs.versions.toml`, `app/build.gradle.kts`) đọc `GEMINI_API_KEY` từ `local.properties` qua `BuildConfig`.
  - Hỗ trợ triển khai kiến trúc MVVM (`ChatMessage`, `GeminiRepository`, `ChatViewModel`, `ChatAdapter`, `MainActivity`) và giao diện XML (`activity_main.xml`, `item_chat_message.xml`, `strings.xml`) theo đúng hướng dẫn trong tài liệu Lab 8a.
  - Hỗ trợ chọn model `gemini-2.5-flash` (miễn phí trên Google AI Studio Free Tier) và sửa lỗi package name giữa `AndroidManifest.xml` với các file Kotlin (`vn.edu.vlsc.lab8a`).
  - Hỗ trợ build APK, chạy kiểm thử trên Emulator `Pixel_7a`, chụp ảnh màn hình và kiểm tra bảo mật Git.
- **Phần tự thực hiện và kiểm chứng:**
  - Kiểm tra lại toàn bộ mã nguồn, đảm bảo không hardcode chuỗi hiển thị, không dùng `findViewById` hay Jetpack Compose, không để lộ `GEMINI_API_KEY` hoặc `local.properties` khi đẩy lên GitHub.
  - Cấu hình `GEMINI_API_KEY` cá nhân trong `local.properties` và kiểm thử hỏi đáp thực tế với Gemini API.
- **Cam kết:** Tôi đã đọc, hiểu và kiểm tra lại mọi đoạn code trước khi nộp.
