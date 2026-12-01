# CLIPBOARD APP – ỨNG DỤNG SAO CHÉP VÀ DÁN VĂN BẢN

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/clipboardapp

## 1. Giới thiệu

Xây dựng ứng dụng Clipboard bằng React Native trên Expo Snack, sử dụng Clipboard API để thực hiện các thao tác sao chép và dán nội dung văn bản.

Ứng dụng cho phép người dùng nhập văn bản, sao chép nội dung, dán nội dung đã sao chép, xóa dữ liệu và theo dõi số lượng ký tự.

## 2. Mục tiêu

- Tìm hiểu và sử dụng Clipboard API trong React Native.
- Xây dựng giao diện nhập và hiển thị văn bản.
- Thực hiện chức năng sao chép và dán văn bản.
- Sử dụng State để quản lý nội dung.
- Kiểm tra dữ liệu đầu vào, không cho phép sao chép nội dung rỗng.
- Tự động ẩn bàn phím sau khi sao chép.
- Hiển thị số lượng ký tự trong ô nhập.

## 3. Cấu trúc thư mục

```
ClipboardApp/
│
├── App.js
│
├── components/
│   ├── Header.js
│   ├── TextEditor.js
│   ├── ActionButton.js
│   ├── CharacterCounter.js
│   └── ClipboardResult.js

```

## 4. Mô tả các Component

### 4.1. App.js

Đây là component chính, có nhiệm vụ kết nối và quản lý các component trong ứng dụng.

Chức năng:
- Quản lý nội dung văn bản bằng useState.
- Quản lý nội dung đã sao chép.
- Xử lý sự kiện Sao chép, Dán và Xóa.
- Kiểm tra nội dung trước khi sao chép.
- Hiển thị thông báo kết quả.
- Kết nối Clipboard API.
- Ẩn bàn phím sau khi sao chép.

**Hình ảnh giao diện tổng thể:**

![Giao diện ứng dụng Clipboard](images/Giao-dien-tong-the.png)

### 5.2. Header.js

Hiển thị phần tiêu đề của ứng dụng.

Chức năng:
- Hiển thị tên ứng dụng CLIPBOARD APP.
- Hiển thị dòng mô tả ứng dụng.
- Tạo phần đầu giao diện rõ ràng, dễ nhận biết.

**Hình ảnh Component Header:**

![Component Header](dán-ảnh-header-vào-đây)

### 5.3. TextEditor.js

Component dùng để nhập nội dung văn bản.

Chức năng:
- Cho phép người dùng nhập văn bản.
- Hỗ trợ nhập nhiều dòng.
- Quản lý nội dung thông qua TextInput.
- Kết nối với hàm xử lý trong App.js.

**Hình ảnh Component TextEditor:**

![Component TextEditor](dán-ảnh-text-editor-vào-đây)

### 5.4. ActionButton.js

Component chứa các nút thao tác của ứng dụng.

Gồm 3 nút:

- **Sao chép:** Sao chép nội dung đã nhập vào Clipboard.
- **Dán:** Lấy nội dung đã sao chép và hiển thị trong khung Clipboard.
- **Xóa:** Xóa nội dung văn bản và nội dung Clipboard đang hiển thị.

**Hình ảnh Component ActionButton:**

![Component ActionButton](dán-ảnh-action-button-vào-đây)

### 5.5. CharacterCounter.js

Component hiển thị số lượng ký tự của văn bản.

Chức năng:
- Đếm số ký tự người dùng đã nhập.
- Cập nhật số ký tự khi nội dung thay đổi.
- Giúp người dùng theo dõi độ dài văn bản.

**Hình ảnh Component CharacterCounter:**

![Component CharacterCounter](dán-ảnh-character-counter-vào-đây)

### 5.6. ClipboardResult.js

Component hiển thị nội dung được dán từ Clipboard.

Chức năng:
- Hiển thị tiêu đề NỘI DUNG TỪ CLIPBOARD.
- Hiển thị nội dung sau khi người dùng nhấn nút Dán.
- Hiển thị thông báo khi chưa có nội dung được dán.

**Hình ảnh Component ClipboardResult:**

![Component ClipboardResult](dán-ảnh-clipboard-result-vào-đây)

## 6. Mô tả sự thay đổi giao diện khi thực hiện chức năng

### 6.1. Giao diện ban đầu

Khi khởi chạy ứng dụng:
- Ô nhập văn bản chưa có nội dung.
- Số ký tự bằng 0.
- Khung Clipboard hiển thị thông báo chưa có nội dung được dán.

**Hình ảnh:**

![Giao diện ban đầu](dán-ảnh-giao-diện-ban-đầu-vào-đây)

### 6.2. Khi nhập nội dung văn bản

Người dùng nhập văn bản vào ô nhập:
- Nội dung được hiển thị trong TextInput.
- Số ký tự tự động thay đổi theo nội dung nhập.

**Hình ảnh:**

![Giao diện khi nhập văn bản](dán-ảnh-khi-nhập-văn-bản-vào-đây)

### 6.3. Khi nhấn nút Sao chép

- Ứng dụng kiểm tra nội dung nhập.
- Nếu nội dung hợp lệ, ứng dụng thực hiện sao chép.
- Hiển thị thông báo sao chép thành công.
- Bàn phím tự động được ẩn.
- Khung nội dung Clipboard chưa hiển thị nội dung mới vì người dùng chưa nhấn Dán.

**Hình ảnh:**

![Giao diện khi sao chép](dán-ảnh-khi-sao-chép-vào-đây)

### 6.4. Khi nhấn nút Dán

- Ứng dụng lấy nội dung đã sao chép.
- Nội dung được hiển thị trong khung NỘI DUNG TỪ CLIPBOARD.
- Hiển thị thông báo dán thành công.

**Hình ảnh:**

![Giao diện khi dán](dán-ảnh-khi-dán-vào-đây)

### 6.5. Khi nhấn nút Xóa

- Xóa nội dung trong ô nhập.
- Xóa nội dung đang hiển thị trong khung Clipboard.
- Đưa bộ đếm ký tự về 0.
- Hiển thị thông báo đã xóa nội dung.

**Hình ảnh:**

![Giao diện khi xóa](dán-ảnh-khi-xóa-vào-đây)

### 6.6. Khi không nhập nội dung mà nhấn Sao chép

Ứng dụng kiểm tra dữ liệu đầu vào. Nếu ô nhập trống hoặc chỉ chứa khoảng trắng, ứng dụng không thực hiện sao chép và hiển thị thông báo yêu cầu nhập nội dung.

**Hình ảnh:**

![Thông báo kiểm tra dữ liệu](dán-ảnh-thông-báo-lỗi-vào-đây)

## 7. Các thư viện và lệnh sử dụng

### Cài đặt thư viện

```bash
npx expo install expo-clipboard
```

### Import thư viện

```javascript
import * as Clipboard from 'expo-clipboard';
```

### Sao chép nội dung

```javascript
await Clipboard.setStringAsync(text);
```

### Đọc nội dung Clipboard

```javascript
const content = await Clipboard.getStringAsync();
```

### Quản lý trạng thái

```javascript
const [text, setText] = useState('');
const [clipboardContent, setClipboardContent] = useState('');
const [copiedText, setCopiedText] = useState('');
const [message, setMessage] = useState('');
```

### Ẩn bàn phím

```javascript
Keyboard.dismiss();
inputRef.current?.blur();
```

## 8. Kết quả đạt được

Sau khi hoàn thành, ứng dụng thực hiện được các chức năng:

- Nhập nội dung văn bản.
- Sao chép văn bản.
- Dán nội dung đã sao chép vào khung Clipboard.
- Xóa nội dung.
- Đếm số lượng ký tự.
- Kiểm tra dữ liệu đầu vào.
- Hiển thị thông báo cho từng thao tác.
- Tự động ẩn bàn phím sau khi sao chép.

## 9. Kết luận

Thông qua bài thực hành, em đã hiểu cách sử dụng Clipboard API trong React Native để xây dựng chức năng sao chép và dán văn bản. Đồng thời, em đã vận dụng useState, useRef, TextInput, Pressable và cách chia giao diện thành các component riêng biệt để ứng dụng có cấu trúc rõ ràng, dễ quản lý và phát triển.
