## GPS APP -- Ứng dụng theo dõi hành trình bằng GPS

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

  Công nghệ / thư viện                          Mục đích
  React Native                                  Xây dựng giao diện ứng dụng di động

  Expo                                          Môi trường phát triển và chạy ứng
dụng

  expo-location                               Xin quyền và lấy dữ liệu vị trí GPS

  @react-native-async-storage/async-storage   Lưu và đọc lịch sử hành trình trên
thiết bị

  expo-clipboard                              Sao chép thông tin hành trình

  AppState                                    Theo dõi trạng thái
foreground/background của ứng dụng

  Alert                                       Hiển thị thông báo và xác nhận thao
tác
useState, useEffect, useRef             Quản lý trạng thái, vòng đời và dữ
liệu theo dõi
4. Cấu trúc thư mục dự án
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
├── images/
│   ├── giao-dien.png
│   ├── xin-quyen-gps.png
│   ├── tu-choi-quyen-gps.png
│   ├── thong-tin-vi-tri.png
│   ├── bat-dau-hanh-trinh.png
│   ├── ket-thuc-hanh-trinh.png
│   ├── lich-su-hanh-trinh.png
│   ├── sao-chep-thong-tin.png
│   └── noi-dung-da-dan.png
└── README.md
5. Chức năng và cách hoạt động
5.1. Xin quyền truy cập GPS
Khi mở ứng dụng, ứng dụng kiểm tra quyền truy cập vị trí. Nếu chưa được
cấp quyền, ứng dụng yêu cầu người dùng cho phép truy cập vị trí. Nếu
người dùng từ chối, ứng dụng thông báo và không thực hiện theo dõi GPS.

Ảnh minh họa -- yêu cầu cấp quyền GPS:

Ảnh minh họa -- từ chối quyền GPS:

5.2. Hiển thị thông tin vị trí
Sau khi được cấp quyền, ứng dụng lấy vị trí hiện tại và hiển thị: - Vĩ
độ (Latitude). - Kinh độ (Longitude). - Độ chính xác GPS (Accuracy). -
Thời gian cập nhật vị trí gần nhất.

Dữ liệu vị trí được cập nhật khi thiết bị nhận được thông tin GPS mới.

Ảnh minh họa -- thông tin vị trí:

5.3. Bắt đầu hành trình
Khi người dùng nhấn nút bắt đầu, ứng dụng ghi nhận thời điểm bắt đầu,
khởi tạo danh sách tọa độ và bắt đầu theo dõi vị trí. Các tọa độ hợp lệ
được thêm vào hành trình để phục vụ tính toán quãng đường.

Ảnh minh họa -- bắt đầu hành trình:

5.4. Kết thúc hành trình và tính quãng đường
Khi người dùng nhấn nút kết thúc, ứng dụng dừng theo dõi vị trí, ghi
nhận thời điểm kết thúc và tính tổng quãng đường từ các tọa độ đã thu
thập.

Hàm tính khoảng cách sử dụng công thức Haversine để tính khoảng cách
giữa hai điểm trên bề mặt Trái Đất dựa vào vĩ độ và kinh độ. Tổng quãng
đường là tổng khoảng cách giữa các cặp tọa độ liên tiếp.

Ảnh minh họa -- kết thúc hành trình:

5.5. Lưu và xem lịch sử hành trình
Sau khi kết thúc, thông tin hành trình được lưu bằng AsyncStorage trên
thiết bị. Khi mở ứng dụng, dữ liệu lịch sử được đọc lại để người dùng có
thể xem các hành trình đã lưu.

Thông tin lịch sử có thể bao gồm thời gian bắt đầu, thời gian kết thúc,
số lượng tọa độ và tổng quãng đường.

Ảnh minh họa -- lịch sử hành trình:

5.6. Sao chép thông tin hành trình
Ứng dụng sử dụng Clipboard để sao chép nội dung hành trình vào bộ nhớ
tạm. Sau khi sao chép thành công, ứng dụng hiển thị thông báo để người
dùng biết thao tác đã hoàn tất.

Ảnh minh họa -- thao tác sao chép:

Ảnh minh họa -- nội dung đã dán:

5.7. Giao diện tổng thể
Giao diện được chia thành các khu vực: tiêu đề ứng dụng, thông tin vị
trí, thông tin theo dõi, nút điều khiển hành trình và danh sách lịch sử.
Các khu vực được tách thành component để dễ quản lý và tái sử dụng.

Ảnh minh họa -- giao diện GPS APP:

6. Vai trò của các tập tin và component
  Tập tin                             Chức năng
  App.js                            Tập tin chính; quản lý quyền GPS,
vị trí, trạng thái theo dõi, vòng
đời ứng dụng và kết nối các
component

  storage.js                        Cung cấp các hàm đọc và lưu lịch sử
hành trình bằng AsyncStorage

  utils/distance.js                 Tính tổng quãng đường từ danh sách
tọa độ và định dạng kết quả khoảng
cách

  components/Header.js              Hiển thị tên ứng dụng và phần đầu
giao diện

  components/LocationInfo.js        Hiển thị thông tin vị trí, độ chính
xác và thời gian cập nhật

  components/TrackingInfo.js        Hiển thị thông tin của hành trình
đang theo dõi

  components/TrackingControls.js    Hiển thị các nút bắt đầu và kết
thúc hành trình
components/HistoryList.js         Hiển thị danh sách hành trình đã
lưu và các thao tác liên quan
7. Các API và xử lý chính
7.1. Expo Location
expo-location được sử dụng để: - Kiểm tra và yêu cầu quyền truy cập vị
trí. - Lấy vị trí hiện tại của thiết bị. - Theo dõi các lần cập nhật vị
trí trong khi hành trình đang hoạt động.
7.2. AsyncStorage
AsyncStorage được sử dụng để lưu dữ liệu lịch sử ngay trên thiết bị. Khi
ứng dụng khởi động, dữ liệu đã lưu được đọc lại để hiển thị.
7.3. AppState
AppState giúp ứng dụng nhận biết khi người dùng chuyển ứng dụng sang nền
hoặc quay lại ứng dụng. Trong phiên bản hiện tại, việc theo dõi GPS được
quản lý khi ứng dụng hoạt động; đây không phải cơ chế theo dõi GPS nền
liên tục.
7.4. Clipboard
Clipboard được sử dụng để sao chép thông tin hành trình, giúp người dùng
có thể dán nội dung sang ứng dụng khác.
7.5. Alert
Alert được sử dụng để thông báo tình trạng quyền GPS, kết quả sao chép
và yêu cầu xác nhận các thao tác cần thiết.
8. Hướng dẫn chạy ứng dụng
Cách 1: Chạy trên Expo Snack
1. Mở dự án GPS APP trên Expo Snack.
2. Kiểm tra các tập tin App.js, storage.js, components/ và
   utils/.
3. Kiểm tra các thư viện đã được thêm vào phần Dependencies.
4. Chạy ứng dụng bằng thiết bị hoặc môi trường tương thích.
5. Cấp quyền vị trí khi ứng dụng yêu cầu.
6. Thử bắt đầu hành trình, di chuyển thiết bị, kết thúc hành trình và
   kiểm tra lịch sử.
Lưu ý: Chức năng GPS cần thiết bị hoặc môi trường có hỗ trợ quyền truy
cập vị trí. Kết quả GPS trên trình duyệt giả lập có thể khác với thiết
bị thật.
Cách 2: Chạy dự án Expo trên máy tính (nếu đã tải mã nguồn về)
Mở PowerShell tại thư mục dự án và thực hiện:
cd "đường-dẫn-đến-thư-mục-GPS APP"
npm install
npx expo start
Sau đó: 1. Mở ứng dụng Expo Go trên điện thoại và quét mã QR, hoặc chạy
trên môi trường giả lập được hỗ trợ. 2. Cấp quyền truy cập vị trí cho
ứng dụng. 3. Kiểm tra các chức năng theo nội dung kiểm thử bên dưới.

Nếu dự án đã có sẵn các thư viện và cấu hình Expo phù hợp, không cần cài
đặt lại từng thư viện. Nếu chưa có, cài các gói được dự án sử dụng bằng
lệnh npx expo install theo phiên bản Expo SDK tương ứng.
9. Kiểm thử các chức năng
                       STT Nội dung kiểm thử     Kết quả mong đợi

                         1 Mở ứng dụng lần đầu   Ứng dụng kiểm tra và
                                                 yêu cầu quyền GPS khi
                                                 cần

                         2 Cho phép truy cập vị  Thông tin vị trí được
                           trí                   hiển thị

                         3 Từ chối quyền GPS     Ứng dụng thông báo và
                                                 không bắt đầu theo
                                                 dõi GPS

                         4 Nhấn bắt đầu hành     Trạng thái theo dõi
                           trình                 được bật và dữ liệu
                                                 hành trình được khởi
                                                 tạo

                         5 Di chuyển thiết bị    Vị trí và số lượng
                                                 tọa độ được cập nhật
                                                 khi nhận được dữ liệu
                                                 GPS hợp lệ

                         6 Nhấn kết thúc hành    Theo dõi dừng và tổng
                           trình                 quãng đường được tính

                         7 Mở lịch sử hành trình Hành trình đã lưu
                                                 được hiển thị

                         8 Thoát và mở lại ứng   Lịch sử đã lưu vẫn
                           dụng                  được đọc lại từ thiết
                                                 bị

                         9 Sao chép thông tin    Ứng dụng thông báo
                                                 sau khi sao chép

                        10 Dán nội dung đã sao   Nội dung hành trình
                           chép                  xuất hiện trong ứng
                                                 dụng đích

10. Kết quả đạt được
Ứng dụng GPS APP đã xây dựng các chức năng chính phục vụ việc theo dõi
hành trình: - Xin quyền và lấy thông tin vị trí GPS. - Hiển thị tọa độ,
độ chính xác và thời gian cập nhật. - Bắt đầu và kết thúc hành trình. -
Thu thập tọa độ và tính tổng quãng đường. - Lưu và hiển thị lịch sử hành
trình bằng AsyncStorage. - Sao chép thông tin hành trình bằng
Clipboard. - Xử lý trường hợp người dùng từ chối quyền GPS. - Tách giao
diện thành các component để mã nguồn rõ ràng, dễ bảo trì.
11. Lưu ý
- Độ chính xác và tốc độ cập nhật GPS phụ thuộc vào thiết bị, môi
  trường và tín hiệu vệ tinh.
- Khi ở trong nhà hoặc khu vực tín hiệu yếu, tọa độ có thể cập nhật
  chậm hoặc có độ chính xác thấp.
- Phiên bản hiện tại quản lý việc theo dõi khi ứng dụng hoạt động;
  không cam kết theo dõi GPS liên tục khi ứng dụng chạy nền hoặc đã
  đóng.
- Các ảnh minh họa trong README được lưu trong thư mục images/. Cần
  giữ nguyên tên file và cấu trúc thư mục để ảnh hiển thị đúng trên
  GitHub.
