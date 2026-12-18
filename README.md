# VLSC AI Chatbot — Lab 8a

- **Môn học**: Phát triển Ứng dụng Di động Tích hợp AI (VLSC)
- **Sinh viên**: Nguyễn Ngọc Tiến
- **MSSV**: 2500113793
- **Lớp / Tên Project**: `vn.edu.vlsc.lab8a` (Lab 8a: VLSC AI Chatbot)
- **Công nghệ sử dụng**:
  - **Ngôn ngữ**: Kotlin (Android SDK API 24+)
  - **Kiến trúc**: MVVM (Model - View - ViewModel) + Repository Pattern
  - **Generative AI**: Google Gemini API (`com.google.ai.client.generativeai`)
  - **Xử lý bất đồng bộ**: Kotlin Coroutines + `StateFlow` + `viewModelScope`
  - **Giao diện & UI**: ViewBinding, Material Design 3, RecyclerView (`ListAdapter` + `DiffUtil`), Edge-to-Edge (`WindowInsetsCompat`)
  - **Bảo mật**: Gradle BuildConfig + `local.properties` (bảo vệ API Key khỏi Git)

---

## 📷 Ảnh chụp màn hình minh chứng kết quả

![kquaAI.jpg](kquaAI.jpg)

## ⚙️ Hướng dẫn Cấu hình & Chạy dự án

1. **Lấy API Key**:
   - Truy cập [Google AI Studio](https://aistudio.google.com/) và tạo **Gemini API Key**.
2. **Cấu hình Key cục bộ**:
   - Mở file `local.properties` ở thư mục gốc project (file này đã được chặn bởi `.gitignore`).
   - Thêm dòng khai báo API Key:
     ```properties
     GEMINI_API_KEY=DÁN_API_KEY_CỦA_BẠN_VÀO_ĐÂY
     ```
3. **Build & Sync**:
   - Chọn **Sync Project with Gradle Files** trong Android Studio.
   - Nhấn **Run** (`Shift + F10`) để chạy ứng dụng trên Emulator hoặc thiết bị thật.
