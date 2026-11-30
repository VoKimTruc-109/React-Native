LINGOLAND ENGLISH - Ứng dụng học từ vựng tiếng Anh bằng Flashcard và Animated API

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/flashcardapp

1. Giới thiệu

Lingoland English là ứng dụng học từ vựng tiếng Anh được xây dựng
bằng React Native và Expo. Ứng dụng cho phép người học chọn bộ từ vựng
theo chủ đề, xem từ tiếng Anh, lật Flashcard để xem nghĩa tiếng Việt,
đánh dấu trạng thái ghi nhớ và theo dõi kết quả học tập.

Ứng dụng sử dụng tông màu Baby Pink -- Milky Cream để tạo giao diện
nhẹ nhàng, dễ nhìn.

3. Cấu trúc thư mục

FlashCardApp/

├── App.js

├── components/

│   ├── DeckCard.js

│   ├── Flashcard.js

│   ├── ProgressBar.js

│   ├── StudyControls.js

│   └── ResultSummary.js

├── data/

│   └── vocabulary.js

└── screens/

    ├── HomeScreen.js
    
    └── StudyScreen.js
    
   
5. Các màn hình và component

5.1. Màn hình chọn bộ từ vựng -- HomeScreen 

Màn hình trang chủ hiển thị tên ứng dụng, banner giới thiệu và danh sách
bộ từ vựng. Người học chọn một bộ từ để bắt đầu.

![Giao diện](images/HomeScreen.png)

5.2. Component DeckCard

DeckCard là thẻ đại diện cho một bộ từ vựng. Component hiển thị biểu
tượng, tên bộ từ và thông tin của bộ từ. Khi nhấn vào thẻ, ứng dụng
chuyển sang màn hình học tương ứng.

![DeckCard](images/DeckCard.png)

5.3. Màn hình học từ vựng -- StudyScreen
StudyScreen quản lý quá trình học của bộ từ được chọn. Màn hình kết
hợp các component ProgressBar, Flashcard và StudyControls.

Các nội dung chính: - Hiển thị biểu tượng, tên và mô tả bộ từ. - Hiển
thị tiến độ hiện tại. - Hiển thị Flashcard. - Cho phép đánh dấu từ đã
nhớ hoặc cần ôn tập. - Cho phép chuyển sang từ tiếp theo hoặc quay lại
từ trước.

Ảnh giao diện StudyScreen:

5.4. Component Flashcard
Flashcard hiển thị từ tiếng Anh ở mặt trước và nghĩa tiếng Việt ở mặt
sau. Người học nhấn vào thẻ để lật mặt thẻ.

Hiệu ứng lật sử dụng: - useRef để lưu giá trị Animated.Value. -
Animated.timing() để thay đổi giá trị góc xoay. - interpolate() để
chuyển giá trị thành góc xoay từ 0deg đến 180deg. -
backfaceVisibility: 'hidden' để ẩn mặt thẻ không được hiển thị.

Ảnh mặt trước Flashcard:

Ảnh mặt sau Flashcard:

5.5. Component ProgressBar
ProgressBar hiển thị tiến độ học thông qua số thứ tự thẻ hiện tại và
tổng số thẻ. Ví dụ: 3/10 nghĩa là người học đang học thẻ thứ 3 trong
tổng số 10 thẻ.

Ảnh component ProgressBar:

5.6. Component StudyControls
StudyControls cung cấp các nút thao tác trong quá trình học: - Quay
lại: trở về thẻ trước đó. - Tiếp theo: chuyển sang thẻ kế tiếp. -
Đã nhớ: đánh dấu từ vựng đã ghi nhớ. - Cần ôn tập: đánh dấu từ
vựng cần học lại.

Trạng thái của từng từ được quản lý trong StudyScreen thông qua state
results.

Ảnh component StudyControls:

5.7. Component ResultSummary
ResultSummary xuất hiện sau khi người học hoàn thành bộ từ vựng. Màn
hình hiển thị tổng số từ, số từ đã nhớ và số từ cần ôn tập.

Hai ô thống kê có thể nhấn: - Nhấn Đã nhớ để xem danh sách từ đã
đánh dấu đã nhớ. - Nhấn Cần ôn tập để xem danh sách từ đã đánh dấu
cần ôn tập.

Màn hình còn có nút Học lại và Về trang chủ.

Ảnh màn hình kết quả:

Ảnh danh sách từ đã nhớ:

Ảnh danh sách từ cần ôn tập:

6. Các hiệu ứng Animated API
6.1. Hiệu ứng lật Flashcard
Trong Flashcard.js, Animated.Value được sử dụng để điều khiển góc
xoay của thẻ. Khi người học nhấn vào Flashcard, Animated.timing() thay
đổi giá trị từ 0 sang 180 hoặc ngược lại. Hai mặt thẻ sử dụng
interpolate() để tạo hiệu ứng xoay.
6.2. Hiệu ứng hoàn thành
Trong ResultSummary.js, Animated.parallel() chạy đồng thời hai hiệu
ứng: - Animated.spring() tạo hiệu ứng phóng to nội dung. -
Animated.timing() làm nội dung xuất hiện dần bằng cách thay đổi
opacity.
7. Quy trình sử dụng ứng dụng
1. Mở ứng dụng và chọn một bộ từ vựng ở màn hình trang chủ.
2. Xem từ tiếng Anh trên Flashcard.
3. Nhấn vào Flashcard để lật và xem nghĩa tiếng Việt.
4. Chọn Đã nhớ hoặc Cần ôn tập để phân loại từ.
5. Nhấn Tiếp theo để học từ kế tiếp hoặc Quay lại để xem từ
   trước.
6. Theo dõi tiến độ học trên ProgressBar.
7. Sau khi hoàn thành bộ từ, xem màn hình tổng kết.
8. Nhấn vào hai ô thống kê để xem danh sách từ tương ứng.
9. Chọn Học lại hoặc Về trang chủ.
8. Đối chiếu yêu cầu bài tập
  STT                     Yêu cầu                 Thành phần thực hiện
  1                       Thiết kế màn hình chọn  HomeScreen,
bộ từ vựng              DeckCard

  2                       Hiển thị Flashcard gồm  Flashcard
từ tiếng Anh và nghĩa
tiếng Việt              

  3                       Nhấn thẻ để lật bằng    Flashcard, Animated
hiệu ứng động           API

  4                       Có nút Tiếp theo và     StudyControls,
Quay lại                StudyScreen

  5                       Hiển thị tiến độ học,   ProgressBar
ví dụ 3/10              

  6                       Tạo hiệu ứng hoàn thành ResultSummary,
khi học hết bộ từ       Animated API

  7                       Có nút Đã nhớ và Cần ôn StudyControls
tập                     
8                       Có đủ các component bắt DeckCard,
buộc                    Flashcard,
ProgressBar,
StudyControls,
ResultSummary
9. Hướng dẫn chạy ứng dụng
Nếu chạy dự án bằng Expo trên máy tính, mở terminal tại thư mục dự án và
thực hiện:
npm install
npx expo start
Nếu thực hiện trên Expo Snack, mở dự án Snack và chạy ứng dụng bằng nút
Run.
10. Hướng dẫn thêm ảnh vào README trên GitHub
README sử dụng ảnh minh họa bằng đường dẫn tương đối, ví dụ:
![Màn hình HomeScreen](HomeScreen.png)
Để hình ảnh hiển thị trên GitHub:
1. Chụp ảnh màn hình thực tế của từng màn hình hoặc component.
2. Đặt tên ảnh đúng như tên được ghi trong README.
3. Tải README.md và các ảnh vào cùng thư mục gốc của repository.
4. Commit và push các tập tin lên GitHub.
5. Mở trang repository để kiểm tra nội dung và hình ảnh.
Lưu ý: Các tên ảnh trong README là tên ảnh cần chuẩn bị. Chỉ ảnh
Header.png được cung cấp kèm tài liệu hiện tại; các ảnh giao diện và
component khác cần được chụp từ ứng dụng đang chạy. Không cần tạo thêm
thư mục images.
11. Kết luận
Lingoland English vận dụng React Native Animated API để tạo hiệu ứng lật
Flashcard và hiệu ứng xuất hiện ở màn hình hoàn thành. Ứng dụng có các
chức năng chọn bộ từ, học từ vựng, theo dõi tiến độ, phân loại từ đã
nhớ/cần ôn tập và xem lại danh sách từ theo từng trạng thái.
