# 5013 Patch Auto-Update (OTA) Template

**[🇻🇳 Tiếng Việt](#-tiếng-việt)** · **[🇺🇸 English](#-english)**

Template repository for hosting automatic over-the-air (OTA) updates for **`.5013`** patch packages on **5013 v3.2.22+**.

---

## 🇻🇳 Tiếng Việt

Kho mẫu này hướng dẫn **tác giả bản vá `.5013`** thiết lập tính năng **Tự động cập nhật (OTA)** để mỗi khi ra bản sửa lỗi hoặc bản mod mới, **không cần gửi lại file `.5013`** cho người dùng.

### 1. Đường dẫn mẫu có sẵn trong repo
- **1 bản vá (`update.json`):**
  ```text
  https://raw.githubusercontent.com/quangbaong/up/main/update.json
  ```
- **Nhiều bản vá gộp chung 1 file (`feed.json`):**
  ```text
  https://raw.githubusercontent.com/quangbaong/up/main/feed.json
  ```
- **Link tải `.5013` trên GitHub Releases:**
  ```text
  https://github.com/quangbaong/up/releases/download/v1.0.1/<TenBanVa>-v1.0.1.5013
  ```

> **Hỗ trợ mọi dịch vụ lưu trữ HTTPS công khai:** GitHub Releases (khuyên dùng — miễn phí, file tới 2 GB, không giới hạn băng thông), **Google Drive**, Dropbox, Cloudflare R2 hoặc VPS riêng.
>
> **Lưu ý bảo mật:** Repo/link chứa `update.json` và `.5013` phải để **Công khai (Public)** để app tải không cần đăng nhập. Nội dung bên trong `.5013` vẫn được mã hóa hoàn toàn và vẫn dùng được **Mật khẩu** + chế độ **Riêng tư** bình thường.

---

### 2. Hướng dẫn cho Tác giả (Cách khuyên dùng: `update.json`)

#### Bước A — Tạo bản vá lần đầu (chỉ làm đúng 1 lần)
1. Fork repo này (hoặc tạo 1 repo GitHub **Public** mới của bạn).
2. Mở app **5013** → tab **Đã cài** → bấm `+` → **Bản vá mới** *(hoặc mở bản vá cũ của bạn → **Sửa**)*.
3. Kéo xuống mục **Tự động cập nhật** → bật **Bật tự động cập nhật**:
   - **Phiên bản:** nhập `1.0.0`.
   - **Link cập nhật:** dán link cố định tới `update.json` của bạn, ví dụ:
     ```text
     https://raw.githubusercontent.com/<user>/<repo>/main/update.json
     ```
     *(Nếu dùng chung 1 file cho nhiều bản vá thì trỏ tới `.../feed.json` — app tự nhận diện theo `packageID`.)*
4. Bấm **Xong**. App tự sinh cặp khóa **Ed25519** (khóa bí mật lưu trong Keychain trên máy bạn, khóa công khai gắn vào gói `.5013` để chống giả mạo).
5. Thêm tệp mod vào thư mục làm việc → bấm **Xuất bản vá** và gửi file `.5013` đó cho người dùng **đúng 1 lần đầu tiên**.

#### Bước B — Phát hành bản cập nhật mới (`1.0.1`, `1.1.0`…)
1. Sửa / thay tệp mod ngay trong **Thư mục làm việc** của bản vá trên máy bạn.
2. Mở chi tiết bản vá → kéo xuống mục **Tự động cập nhật** → bấm **Xuất bản bản cập nhật**:
   - **Phiên bản:** app tự gợi ý tăng lên (ví dụ `1.0.1`), `build` tự động tăng `#2`, `#3`…
   - **Ghi chú cập nhật:** ghi ngắn gọn thay đổi của bản mới.
   - **Link `update.json`:** app tự điền sẵn link cũ.
   - **Link tải `.5013`:**
     - **Nếu dùng GitHub Releases:** điền sẵn theo tên file app sẽ xuất (`<TênBảnVá>-v<PhiênBản>.5013`, khoảng trắng đổi thành `_`):
       ```text
       https://github.com/<user>/<repo>/releases/download/v1.0.1/TenBanVa-v1.0.1.5013
       ```
     - **Nếu dùng Google Drive:** tải file `.5013` mới lên Drive → bật **"Bất kỳ ai có đường liên kết"** → dán thẳng link chia sẻ `/file/d/<ID>/view?usp=sharing` (app 5013 tự chuyển sang link tải trực tiếp `drive.usercontent.google.com/...&confirm=t`).
   - **Link dự phòng (`mirrorURLs`, tuỳ chọn):** dán thêm 1–2 link phụ (GitHub / Drive / Dropbox / VPS) cách nhau bởi dấu phẩy hoặc xuống dòng — nếu link chính lỗi hoặc Google Drive hết quota, app tự nhảy sang link dự phòng.
3. Bấm **Tạo bản phát hành** → app tự đóng gói `.5013` mới + tính `sha256` + ký chữ ký **Ed25519** vào `update.json`.
4. Đẩy lên nơi lưu trữ:
   - **Với GitHub:**
     1. Vào **Releases → Draft a new release** → đặt Tag trùng khớp (ví dụ `v1.0.1`) → tải file `.5013` vừa xuất lên → **Publish release**.
     2. Mở `update.json` trên nhánh `main` → bấm **Sao chép `update.json`** trong app dán đè vào → **Commit changes**.
   - **Với Google Drive:**
     - File `update.json` chỉ vài trăm byte: bấm chuột phải vào `update.json` trên Drive → **Thông tin tệp → Quản lý phiên bản → Tải lên phiên bản mới** để **giữ nguyên link cũ mãi mãi**.

#### Cách nhanh (Link thẳng `.5013`, không cần `update.json`)
- Ở **Bước A**, dán thẳng link kết thúc bằng `.5013` trên VPS / R2 / Dropbox / GitHub Raw (ví dụ `https://domain.com/mod.5013`).
- Mỗi lần cập nhật chỉ cần up đè file `.5013` lên đúng URL đó. App dùng `HEAD` (`ETag` / `Last-Modified` / dung lượng) để phát hiện bản mới. *(Không có changelog, không có mirror và không dùng được link Google Drive dạng `/file/d/.../view`.)*

---

### 3. Hướng dẫn cho Người dùng thường
1. Cài file `.5013` lần đầu như bình thường.
2. Trong tab **Đã cài**, kéo xuống để làm mới (hoặc bấm menu góc trên phải → **Kiểm tra cập nhật bản vá**).
3. Bản vá có bản mới sẽ hiện badge xanh **`Có bản mới`** / **`v1.0.1`**.
4. Mở chi tiết bản vá → bấm **Cập nhật & Áp dụng lại** (nếu đang bật bản vá) hoặc **Tải bản cập nhật**:
   - App tự kiểm tra chữ ký **Ed25519**, kiểm tra **SHA-256**, chặn hạ cấp bản cũ và bật cảnh báo xác nhận nếu bản mới mở rộng sang ứng dụng (Bundle ID) khác.

---

### 4. Bảng các trường trong `update.json`

| Trường | Bắt buộc | Mô tả |
|---|---|---|
| `schema` | Có | Luôn là `1`. |
| `packageID` | Có | UUID định danh gói `.5013` (phải trùng bản đã cài). |
| `version` | Có | Chuỗi phiên bản hiển thị (`"1.0.1"`). |
| `build` | Có | Số bản dựng nguyên dương tăng dần (`1` → `2` → `3`…). |
| `downloadURL` | Có | Link HTTPS tải `.5013` (GitHub, Google Drive, Dropbox, R2, VPS…). |
| `sha256` | Có | Mã SHA-256 (64 ký tự hex thường) của file `.5013`. |
| `mirrorURLs` | Tuỳ chọn | Danh sách link HTTPS dự phòng khi link chính lỗi / hết quota. |
| `changelog` | Tuỳ chọn | Ghi chú thay đổi hiển thị trong app. |
| `sizeBytes` | Tuỳ chọn | Dung lượng file (byte) để hiện dung lượng & thanh tiến trình. |
| `minAppVersion` | Tuỳ chọn | Phiên bản app 5013 tối thiểu yêu cầu (ví dụ `"3.2.22"`). |
| `signature` | Tuỳ chọn* | Chữ ký Ed25519 (base64) do app tự ký (*bắt buộc nếu gói gốc có gắn `updatePublicKey`*). |

> Workflow [`.github/workflows/validate-update-json.yml`](.github/workflows/validate-update-json.yml) sẽ tự động kiểm tra lỗi cú pháp JSON, UUID, `sha256` và HTTPS mỗi khi bạn chỉnh sửa `*.json` trên nhánh `main`.

---
---

## 🇺🇸 English

This template repository shows **`.5013` patch authors** how to enable **Over-The-Air (OTA) Auto-Update** so you never need to resend `.5013` files to users whenever you release fixes or new assets.

### 1. Ready-to-Use Template URLs
- **Single patch (`update.json`):**
  ```text
  https://raw.githubusercontent.com/quangbaong/up/main/update.json
  ```
- **Multi-patch feed (`feed.json`):**
  ```text
  https://raw.githubusercontent.com/quangbaong/up/main/feed.json
  ```
- **`.5013` binary on GitHub Releases:**
  ```text
  https://github.com/quangbaong/up/releases/download/v1.0.1/<PatchName>-v1.0.1.5013
  ```

> **Works with any public HTTPS host:** GitHub Releases (recommended — free, up to 2 GB per file, no bandwidth quota), **Google Drive**, Dropbox, Cloudflare R2, or your own VPS.
>
> **Privacy note:** The host serving `update.json` and `.5013` must be **Public** so users can download without signing in. Your patch contents remain encrypted inside `.5013`, and both **Password protection** and **Private patch** mode work as usual.

---

### 2. Author Guide (Recommended: `update.json` Mode)

#### Step A — Initial Setup (One Time Only)
1. Fork this repository (or create your own **Public** GitHub repository).
2. In **5013** → **Installed** tab → tap `+` → **New Patch** *(or open your existing author patch → **Edit**)*.
3. Scroll to **Auto-Update** → turn on **Enable Auto-Update**:
   - **Version:** enter `1.0.0`.
   - **Update URL:** paste the permanent URL to your `update.json`, e.g.:
     ```text
     https://raw.githubusercontent.com/<user>/<repo>/main/update.json
     ```
     *(Use `.../feed.json` if hosting multiple patches in one file — 5013 automatically matches by `packageID`.)*
4. Tap **Done**. 5013 generates an **Ed25519** signing key pair (private key stored in your device Keychain, public key embedded inside `.5013`).
5. Add your mod files to the workspace → **Export Patch** and share the `.5013` file with users **once**.

#### Step B — Publishing an Update (`1.0.1`, `1.1.0`…)
1. Edit or replace files inside the patch's **Workspace** on your device.
2. Open the patch details → **Auto-Update** → tap **Publish Update**:
   - **Version:** auto-incremented (e.g. `1.0.1`), while `build` automatically increments (`#2`, `#3`…).
   - **Changelog:** brief release notes shown to users.
   - **Manifest URL:** pre-filled with your `update.json` URL.
   - **Download URL (`.5013`):**
     - **GitHub Releases:** enter the deterministic release asset URL (`<PatchName>-v<Version>.5013`, spaces replaced with `_`):
       ```text
       https://github.com/<user>/<repo>/releases/download/v1.0.1/MyPatch-v1.0.1.5013
       ```
     - **Google Drive:** upload the `.5013` file → set sharing to **"Anyone with the link"** → paste the standard `/file/d/<ID>/view?usp=sharing` link directly (5013 automatically normalizes it to `drive.usercontent.google.com/download?id=...&export=download&confirm=t`).
   - **Mirror URLs (`mirrorURLs`, optional):** comma- or newline-separated fallback HTTPS links (GitHub / Drive / Dropbox / VPS). If the primary host fails or hits Google Drive's quota page, 5013 automatically fails over to mirrors.
3. Tap **Build Release** → 5013 packages the updated `.5013`, computes `sha256`, and signs `update.json` with **Ed25519**.
4. Upload the two outputs:
   - **On GitHub:**
     1. Go to **Releases → Draft a new release** → create matching Tag (e.g. `v1.0.1`) → attach the exported `.5013` file (exact filename match) → **Publish release**.
     2. Overwrite `update.json` on `main` using **Copy `update.json`** (or upload the file) → **Commit changes**.
   - **On Google Drive:**
     - Right-click your existing `update.json` → **File information → Manage versions → Upload new version** so the `update.json` share link **never changes**.

#### Quick Mode (Direct `.5013` URL, No `update.json`)
- In **Step A**, paste a direct HTTPS URL ending in `.5013` (VPS / Cloudflare R2 / Dropbox / GitHub Raw, e.g. `https://example.com/mod.5013`).
- Overwrite the file at that exact URL whenever you release an update. 5013 checks `HEAD` (`ETag` / `Last-Modified` / `Content-Length`) to detect changes. *(No changelog or mirror failover; Google Drive `/file/d/.../view` links require `update.json` mode.)*

---

### 3. End-User Guide
1. Import and apply the `.5013` package once as usual.
2. In the **Installed** tab, pull down to refresh (or open the top-right menu → **Check Patch Updates**).
3. Patches with a new release show a green **`Update`** / **`v1.0.1`** badge.
4. Open the patch → tap **Update & Re-Apply** (when currently applied) or **Download Update**:
   - 5013 verifies the author's **Ed25519** signature and **SHA-256** hash, blocks build downgrades, and prompts for confirmation if an update attempts to add new target app Bundle IDs.

---

### 4. `update.json` Field Reference

| Field | Required | Description |
|---|---|---|
| `schema` | Yes | Always `1`. |
| `packageID` | Yes | Patch UUID (must match the installed `.5013`). |
| `version` | Yes | Human-readable version string (`"1.0.1"`). |
| `build` | Yes | Monotonically increasing integer (`1`, `2`, `3`…). |
| `downloadURL` | Yes | Public HTTPS URL to the `.5013` file (GitHub, Google Drive, Dropbox, R2, VPS…). |
| `sha256` | Yes | 64-character lowercase hex SHA-256 digest of the `.5013` file. |
| `mirrorURLs` | Optional | Fallback HTTPS URLs tried automatically on network/quota failure. |
| `changelog` | Optional | Release notes displayed in the patch detail view. |
| `sizeBytes` | Optional | File size in bytes for display and download progress. |
| `minAppVersion` | Optional | Minimum required 5013 app version (e.g. `"3.2.22"`). |
| `signature` | Optional* | Base64 Ed25519 signature generated by **Publish Update** (*required when the installed patch carries `updatePublicKey`*). |

> The included GitHub Action [`.github/workflows/validate-update-json.yml`](.github/workflows/validate-update-json.yml) automatically validates JSON syntax, UUID format, 64-hex `sha256`, and `https://` URLs on every push to `main`.
