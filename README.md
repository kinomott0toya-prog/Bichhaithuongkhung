# Vườn nhân vật

Trang web trưng bày nhân vật: bấm vào nhân vật để đọc story, trồng hoa tích điểm để mở khóa Full story, link dokichat và link ggAI.

## Cấu trúc

```
index.html   giao diện và logic (vườn hoa, mở khóa)
data.js      danh sách nhân vật (sửa file này để thêm/đổi nhân vật)
images/      ảnh nhân vật
```

## Thêm / sửa nhân vật

Mở `data.js`. Mỗi nhân vật là một khối như sau:

```js
{id:'ten-khong-dau', name:'Tên nhân vật', sub:'Dòng mô tả ngắn', emoji:'🌸', color:'#1B2547',
 cost:120,                       // số điểm cần để mở khóa
 dokichat:'https://...',         // link dokichat
 ggai:'https://...',             // link ggAI
 imgs:['images/anh-1.jpg','images/anh-2.jpg'],   // ảnh đầu tiên là ảnh ở thẻ ngoài
 full:['#Tiêu đề','Đoạn văn...','• Gạch đầu dòng'],  // Full story (không bắt buộc)
 story:'Story ngắn hiện trước khi mở khóa'}
```

- `id` phải khác nhau giữa các nhân vật.
- Nhân vật không có `imgs` sẽ hiện emoji thay ảnh.
- Trong `full`: dòng bắt đầu bằng `#` là tiêu đề, bắt đầu bằng `• ` là gạch đầu dòng.

## Chỉnh loại hoa và thời gian

Trong `index.html`, tìm `var TYPES=`: `sec` là số giây thu hoạch, `pts` là điểm nhận được.

## Chạy thử trên máy

Mở thẳng `index.html` bằng trình duyệt là chạy được (cần Internet để tải font).

## Đưa lên web bằng GitHub Pages

1. Tạo repository mới trên GitHub, upload toàn bộ file và thư mục `images/`.
2. Vào **Settings > Pages**.
3. Ở **Build and deployment**, chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`, rồi Save.
4. Chờ khoảng 1 đến 2 phút, web sẽ có địa chỉ dạng `https://<tên-github>.github.io/<tên-repo>/`.

## Lưu ý

Điểm và trạng thái mở khóa lưu bằng `localStorage` trên trình duyệt của từng người xem. Người xem có thể xóa dữ liệu trình duyệt hoặc tự sửa, nên cơ chế này chỉ phù hợp để tạo trải nghiệm, không phải để bảo vệ link bí mật tuyệt đối.
