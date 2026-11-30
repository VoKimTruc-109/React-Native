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

Các nội dung chính: 

- Hiển thị biểu tượng, tên và mô tả bộ từ.

- Hiển thị tiến độ hiện tại.

- Hiển thị Flashcard.

- Cho phép đánh dấu từ đã nhớ hoặc cần ôn tập.

- Cho phép chuyển sang từ tiếp theo hoặc quay lại từ trước.

![StudyScreen](images/StudyScreen.png)

5.4. Component Flashcard

Flashcard hiển thị từ tiếng Anh ở mặt trước và nghĩa tiếng Việt ở mặt
sau. Người học nhấn vào thẻ để lật mặt thẻ.

Ảnh mặt trước 

![Flashcard](images/FlashCard.1.png)

Ảnh mặt sau 

![Flashcard](images/FlashCard.2.png)

5.5. Component ProgressBar

ProgressBar hiển thị tiến độ học thông qua số thứ tự thẻ hiện tại và
tổng số thẻ. 

Ví dụ: 3/10 nghĩa là người học đang học thẻ thứ 3 trong
tổng số 10 thẻ.

![ProgressBar](images/ProgressBar.png)

5.6. Component StudyControls

StudyControls cung cấp các nút thao tác trong quá trình học: 

- Quay lại: trở về thẻ trước đó.

- Tiếp theo: chuyển sang thẻ kế tiếp.
  
- Đã nhớ: đánh dấu từ vựng đã ghi nhớ.

- Cần ôn tập: đánh dấu từ vựng cần học lại.

![StudyControls](images/StudyControls.1.png)

![StudyControls](images/StudyControls.2.png)

5.7. Component ResultSummary

ResultSummary xuất hiện sau khi người học hoàn thành bộ từ vựng. Màn
hình hiển thị tổng số từ, số từ đã nhớ và số từ cần ôn tập.

Hai ô thống kê có thể nhấn:

- Nhấn Đã nhớ để xem danh sách từ đã
đánh dấu đã nhớ.

- Nhấn Cần ôn tập để xem danh sách từ đã đánh dấu
cần ôn tập.

Màn hình còn có nút Học lại và Về trang chủ.

Ảnh màn hình kết quả:

![ResultSummary](images/ResultSummary.1.png)

Danh sách từ đã nhớ:

![ResultSummary](images/ResultSummary.2.png)

Ảnh danh sách từ cần ôn tập:

![ResultSummary](images/ResultSummary.3.png)

6. Kết luận
Lingoland English vận dụng React Native Animated API để tạo hiệu ứng lật
Flashcard và hiệu ứng xuất hiện ở màn hình hoàn thành. Ứng dụng có các
chức năng chọn bộ từ, học từ vựng, theo dõi tiến độ, phân loại từ đã
nhớ/cần ôn tập và xem lại danh sách từ theo từng trạng thái.
