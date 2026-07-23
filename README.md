# VF3 Dex Open Dashboard v2.4

Bản sửa ổn định hơn để build trên GitHub Actions.

Thay đổi chính:

- Giữ cam lùi có guide line điều hướng.
- Giữ chỉnh độ rộng line, độ cong line, vị trí line lên/xuống.
- Lưu cấu hình line riêng theo từng xe, ví dụ VF 3 có cấu hình riêng.
- Bỏ CameraX/AndroidX để tránh lỗi phụ thuộc khi build.
- Dùng camera sau Android cơ bản để giảm lỗi workflow.
- Workflow tự tìm APK, copy ra apk-output rồi upload artifact.

Chức năng chính:

- Dashboard 3D ô tô
- Chọn xe / nhập tên xe
- Đổi màu xe
- GPS speed, tọa độ, hướng, độ chính xác
- Màn app / cam lùi
- Cam lùi có guide line
- Bản quyền: Kim Ngọc Minh Trí • Hàm Giang, Vĩnh Long

Lưu ý:
- Cam lùi dùng camera sau của điện thoại/tablet Android.
- Guide line là đường tham khảo, cần tự căn theo camera thực tế.
