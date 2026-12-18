# VLSC AI Chatbot — Lab 8a

- **Sinh viên:** Vũ Nguyễn Đức Trí — **MSSV:** 2500115657
- **Package:** `vn.edu.vlsc.lab8a`
- **Công nghệ:** Kotlin, ViewBinding, Material 3, RecyclerView (`ListAdapter` + `DiffUtil`), MVVM (`ViewModel`, `StateFlow`), Coroutines (`Dispatchers.IO`, `viewModelScope`), Google Gemini API (`Generative AI SDK for Android` — model `gemini-2.5-flash` miễn phí trên Google AI Studio Free Tier).

## Ảnh chụp màn hình

![Màn hình chat](screenshots/chat.png)

## Cách cấu hình & chạy ứng dụng

1. Truy cập [Google AI Studio](https://aistudio.google.com), đăng nhập và chọn **Get API key → Create API key**.
2. Mở file `local.properties` ở thư mục gốc dự án (file này đã nằm trong `.gitignore`, **không commit** lên GitHub) và thêm dòng sau:
   ```properties
   GEMINI_API_KEY=DAN_API_KEY_CUA_BAN_VAO_DAY
   ```
   *(Lưu ý: không có khoảng trắng trước/sau dấu `=`, không dùng dấu nháy kép hoặc nháy đơn bao quanh key).*
3. Mở dự án trong **Android Studio**, chọn **Sync Project with Gradle Files** → **Build → Rebuild Project**.
4. Nhấn **Run** (hoặc chạy `.\gradlew.bat assembleDebug`) trên Emulator hoặc thiết bị Android thật có kết nối Internet.
