# VKT SYSTEM MONITOR

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/devicestateapp

## 1. Giới thiệu ứng dụng

**VKT SYSTEM MONITOR** là ứng dụng được xây dựng bằng React Native, sử dụng Expo Snack để theo dõi trạng thái hoạt động của ứng dụng và tình trạng kết nối mạng của thiết bị.

Ứng dụng giúp người dùng quan sát trạng thái hoạt động hiện tại, loại kết nối mạng, khả năng truy cập Internet và lịch sử các sự kiện gần nhất.

## 2. Thư viện cài đặt

```json
{
  "dependencies": {
    "@react-native-community/netinfo": "*"
  }
}
```

## 3. Các chức năng chính

- Hiển thị trạng thái hoạt động hiện tại của ứng dụng.
- Theo dõi trạng thái kết nối mạng.
- Hiển thị loại kết nối như Wi-Fi, Other.
- Sử dụng màu xanh khi có kết nối mạng và màu đỏ khi mất kết nối.
- Hiển thị khả năng truy cập Internet.
- Ghi nhận thời điểm ứng dụng chuyển sang Background.
- Ghi nhận thời điểm ứng dụng quay lại Foreground.
- Hiển thị lịch sử 5 sự kiện gần nhất.
- Tự động cập nhật thông tin khi trạng thái thay đổi.
- Hủy các Listener khi Component bị unmount.

## 4. Cấu trúc giao diện ứng dụng

Ứng dụng hiện tại được xây dựng trong Component chính `App`.

```text
DeviceStateApp
│
└── App
    │
    ├── StatusBar
    │
    ├── Header
    │   ├── Logo VKT
    │   ├── SYSTEM MONITOR
    │   └── Mô tả ứng dụng
    │
    ├── ScrollView
    │   │
    │   ├── Trạng thái ứng dụng
    │   │   ├── Biểu tượng
    │   │   ├── Trạng thái hoạt động
    │   │   └── AppState
    │   │
    │   ├── Trạng thái kết nối mạng
    │   │   ├── Kết nối Internet
    │   │   ├── Trạng thái mạng
    │   │   ├── Loại kết nối
    │   │   └── Khả năng truy cập Internet
    │   │
    │   ├── Lịch sử sự kiện
    │   │   ├── Tên sự kiện
    │   │   ├── Mô tả sự kiện
    │   │   └── Thời gian
    │   │
    │   └── Footer
    │
    └── StyleSheet
```

**Header, phần trạng thái ứng dụng, trạng thái mạng, lịch sử sự kiện và Footer là các khu vực giao diện được tổ chức bên trong Component 'App', không phải các Component được khai báo riêng.** 

## 5. Mô tả giao diện và hình ảnh

### 5.1. Giao diện tổng quan

Giao diện chính sử dụng tông màu xanh navy, trắng và xám sáng.

- Header màu xanh navy tạo điểm nhấn.
- Các khu vực chức năng được thiết kế dạng thẻ Card.
- Nội dung được bố trí theo chiều dọc bằng ScrollView.
- Giao diện tự cập nhật theo trạng thái của thiết bị.

![Giao diện tổng quan VKT SYSTEM MONITOR](images/Giao-dien-tong-quan.png)

### 5.2. Header – Tiêu đề ứng dụng

Header bao gồm:

- Logo VKT.
- Tên ứng dụng SYSTEM MONITOR.
- Nội dung giới thiệu chức năng theo dõi trạng thái hệ thống.

![Giao diện Header](images/Header.png)

### 5.3. Trạng thái hoạt động ứng dụng

Khu vực này hiển thị trạng thái hoạt động hiện tại của ứng dụng.

Thông tin được lấy từ `AppState.currentState` và cập nhật thông qua `AppState.addEventListener()`.

![Giao diện trạng thái hoạt động ứng dụng](images/Trang-thai-hoat-dong.png)

### 5.4. Trạng thái kết nối mạng

Khu vực này hiển thị thông tin kết nối mạng của thiết bị.

Thông tin bao gồm:

- Trạng thái kết nối mạng.
- Loại kết nối.
- Khả năng truy cập Internet.

Màu sắc trạng thái:

| Màu sắc | Ý nghĩa |
|---|---|
| Xanh lá | Đã kết nối mạng |
| Đỏ | Mất kết nối mạng |

## Hình ảnh Đã kết nối mạng: 

![Giao diện trạng thái kết nối mạng](images/Trang-thai-ket-noi-mang.1.png)

## Hình ảnh Mất kết nối mạng:

![Giao diện trạng thái kết nối mạng](images/Trang-thai-ket-noi-mang.2.png)

### 5.5. Lịch sử sự kiện

Khu vực lịch sử hiển thị tối đa 5 sự kiện gần nhất.

Các sự kiện được ghi nhận gồm:

- Kiểm tra kết nối mạng.
- Đã kết nối mạng.
- Mất kết nối mạng.
- Ứng dụng chuyển sang Background.
- Ứng dụng quay lại Foreground.

Mỗi sự kiện bao gồm tên sự kiện, mô tả, thời gian và màu sắc nhận diện.

![Giao diện lịch sử sự kiện](images/5-su-kien.png)

### 5.7. Footer

Footer hiển thị tên ứng dụng và thông tin về chức năng tự động cập nhật trạng thái hệ thống.

![Giao diện Footer](images/Footer.png)

### 5.8. Hủy Listener khi Component bị unmount

Khi Component App bị unmount, hàm cleanup trong useEffect
được thực thi để hủy các Listener đã đăng ký.

![Hủy Listener](images/Huy-listener.png)

## 8. Kiểm thử ứng dụng

| STT | Thao tác kiểm thử | Kết quả mong đợi |
|---|---|---|
| 1 | Mở ứng dụng | Hiển thị trạng thái Active |
| 2 | Kết nối Wi-Fi | Hiển thị trạng thái mạng màu xanh |
| 3 | Tắt Wi-Fi và dữ liệu di động | Hiển thị trạng thái mạng màu đỏ |
| 4 | Thay đổi loại kết nối | Cập nhật loại kết nối |
| 5 | Chuyển sang ứng dụng khác | Ghi nhận Background |
| 6 | Quay lại ứng dụng | Ghi nhận Foreground |
| 7 | Tạo nhiều sự kiện | Hiển thị 5 sự kiện gần nhất |
| 8 | Gỡ Component | Hủy các Listener đã đăng ký |

## 9. Kết quả đạt được

Sau khi hoàn thành, ứng dụng VKT SYSTEM MONITOR đáp ứng các chức năng:

- Theo dõi trạng thái hoạt động hiện tại của ứng dụng.
- Theo dõi trạng thái và loại kết nối mạng.
- Thay đổi màu sắc theo trạng thái kết nối.
- Ghi nhận thời điểm chuyển Background và Foreground.
- Hiển thị lịch sử 5 sự kiện gần nhất.
- Tự động cập nhật dữ liệu.
