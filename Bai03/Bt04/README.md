# STUDENT PROFILE
## Ứng dụng quản lý hồ sơ sinh viên 

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/profileapp

---

## 1. Giới thiệu

**STUDENT PROFILE** là ứng dụng quản lý hồ sơ sinh viên được xây dựng bằng React Native và Expo.

Ứng dụng cho phép người dùng đăng ký thông tin cá nhân, lưu trữ hồ sơ, xem thông tin đã lưu, chỉnh sửa và xóa hồ sơ sinh viên.

Dữ liệu được lưu trữ cục bộ bằng thư viện AsyncStorage, giúp ứng dụng có thể tự động tải lại thông tin khi mở lại.

## 2. Các chức năng chính

- Đăng ký hồ sơ sinh viên.
- Nhập mã sinh viên, họ tên, lớp và email.
- Chọn nhiều sở thích.
- Kiểm tra thông tin bắt buộc trước khi lưu.
- Kiểm tra định dạng email.
- Lưu dữ liệu bằng AsyncStorage.
- Tự động tải dữ liệu đã lưu khi mở ứng dụng.
- Hiển thị thông tin hồ sơ sinh viên.
- Chỉnh sửa và cập nhật thông tin.
- Xóa hồ sơ và xác nhận trước khi xóa.

---

## 3. Giao diện tổng quan

Ứng dụng sử dụng phong cách thiết kế hiện đại với tông màu xanh navy, xanh dương và trắng.

### 3.1. Giao diện đăng ký hồ sơ

Đây là màn hình xuất hiện khi người dùng mở ứng dụng lần đầu hoặc sau khi xóa hồ sơ.

Giao diện gồm:
- Header với logo VKT.
- Tiêu đề đăng ký hồ sơ.
- Các trường nhập thông tin.
- Danh sách sở thích.
- Nút lưu hồ sơ.
- Footer.

**Hình ảnh giao diện đăng ký:**

![Giao diện đăng ký hồ sơ](images/Giao-dien-dky-hso.jpg)

### 3.2. Giao diện hồ sơ sinh viên

Sau khi lưu thành công, ứng dụng chuyển sang giao diện hiển thị thông tin sinh viên.

Thông tin bao gồm:
- Ảnh đại diện chữ cái đầu của họ tên.
- Họ và tên.
- Mã sinh viên.
- Lớp.
- Email.
- Các sở thích đã chọn.
- Nút chỉnh sửa và xóa hồ sơ.

**Hình ảnh giao diện hồ sơ:**

![Giao diện hồ sơ sinh viên](images/Giao-dien-hso-sv.jpg)

---

## 4. Mô tả các thành phần giao diện (Components)

### 4.1. Header

**Chức năng:**
- Hiển thị logo VKT.
- Hiển thị tên ứng dụng STUDENT PROFILE.
- Hiển thị dòng mô tả QUẢN LÝ HỒ SƠ SINH VIÊN.

**Thiết kế:**
- Nền xanh navy `#173B70`.
- Logo có nền xanh sáng hơn.
- Chữ màu trắng.
- Bố cục theo chiều ngang.

**Hình ảnh Header:**

![Header](images/Header.jpg)

### 4.2. SectionTitle

**Chức năng:**

Hiển thị tiêu đề và mô tả của màn hình.

Tiêu đề thay đổi theo trạng thái:
- Đăng ký hồ sơ.
- Cập nhật hồ sơ.
- Hồ sơ sinh viên.

**Thiết kế:**
- Tiêu đề màu xanh navy.
- Kích thước chữ lớn.
- Nội dung mô tả màu xám.

**Hình ảnh trạng thái Đăng ký**

![Section Title](images/SectionTitle.1.jpg)

**Hình ảnh trạng thái Cập nhật**

![Section Title](images/SectionTitle.2.jpg)

**Hình ảnh trạng thái Hồ sơ**

![Section Title](images/SectionTitle.3.jpg)

### 4.3. Form nhập thông tin sinh viên

**Chức năng:**

Cho phép người dùng nhập thông tin cá nhân.

Các trường thông tin gồm:
- Mã sinh viên.
- Họ và tên.
- Lớp.
- Email.

**Các component sử dụng:**
- `TextInput`: nhập dữ liệu.
- `Text`: hiển thị nhãn.
- `View`: bố trí các trường nhập.
- `TouchableOpacity`: xử lý thao tác nhấn.

**Thiết kế:**
- Form nằm trong thẻ Card màu trắng.
- Các ô nhập có nền xám nhạt.
- Viền bo góc.
- Khoảng cách giữa các trường được bố trí rõ ràng.

**Hình ảnh Form:**

![Form nhập thông tin](images/Form-nhap-thong-tin-sv.jpg)

### 4.4. InterestList – Danh sách sở thích

Ứng dụng cung cấp 6 lựa chọn sở thích:

- Đọc sách.
- Nghe nhạc.
- Du lịch.
- Thể thao.
- Nấu ăn.
- Công nghệ.

Người dùng có thể chọn nhiều sở thích cùng lúc.

**Sự thay đổi giao diện:**

- Chưa chọn: nền xám nhạt, chữ màu xám và ký hiệu ○.
- Đã chọn: nền xanh dương, chữ trắng và ký hiệu ✓.

**Hình ảnh khi chưa chọn:**

![Danh sách sở thích](images/Dsach-so-thich.1.jpg)

**Hình ảnh khi đã chọn:**

![Danh sách sở thích](images/Dsach-so-thich.2.jpg)

### 4.5. ErrorMessage – Thành phần thông báo lỗi

**Chức năng:**

Kiểm tra dữ liệu đầu vào và hiển thị thông báo khi người dùng nhập thiếu hoặc không hợp lệ.

Các trường hợp kiểm tra:
- Chưa nhập mã sinh viên.
- Chưa nhập họ và tên.
- Chưa nhập lớp.
- Chưa nhập email.
- Email không đúng định dạng.
- Chưa chọn sở thích.

Ngoài thông báo trên trình duyệt hoặc thiết bị, ứng dụng còn hiển thị nội dung lỗi trực tiếp trong form.

**Thiết kế:**
- Nền đỏ nhạt.
- Chữ đỏ đậm.
- Bo góc và có khoảng cách với các thành phần khác.

**Hình ảnh thông báo lỗi Chưa nhập mã sinh viên:**

![Thông báo lỗi](images/Thanh-phan-tb-loi.1.jpg)

**Hình ảnh thông báo lỗi Chưa nhập họ và tên:**

![Thông báo lỗi](images/Thanh-phan-tb-loi.2.jpg)

**Hình ảnh thông báo lỗi Chưa nhập lớp:**

![Thông báo lỗi](images/Thanh-phan-tb-loi.3.jpg)

**Hình ảnh thông báo lỗi Chưa nhập email:**

![Thông báo lỗi](images/Thanh-phan-tb-loi.4.jpg)

**Hình ảnh thông báo lỗi Email không đúng định dạng:**

![Thông báo lỗi](images/Thanh-phan-tb-loi.5.jpg)

**Hình ảnh thông báo lỗi Chưa chọn sở thích:**

![Thông báo lỗi](images/Thanh-phan-tb-loi.6.jpg)

### 4.6. SaveButton – Nút lưu và cập nhật

**Chức năng:**

- Khi đăng ký: lưu hồ sơ mới.
- Khi chỉnh sửa: cập nhật hồ sơ hiện tại.
- Hiển thị biểu tượng loading trong lúc xử lý.

**Sự thay đổi nội dung nút:**

- `LƯU HỒ SƠ`: khi đăng ký mới.
- `CẬP NHẬT HỒ SƠ`: khi chỉnh sửa.

**Hình ảnh Nút lưu:**

![Nút lưu và cập nhật](images/Nut-luu.jpg)

**Hình ảnh Nút lưu:**

![Nút lưu và cập nhật](images/Cap-nhat.jpg)

### 4.7. StudentProfile – Thành phần hiển thị hồ sơ

Sau khi lưu thành công, ứng dụng hiển thị thông tin sinh viên trong một thẻ Card.

**Các thành phần bên trong:**
- Avatar: chữ cái đầu của họ tên.
- StudentName: họ và tên.
- StudentCode: mã sinh viên.
- ProfileInfo: hiển thị lớp và email.
- SavedInterests: hiển thị danh sách sở thích.

**Hình ảnh:**

![Student Profile](images/StudentProfile.jpg)

### 4.8. ProfileInfo – Thành phần thông tin

`ProfileInfo` là component được xây dựng riêng để hiển thị từng thông tin theo dạng nhãn và giá trị.

Ví dụ:

- Lớp: CNTT18A.
- Email: example@gmail.com.

Component nhận hai props:
- `label`: tên thông tin.
- `value`: giá trị thông tin.

**Hình ảnh:**

![ProfileInfo](images/ProfileInfo.jpg)

### 4.9. ActionButtons – Nhóm nút chức năng

Gồm hai nút:

**CHỈNH SỬA**
- Mở lại form nhập thông tin.
- Tự động điền dữ liệu cũ.
- Cho phép thay đổi và cập nhật hồ sơ.

**XÓA HỒ SƠ**
- Hiển thị hộp thoại xác nhận.
- Cho phép hủy thao tác.
- Xóa dữ liệu khỏi AsyncStorage nếu người dùng xác nhận.

**Thiết kế:**
- Nút chỉnh sửa màu xanh dương.
- Nút xóa màu đỏ.
- Hai nút được bố trí cạnh nhau.

**Hình ảnh:**

![Nút chỉnh sửa và xóa](images/Chinh-sua-&-xoa.jpg)

### 4.10. DeleteConfirmation – Xác nhận xóa

Khi người dùng nhấn nút XÓA HỒ SƠ, ứng dụng hiển thị hộp thoại xác nhận.

**Các lựa chọn:**
- HỦY: giữ nguyên hồ sơ.
- XÓA: tiến hành xóa dữ liệu.

Ứng dụng sử dụng:
- `window.confirm()` khi chạy trên Expo Snack Web.
- `Alert.alert()` khi chạy trên Android hoặc iOS.

**Hình ảnh:**

![Xác nhận xóa hồ sơ](images/Xac-nhan-xoa.jpg)

### 4.11. Footer

Hiển thị dòng chữ:

`© 2026 STUDENT PROFILE`

Footer được đặt ở cuối màn hình, căn giữa và sử dụng màu xám nhạt.

**Hình ảnh:**

![Footer](images/Footer.jpg)

---

## 5. Cơ chế lưu trữ AsyncStorage

Ứng dụng sử dụng AsyncStorage để lưu trữ dữ liệu sinh viên.

### 6.1. Khóa lưu trữ

```javascript
const STORAGE_KEY = 'studentProfile';
```

### 6.2. Lưu dữ liệu

```javascript
await AsyncStorage.setItem(
  STORAGE_KEY,
  JSON.stringify(newStudent)
);
```

### 6.3. Đọc dữ liệu

```javascript
const data = await AsyncStorage.getItem(STORAGE_KEY);
```

### 6.4. Xóa dữ liệu

```javascript
await AsyncStorage.removeItem(STORAGE_KEY);
```

Khi ứng dụng được mở lại, `useEffect()` tự động thực hiện việc đọc dữ liệu từ AsyncStorage và hiển thị hồ sơ đã lưu.

---

## 7. Cấu trúc giao diện và Component

Ứng dụng được xây dựng trong tập tin `App.js`, gồm các thành phần chính:

```text
ProfileApp
│
└── App
    │
    ├── Header
    │   ├── Logo VKT
    │   └── Tiêu đề ứng dụng
    │
    ├── ScrollView
    │   │
    │   ├── SectionTitle
    │   │
    │   ├── Form
    │   │   ├── TextInput
    │   │   ├── InterestList
    │   │   ├── ErrorMessage
    │   │   ├── SaveButton
    │   │   └── CancelButton
    │   │
    │   └── StudentProfile
    │       ├── Avatar
    │       ├── StudentName
    │       ├── StudentCode
    │       ├── ProfileInfo
    │       ├── SavedInterests
    │       └── ActionButtons
    │
    └── Footer
```

Lưu ý: Các tên như Header, Form, StudentProfile là các nhóm giao diện được tổ chức trong `App.js`; `ProfileInfo` là component riêng được khai báo bên ngoài `App`.

---

## 8. Kết quả kiểm thử

| STT | Nội dung kiểm thử | Kết quả mong đợi |
|---|---|---|
| 1 | Mở ứng dụng lần đầu | Hiển thị form đăng ký |
| 2 | Bỏ trống thông tin | Hiển thị thông báo lỗi |
| 3 | Nhập email sai | Thông báo email không hợp lệ |
| 4 | Nhập đầy đủ thông tin | Lưu hồ sơ thành công |
| 5 | Mở lại ứng dụng | Hiển thị dữ liệu đã lưu |
| 6 | Chọn chỉnh sửa | Hiển thị thông tin cũ |
| 7 | Cập nhật thông tin | Hiển thị dữ liệu mới |
| 8 | Chọn xóa hồ sơ | Hiển thị xác nhận xóa |
| 9 | Chọn HỦY | Giữ nguyên hồ sơ |
| 10 | Chọn XÓA | Xóa hồ sơ và trở về form |
