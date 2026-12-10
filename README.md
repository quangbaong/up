# 5013 Patch Auto-Update (OTA) Template

Kho mẫu dùng để phát hành bản cập nhật tự động (OTA) cho các gói bản vá **`.5013`** trên app **5013 v3.2.22+**.

---

## Đường dẫn mẫu sẵn sàng dùng ngay

- **1 bản vá (`update.json`):**
  ```text
  https://raw.githubusercontent.com/quangbaong/up/main/update.json
  ```
- **Nhiều bản vá gộp chung 1 file (`feed.json`):**
  ```text
  https://raw.githubusercontent.com/quangbaong/up/main/feed.json
  ```
- **File `.5013` trên GitHub Releases:**
  ```text
  https://github.com/quangbaong/up/releases/download/v1.0.1/<TenBanVa>-v1.0.1.5013
  ```

> **Lưu ý:** Repo lưu `update.json` và Release phải ở chế độ **Public** để người dùng tải không cần đăng nhập. Nội dung bản vá bên trong `.5013` vẫn được mã hóa và có thể đặt mật khẩu / chế độ Riêng tư bình thường.

---

## Hướng dẫn nhanh cho Tác giả

### 1. Lần đầu tạo gói `.5013` (làm đúng 1 lần)
1. Trong app **5013** → tab **Đã cài** → bấm `+` → **Bản vá mới** (hoặc mở bản vá có sẵn của bạn → **Sửa**).
2. Bật **Tự động cập nhật**:
   - **Phiên bản:** `1.0.0`
   - **Link cập nhật:** `https://raw.githubusercontent.com/quangbaong/up/main/update.json`
     *(hoặc `.../feed.json` nếu bạn gom nhiều bản vá vào cùng 1 file)*.
3. Bấm **Xong** (app tự sinh cặp khóa **Ed25519** để ký chống giả mạo).
4. Thêm tệp vào thư mục làm việc → bấm **Xuất bản vá** (`.5013`) và gửi cho người dùng cài **1 lần duy nhất**.

### 2. Những lần ra bản cập nhật mới (`v1.0.1`, `v1.1.0`…)
1. Chỉnh sửa tệp ngay trong thư mục làm việc của bản vá trên máy tác giả.
2. Mở chi tiết bản vá → mục **Tự động cập nhật** → bấm **Xuất bản bản cập nhật**:
   - **Phiên bản:** nhập phiên bản mới (ví dụ `1.0.1`), `build` tự động tăng (`#2`, `#3`…).
   - **Ghi chú:** mô tả ngắn những thay đổi của bản mới.
   - **Link tải `.5013`:** điền link tải file sắp phát hành, ví dụ:
     ```text
     https://github.com/quangbaong/up/releases/download/v1.0.1/TenBanVa-v1.0.1.5013
     ```
     *(Hoặc dán thẳng link chia sẻ Google Drive `/file/d/<ID>/view?usp=sharing` — app tự chuẩn hóa sang link tải trực tiếp).*
   - **Link dự phòng (`mirrorURLs`, tuỳ chọn):** dán thêm link Google Drive / Dropbox / VPS khác để tự chuyển hướng nếu host chính lỗi hoặc hết quota.
3. Bấm **Tạo bản phát hành** → app tự đóng gói `.5013` mới + tính `sha256` + ký `signature` **Ed25519** vào `update.json`.
4. Đẩy lên GitHub:
   - **Bước 1:** Vào mục **Releases → Draft a new release** → tạo Tag `v1.0.1` → upload file `.5013` vừa xuất (tên file phải khớp chính xác link đã điền) → **Publish release**.
   - **Bước 2:** Mở `update.json` trên nhánh `main` → dán đè nội dung từ nút **Sao chép `update.json`** (hoặc tải đè file) → **Commit changes**.

---

## Kiểm tra tự động (GitHub Actions)

Workflow [`.github/workflows/validate-update-json.yml`](.github/workflows/validate-update-json.yml) tự động chạy mỗi khi bạn sửa `*.json` trên nhánh `main` để kiểm tra:
- JSON hợp lệ (không thiếu dấu phẩy/ngoặc),
- Đúng `schema: 1`, `packageID` chuẩn UUID, `build > 0`, `sha256` đủ 64 ký tự hex,
- Mọi link `downloadURL` và `mirrorURLs` đều dùng `https://`.

---

## Cấu trúc các trường trong `update.json`

| Trường | Bắt buộc | Mô tả |
|---|---|---|
| `schema` | Có | Luôn là `1`. |
| `packageID` | Có | UUID định danh bản vá (phải trùng với bản vá đã cài). |
| `version` | Có | Chuỗi phiên bản hiển thị (`"1.0.1"`). |
| `build` | Có | Số bản dựng nguyên dương tăng dần (`1` → `2` → `3`…). |
| `downloadURL` | Có | Link HTTPS tải `.5013` (hỗ trợ GitHub, Google Drive, Dropbox, R2, VPS…). |
| `sha256` | Có | Mã băm SHA-256 (64 ký tự hex thường) của file `.5013`. |
| `mirrorURLs` | Tuỳ chọn | Danh sách link HTTPS dự phòng tự động chuyển đổi khi host chính lỗi. |
| `changelog` | Tuỳ chọn | Ghi chú bản cập nhật hiển thị trong app. |
| `sizeBytes` | Tuỳ chọn | Dung lượng file theo byte để hiển thị tiến trình tải. |
| `minAppVersion` | Tuỳ chọn | Phiên bản app 5013 tối thiểu yêu cầu (ví dụ `"3.2.22"`). |
| `signature` | Tuỳ chọn* | Chữ ký Ed25519 (base64) do app tự ký khi bấm **Xuất bản bản cập nhật**. |
