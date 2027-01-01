# UIT – Một đời sinh viên | Android

## Build APK bằng GitHub Actions
1. Tạo repository GitHub mới.
2. Giải nén ZIP này và upload toàn bộ nội dung bên trong lên repository.
3. Push lên nhánh `main` (hoặc `master`).
4. Mở tab **Actions** → workflow **Build Android APK**.
5. Chờ workflow hoàn tất, mở lần chạy thành công.
6. Tải artifact **UIT-Mot-Doi-Sinh-Vien-APK**; giải nén để lấy `app-debug.apk`.

Nếu workflow chưa tự chạy: Actions → Build Android APK → Run workflow.

## Build thủ công trên máy tính
Yêu cầu Node.js 20, JDK 17 và Android SDK:
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## Các thay đổi
- Giữ nguyên gameplay, nhiệm vụ, mô hình, texture, ánh sáng, giao diện và nội dung game.
- Khi ứng dụng ở nền, vòng lặp bỏ qua cập nhật scene/render để giảm tiêu thụ CPU/GPU.
- Bổ sung xử lý WebGL context lost/restored; khi GPU khôi phục context, trang tải lại và game dùng cơ chế save localStorage hiện có.
- Chặn autosave chạy khi app ở nền.
- Không thay đổi chất lượng đồ họa mặc định hoặc luật chơi.

## Lưu ý
Game gốc tải Three.js, FBXLoader, fflate và Google Fonts từ CDN HTTPS. Thiết bị cần Internet khi mở game lần đầu để tải các thư viện này. Artifact tạo bởi workflow là APK debug để cài thử, chưa phải bản release ký để phát hành Play Store.

## Ảnh đại diện
- Ảnh đại diện được thêm vào HUD trong game và mục **Điện thoại → Nhân vật → Hồ sơ**.
- Tệp ảnh: `www/assets/avatar.webp`.
- Muốn đổi ảnh sau này, thay tệp `avatar.webp` bằng ảnh khác và giữ nguyên tên tệp.


## Màn hình khởi động phong cách cinematic
- Đã thiết kế lại màn hình chờ theo hướng anime game cao cấp: nền xanh đêm, artwork avatar, nhận diện UIT, câu dẫn chuyện và thanh tiến trình.
- Có nút **Nghe lời chào**. Giọng đọc sử dụng Vietnamese text-to-speech của Android/WebView; chất giọng cụ thể tùy giọng tiếng Việt đã cài trên thiết bị, không nhúng/giả giọng diễn viên hay sao chép giọng thương hiệu.
- Trình duyệt di động chặn tự phát âm thanh, vì vậy người chơi cần chạm nút để nghe.
- Đây là màn hình khởi động khi mở game trong APK, không phải giao diện tải/cài đặt APK từ cửa hàng.
