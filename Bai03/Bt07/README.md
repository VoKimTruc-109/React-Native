## GPS APP -- Ứng dụng theo dõi hành trình bằng GPS

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/gpsapp

**1. Giới thiệu**

- GPS APP là ứng dụng di động được xây dựng bằng React Native và Expo.
- Ứng dụng sử dụng GPS của thiết bị để lấy thông tin vị trí hiện tại, theo dõi hành trình di chuyển, tính tổng quãng đường và lưu lại lịch sử hành trình trên thiết bị.
- Ứng dụng có giao diện màu hồng -- tím pastel, nền kem sáng và các thẻ nội dung riêng biệt, giúp người dùng dễ dàng theo dõi thông tin.

**2. Mục tiêu và yêu cầu**

Ứng dụng được xây dựng nhằm đáp ứng các yêu cầu:

- Yêu cầu người dùng cấp quyền truy cập vị trí thiết bị.
- Hiển thị vĩ độ, kinh độ, độ chính xác GPS và thời gian cập nhật vị trí.
- Cho phép bắt đầu và kết thúc theo dõi hành trình.
- Cập nhật vị trí trong quá trình di chuyển khi ứng dụng đang hoạt động.
- Lưu các tọa độ thu thập được và tính tổng quãng đường di chuyển.
- Lưu lịch sử hành trình trên thiết bị để xem lại.
- Cho phép sao chép thông tin hành trình vào bộ nhớ tạm để chia sẻ.
- Xử lý trường hợp người dùng từ chối quyền truy cập GPS.
- Sử dụng AppState để nhận biết trạng thái hoạt động của ứng dụng.

**3. Công nghệ và thư viện sử dụng**

- React Native: Xây dựng giao diện ứng dụng di động.

- Expo: Môi trường phát triển và chạy ứng dụng.

- expo-location: Xin quyền và lấy dữ liệu vị trí GPS

- @react-native-async-storage/async-storage: Lưu và đọc lịch sử hành trình trên thiết bị

- expo-clipboard: Sao chép thông tin hành trình

- AppState: Theo dõi trạng thái foreground/background của ứng dụng

- Alert: Hiển thị thông báo và xác nhận thao tác

- useState, useEffect, useRef: Quản lý trạng thái, vòng đời và dữ liệu theo dõi

**4. Cấu trúc thư mục dự án**

GPS APP/

├── App.js

├── storage.js

├── components/

│   ├── Header.js

│   ├── LocationInfo.js

│   ├── TrackingInfo.js

│   ├── TrackingControls.js

│   └── HistoryList.js

├── utils/

│   └── distance.js

└── README.md

**5. Chức năng và cách hoạt động**

**5.1. Giao diện tổng thể**

- Giao diện được chia thành các khu vực: tiêu đề ứng dụng, thông tin vị trí, thông tin theo dõi, nút điều khiển hành trình và danh sách lịch sử.
- Các khu vực được tách thành component để dễ quản lý và tái sử dụng.

**Ảnh minh họa -- giao diện GPS APP:**

<img src="images/giao-dien.jpg" width="300">

**5.2. Xin quyền truy cập GPS**

- Khi mở ứng dụng, ứng dụng kiểm tra quyền truy cập vị trí. Nếu chưa được cấp quyền, ứng dụng yêu cầu người dùng cho phép truy cập vị trí.
- Nếu người dùng từ chối, ứng dụng thông báo và không thực hiện theo dõi GPS.

**Ảnh minh họa -- yêu cầu cấp quyền GPS:**

<img src="images/xin-quyen-gps.jpg" width="300">

**Ảnh minh họa -- từ chối quyền GPS:**

<img src="images/tu-choi-quyen-gps.jpg" width="300">

**5.3. Hiển thị thông tin vị trí**

Sau khi được cấp quyền, ứng dụng lấy vị trí hiện tại và hiển thị: 

- Vĩ độ (Latitude).
- Kinh độ (Longitude).
- Độ chính xác GPS (Accuracy).
- Thời gian cập nhật vị trí gần nhất.

Dữ liệu vị trí được cập nhật khi thiết bị nhận được thông tin GPS mới.

**Ảnh minh họa -- thông tin vị trí:**

<img src="images/thong-tin-vi-tri.jpg" width="300">

**5.4. Bắt đầu hành trình**

- Khi người dùng nhấn nút bắt đầu, ứng dụng ghi nhận thời điểm bắt đầu, khởi tạo danh sách tọa độ và bắt đầu theo dõi vị trí.
- Các tọa độ hợp lệ được thêm vào hành trình để phục vụ tính toán quãng đường.

**Ảnh minh họa -- bắt đầu hành trình:**

<img src="images/bat-dau-hanh-trinh.jpg" width="300">

**5.5. Kết thúc hành trình và tính quãng đường**

- Khi người dùng nhấn nút kết thúc, ứng dụng dừng theo dõi vị trí, ghi nhận thời điểm kết thúc và tính tổng quãng đường từ các tọa độ đã thu thập.
- Hàm tính khoảng cách sử dụng công thức Haversine để tính khoảng cách giữa hai điểm trên bề mặt Trái Đất dựa vào vĩ độ và kinh độ.
- Tổng quãng đường là tổng khoảng cách giữa các cặp tọa độ liên tiếp.

**Ảnh minh họa -- kết thúc hành trình:**

<img src="images/ket-thuc-hanh-trinh.jpg" width="300">

**5.6. Lưu và xem lịch sử hành trình**

- Sau khi kết thúc, thông tin hành trình được lưu bằng AsyncStorage trên thiết bị.
- Khi mở ứng dụng, dữ liệu lịch sử được đọc lại để người dùng có thể xem các hành trình đã lưu.
- Thông tin lịch sử có thể bao gồm thời gian bắt đầu, thời gian kết thúc, số lượng tọa độ và tổng quãng đường.

**Ảnh minh họa -- lịch sử hành trình:**

<img src="images/lich-su-hanh-trinh.jpg" width="300">

**5.7. Sao chép thông tin hành trình**

- Ứng dụng sử dụng Clipboard để sao chép nội dung hành trình vào bộ nhớ tạm.
- Sau khi sao chép thành công, ứng dụng hiển thị thông báo để người dùng biết thao tác đã hoàn tất.

**Ảnh minh họa -- thao tác sao chép:**

<img src="images/sao-chep-thong-tin.jpg" width="300">

**Ảnh minh họa -- nội dung đã dán:**

<img src="images/noi-dung-da-dan.jpg" width="300">

**6. Vai trò của các tập tin và component**

- App.js: Tập tin chính; quản lý quyền GPS, vị trí, trạng thái theo dõi, vòng đời ứng dụng và kết nối các component

- storage.js:Cung cấp các hàm đọc và lưu lịch sử hành trình bằng AsyncStorage

- utils/distance.js: Tính tổng quãng đường từ danh sách tọa độ và định dạng kết quả khoảng cách

- components/Header.js: Hiển thị tên ứng dụng và phần đầu giao diện

- components/LocationInfo.js: Hiển thị thông tin vị trí, độ chính xác và thời gian cập nhật

- components/TrackingInfo.js: Hiển thị thông tin của hành trình đang theo dõi

- components/TrackingControls.js: Hiển thị các nút bắt đầu và kết thúc hành trình

- components/HistoryList.js: Hiển thị danh sách hành trình đã lưu và các thao tác liên quan

## Lưu ý

- Độ chính xác và tốc độ cập nhật GPS phụ thuộc vào thiết bị, môi trường và tín hiệu vệ tinh.
- Khi ở trong nhà hoặc khu vực tín hiệu yếu, tọa độ có thể cập nhật chậm hoặc có độ chính xác thấp.
- Phiên bản hiện tại quản lý việc theo dõi khi ứng dụng hoạt động; không cam kết theo dõi GPS liên tục khi ứng dụng chạy nền hoặc đã đóng.
