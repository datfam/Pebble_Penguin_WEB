# pebblepenguin.xyz

Website tĩnh của Pebble Penguin: Focus Timer — trang giới thiệu, Help & Support, Privacy Policy, Terms of Use.
Không có bước build — HTML + một file CSS, không JavaScript (trừ một dòng trong `404.html`), không tải gì từ bên ngoài
(không font, CDN hay analytics). Deploy thẳng thư mục gốc lên GitHub Pages.

## Cấu trúc
- `index.html` — trang chủ: hero, 3 bước, 5 vùng biển, tính năng kèm ảnh màn hình, Free vs Pro (không ghi giá), cam kết riêng tư.
- `support/index.html` — FAQ (thẻ `details`) + email. Đây là “Support URL” trên App Store; app mở `/support/`.
- `privacy/index.html`, `terms/index.html` — app mở `https://pebblepenguin.xyz/privacy/` và `/terms/`.
- `404.html` — có một dòng script đặt `<base>` để ảnh/CSS vẫn đúng ở mọi độ sâu, cả trên `datfam.github.io/Pebble_Penguin_WEB/` lẫn domain gốc.
- `assets/css/site.css` — toàn bộ giao diện; màu lấy từ app (giấy kem, viền cocoa, đỏ khăn, biển đêm).
- `assets/img/` — icon (`favicon-32`, `icon-64`, `icon-180`, `icon-512`), `og.png` (ảnh khi chia sẻ link, 1200×630),
  `screens/` (ảnh chụp app, JPEG + WebP rộng 750px), `art/` (tranh Pip, kho báu, icon UI — PNG 256 màu; `hero-island` là cảnh màn hình tiêu đề).
- `CNAME` (`pebblepenguin.xyz`), `.nojekyll`, `robots.txt`, `sitemap.xml`.

Mọi link và đường dẫn ảnh đều là đường dẫn tương đối, nên web chạy được cả ở sub-path GitHub Pages lẫn domain gốc.
Chỉ `canonical`, `og:url`, `og:image` và sitemap ghi tuyệt đối `https://pebblepenguin.xyz/`.

## Xem thử
```bash
python3 -m http.server 8080
```
Mở http://localhost:8080.

## Cần sửa gì
- **Khi app lên App Store:** trong `index.html` thay hai viên “Coming soon on the App Store” (hero và cuối trang) bằng
  badge chính thức của Apple + link app (đã để sẵn comment chỗ cần thay). Lưu file badge vào `assets/img/` (web không tải gì từ ngoài),
  và thêm `<meta name="apple-itunes-app" content="app-id=…">` vào `<head>`.
- **Email liên hệ:** `datfam05@gmail.com` — có trong cả 5 trang HTML. Đổi email thì tìm và thay ở tất cả.
- **Privacy / Terms:** sửa nội dung thì đổi luôn dòng “Last updated …” và `lastmod` trong `sitemap.xml`.
  Privacy phải khớp với app: Firebase Analytics (sự kiện gì), RevenueCat, Screen Time, thông báo local, không iCloud.
  Nếu app thêm iCloud sync, SDK mới hay quyền mới (ảnh, vị trí…) thì phải cập nhật Privacy trước khi nộp bản đó.
- **Free vs Pro:** cố ý không ghi giá (giá khác nhau theo quốc gia). Đổi quyền lợi Pro trong app thì sửa danh sách ở `#pro`.
- **Nhận xét ADHD:** chỉ nói “thân thiện”, không hứa hẹn y khoa.

## Làm lại ảnh
- Ảnh màn hình: chụp bằng `Build/marketing/capture.sh en` trong repo app (1206×2622), rồi thu về rộng 750px:
  JPEG chất lượng 80 (progressive) + WebP chất lượng 78, mỗi file ≤ ~180 KB. Đang dùng: plan, dive, decorate, deep,
  treasures, shop, reward, jar, stats.
- Tranh Pip / kho báu / icon: lấy bản `@3x` trong `Assets.xcassets` (Pip, Treasures, UI), thu nhỏ rồi lưu PNG 256 màu.
- `hero-island` và `og.png`: dựng từ `ArtSource/onboarding/title_a_home.svg` (cảnh tiêu đề đã duyệt), cắt phần đảo + Pip,
  làm mờ mép vào màu biển đêm `#1D2B4A`. Chữ trên `og.png` dùng font SF Pro Rounded.
- Chỉ dùng tranh Pip mới đã duyệt trong app; không vẽ Pip khác.

## Nối tên miền pebblepenguin.xyz (Namecheap → Advanced DNS)

GitHub Pages đã bật (nhánh `main`, thư mục gốc) và đã nhận tên miền từ file `CNAME`. Ở Namecheap, xoá bản ghi parking rồi thêm:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | datfam.github.io. |

Sau khi DNS chạy (vài phút đến vài giờ): repo → Settings → Pages → tick **Enforce HTTPS**.
