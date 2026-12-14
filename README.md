# Kiểm tra PMHĐ đã viết có khớp với PMKT

Trang hướng dẫn đối chiếu số liệu bán hàng giữa **phần mềm hóa đơn (PMHĐ)** và **phần mềm kế toán (PMKT)**, có sẵn prompt và nút **Sao chép**.

## Cấu trúc thư mục

```
├── index.html      # trang chính (CSS + JavaScript nằm trong file)
├── assets/         # 5 ảnh chụp màn hình dùng trong trang
├── .nojekyll       # báo GitHub Pages hiển thị file nguyên trạng
└── README.md       # tệp này
```

## Đưa lên GitHub Pages (cách làm trên web, không cần cài gì)

1. Vào https://github.com → bấm **New** để tạo repository mới, ví dụ tên `kiem-tra-pmhd-pmkt`, chọn **Public**, bấm **Create repository**.
2. Trong repo vừa tạo, bấm **uploading an existing file** (hoặc **Add file → Upload files**).
3. Mở thư mục này trên máy, chọn **toàn bộ bên trong** (`index.html`, thư mục `assets`, `.nojekyll`, `README.md`) rồi kéo thả vào trang. Bấm **Commit changes**.
4. Vào **Settings → Pages**. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**, **Branch: main**, thư mục **/ (root)**, bấm **Save**.
5. Chờ 1–2 phút. Trang sẽ có địa chỉ:
   `https://<tên-tài-khoản>.github.io/kiem-tra-pmhd-pmkt/`

> Lưu ý: thư mục `assets` phải nằm cạnh `index.html`, nếu không ảnh sẽ không hiện. Tên file `.nojekyll` bắt đầu bằng dấu chấm nên có thể bị ẩn trên máy; thiếu file này trang vẫn chạy bình thường.

## Cách dùng git (nếu bạn quen dòng lệnh)

```bash
cd kiem-tra-pmhd-pmkt
git init
git add .
git commit -m "Trang hướng dẫn kiểm tra PMHĐ - PMKT"
git branch -M main
git remote add origin https://github.com/<tên-tài-khoản>/kiem-tra-pmhd-pmkt.git
git push -u origin main
```

Sau đó làm tiếp bước 4 ở trên.

## Chỉnh sửa nội dung

- **Sửa chữ, sửa prompt:** mở `index.html`, tìm `<pre id="p1">` (nội dung prompt). Nút Sao chép sẽ chép đúng nội dung bạn đã sửa trong khung này.
- **Thay ảnh:** ghi đè file cùng tên trong `assets/`.
- Sau khi sửa và commit, GitHub Pages tự cập nhật sau khoảng 1 phút (nếu chưa thấy đổi, bấm Ctrl + F5).

## Ghi chú

- Nút Sao chép hoạt động trên địa chỉ `https://...github.io` và cả khi mở file trực tiếp bằng Chrome.
- Repo Private chỉ dùng được GitHub Pages với một số gói trả phí; tài khoản miễn phí nên để **Public**.
