# Hướng dẫn thiết lập 1 trang web PWA

## A. PWA là gì
Progressive Web Application (PWA) là một ứng dụng web có thể hoạt động như một ứng dụng di động. Nó cung cấp trải nghiệm người dùng tốt hơn bằng cách hỗ trợ các tính năng như hoạt động offline, tải nhanh và khả năng thêm vào màn hình chính (add to home screen).

## B. Cách thiết lập PWA

### 1. Điều kiện tiên quyết
#### a. Khả năng hỗ trợ của trình duyệt
- Các trình duyệt hiện đại hầu hết đều hỗ trợ khả năng cài đặt ứng dụng PWA, tuy nhiên vẫn còn khá hạn chế trên một số trình duyệt và thiết bị của nhà Apple (iOS Chrome, iOS Safari)
- Do phụ thuộc vào trình duyệt nên bản chất PWA là một trang web hoạt động và hiển thị như một ứng dụng nhưng không hoàn hảo như một ứng dụng được cài đặt từ các hệ thống app store (Play Store, Apple Store, etc)

### 2. Thiết lập manifest.json
File `manifest.json` cung cấp thông tin về ứng dụng như tên, icon, màu chủ đề (theme color), và cách hoạt động khi thêm vào màn hình chính.
Có thể sử dụng công cụ sau để tạo file phù hợp: [PWA Manifest Generator](https://progressier.com/pwa-manifest-generator)

Cấu trúc một file căn bản
```json
{
  "name": "My PWA",
  "short_name": "PWA",
  "start_url": "/index.html",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#317EFB",
  "orientation": "any",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```
- `name`: Tên đầy đủ của ứng dụng
- `short_name`: Tên rút gọn của ứng dụng
- `start_url`: URL chuyển hướng tới khi người dùng mở ứng dụng từ màn hình chính của thiết bị (desktop pwa app, mobile pwa app)
- `display`: Chế độ hiển thị của ứng dụng
  - standalone: Hiển thị như một ứng dụng di động, loại bỏ các thành phần chính của trình duyệt (thanh search, nút back/forward, etc)
  - fullscreen: Giống như `standalone` nhưng được loại bỏ hết các thành phần của trình duyệt và trông như một ứng dụng toàn màn hình
  - minimal_ui: Hiển thị như một trình duyệt nhưng được tối giản hóa đi các thành phần UI của trình duyệt
  - browser: Hiển thị như một trang web truyền thống và phụ thuộc vào hiển thị từ trình duyệt mà app được cài đặt
- `background_color`: Màu nền của màn hình loading / splash
- `theme_color`: Màu chủ đề của trình duyệt khi sử dụng app
- `icons`: Thiết lập icon của app, khuyến nghị tránh sử dụng ảnh có nền trong suốt, kích thước và nội dung chính của logo cần được thiết kế phù hợp. Có thể sử dụng công cụ [Image Generator](https://www.pwabuilder.com/imageGenerator) để tạo sinh icon phù hợp
- `orientation`: Thiết lập chế độ xoay của app
  - any: Tự động xoay theo chiều của thiết bị
  - portrait: Xoay dọc
  - landscape: Xoay ngang

### 3. Khai báo manifest vào web document
Để trình duyệt nhận diện một trang web có thể cài đặt PWA, cần thêm thẻ link vào head của web document

Cú pháp
```html
<link rel="manifes" href="duong_dan_url_toi_file_manifes"/>
```
Ví dụ đường dẫn url tơi file manifest.json là `https://example.com/abc/xyz/manifest.json`
```html
...
<head>
  ...
  <link rel="manifest" href="https://example.com/abc/xyz/manifest.json">
  ...
</head>
...
```

Sau khi truy cập trang web bằng trình duyệt desktop, nếu thấy trên thanh địa chỉ icon như ảnh sau thì tức là trình duyệt đã nhận diện được website có hỗ trợ PWA

- Trình duyệt Edge

![image](https://github.com/user-attachments/assets/26fe90ad-c45e-47e2-9c20-1a7624959c01)

- Trình duyệt chrome

![image](https://github.com/user-attachments/assets/58467537-44de-47b2-927f-6c0b908ae73d)

- Trên trình duyệt mobile, thể thông qua hành động "Add to homescreen" hay "Thêm vào màn hình chính" để thực hiện cài đặt pwa app. Tuy nhiên cách này khá thủ công nên ta đến với bước tiếp theo

### 4. Viết script bật popup thông báo cài đặt ứng dụng

(to be continue...)
