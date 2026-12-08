MY NOTES -- Ứng dụng ghi chú

1. Giới thiệu

MY NOTES là ứng dụng ghi chú được xây dựng bằng React Native và Expo. Ứng dụng hỗ trợ quản lý ghi chú cá nhân, phân loại nội dung, đánh dấu ghi chú quan trọng, tìm kiếm, sao chép / dán và lưu dữ liệu trên thiết bị.

Giao diện sử dụng tông màu xanh navy -- trắng, hướng đến sự đơn giản, rõ ràng và dễ sử dụng.

2. Công nghệ và API sử dụng

- React Native
- Expo
- @react-native-async-storage/async-storage: lưu ghi chú và bản
  nháp.
- expo-clipboard: sao chép và dán nội dung.
- AppState: nhận biết trạng thái hoạt động của ứng dụng.
- Keyboard: điều khiển bàn phím.
- PanResponder: xử lý thao tác vuốt trên ghi chú.
- Alert: hiển thị hộp thoại xác nhận xóa.

3. Cấu trúc thư mục
MY-NOTES/
├── App.js
├── components/
│   ├── FilterBar.js
│   ├── NoteCard.js
│   ├── NoteEditor.js
│   └── SearchBar.js
├── constants/
│   └── colors.js
└── services/
    └── storage.js
4. Mô tả các component
4.1. App.js -- Component chính
Chức năng: - Quản lý danh sách ghi chú và trạng thái giao diện. - Mở
màn hình tạo mới, chỉnh sửa và đóng trình soạn thảo. - Kết hợp tìm kiếm
với bộ lọc ghi chú. - Lưu dữ liệu và bản nháp. - Xử lý thao tác xóa,
đánh dấu quan trọng.

Một số đoạn code tiêu biểu:
const [notes, setNotes] = useState([]);
const [search, setSearch] = useState('');
const [filter, setFilter] = useState('Tất cả');
const [editorOpen, setEditorOpen] = useState(false);
Lọc ghi chú theo từ khóa và bộ lọc:
const filteredNotes = notes.filter((note) => {
  const keyword = search.toLowerCase().trim();

  const matchesSearch =
    (note.title || '').toLowerCase().includes(keyword) ||
    (note.content || '').toLowerCase().includes(keyword);

  let matchesFilter = true;

  if (filter === 'Quan trọng') {
    matchesFilter = !!note.important;
  } else if (filter === 'Bình thường') {
    matchesFilter = !note.important;
  } else if (CATEGORIES.includes(filter)) {
    matchesFilter = note.category === filter;
  }

  return matchesSearch && matchesFilter;
});
Ảnh giao diện:
Thêm ảnh chụp màn hình trang danh sách ghi chú vào thư mục
screenshots với tên home.png.

![Giao diện trang chủ](screenshots/home.png)
4.2. NoteEditor.js -- Component tạo và chỉnh sửa ghi chú
Chức năng: - Nhập tiêu đề và nội dung ghi chú. - Chọn danh mục: Học
tập, Công việc, Cá nhân hoặc Khác. - Đánh dấu ghi chú quan trọng. - Lưu
hoặc hủy thao tác. - Sao chép nội dung và dán nội dung từ Clipboard. -
Hiển thị thông báo khi khôi phục bản nháp.

Sao chép nội dung:
const handleCopy = async () => {
  if (!content.trim()) {
    Alert.alert('Thông báo', 'Chưa có nội dung để sao chép');
    return;
  }

  await Clipboard.setStringAsync(content);
  Alert.alert('Thành công', 'Đã sao chép nội dung');
};
Dán nội dung:
const handlePaste = async () => {
  const clipboardText = await Clipboard.getStringAsync();

  if (clipboardText) {
    setContent((previous) =>
      previous ? `${previous}\n${clipboardText}` : clipboardText
    );
  }
};
Ảnh giao diện cần bổ sung:
![Màn hình tạo ghi chú](screenshots/editor-create.png)
![Màn hình chỉnh sửa ghi chú](screenshots/editor-edit.png)
![Các nút sao chép và dán](screenshots/clipboard.png)
4.3. NoteCard.js -- Component hiển thị từng ghi chú
Chức năng: - Hiển thị tiêu đề, nội dung, danh mục và ngày cập
nhật. - Hiển thị biểu tượng khi ghi chú được đánh dấu quan trọng. - Chạm
vào thẻ để chỉnh sửa. - Vuốt sang trái để yêu cầu xóa. - Vuốt sang phải
để đánh dấu hoặc bỏ đánh dấu quan trọng.

Đoạn code xử lý hướng vuốt:
if (dx < -SWIPE_THRESHOLD) {
  onDelete(note.id);
} else if (dx > SWIPE_THRESHOLD) {
  onFavorite(note.id);
}
Trong đó, SWIPE_THRESHOLD là ngưỡng khoảng cách vuốt để tránh thao tác
quá nhạy.

Ảnh giao diện cần bổ sung:
![Thẻ ghi chú bình thường](screenshots/note-card-normal.png)
![Thẻ ghi chú quan trọng](screenshots/note-card-important.png)
![Thao tác vuốt trên thẻ ghi chú](screenshots/note-card-swipe.png)
4.4. FilterBar.js -- Component lọc ghi chú
Chức năng: - Hiển thị các lựa chọn lọc. - Lọc tất cả ghi chú. - Lọc
ghi chú quan trọng hoặc bình thường. - Lọc theo từng danh mục.

Đoạn code hiển thị các lựa chọn:
{FILTERS.map((item) => (
  <TouchableOpacity
    key={item}
    onPress={() => setFilter(item)}
    style={[
      styles.button,
      filter === item && styles.activeButton,
    ]}
  >
    <Text
      style={[
        styles.text,
        filter === item && styles.activeText,
      ]}
    >
      {item}
    </Text>
  </TouchableOpacity>
))}
Ảnh giao diện cần bổ sung:
![Thanh lọc ghi chú](screenshots/filter-bar.png)
![Giao diện sau khi lọc theo danh mục](screenshots/filter-category.png)
4.5. SearchBar.js -- Component tìm kiếm
Chức năng: - Nhập từ khóa tìm kiếm. - Tìm ghi chú theo tiêu đề hoặc
nội dung. - Kết hợp với bộ lọc để thu hẹp kết quả.

Ảnh giao diện cần bổ sung:
![Thanh tìm kiếm](screenshots/search-bar.png)
![Kết quả tìm kiếm](screenshots/search-result.png)
5. Mô tả các module hỗ trợ
5.1. constants/colors.js
Lưu các mã màu dùng chung và danh sách danh mục, bộ lọc.
export const COLORS = {
  navy: '#142B4A',
  blue: '#244D78',
  lightBlue: '#EAF1F8',
  white: '#FFFFFF',
  background: '#F4F7FB',
  text: '#172B46',
  gray: '#8291A5',
  border: '#E1E8F0',
  red: '#E05252',
  yellow: '#F5B942',
  green: '#278568',
};
Các danh mục ghi chú:
export const CATEGORIES = [
  'Học tập',
  'Công việc',
  'Cá nhân',
  'Khác',
];
5.2. services/storage.js
Sử dụng AsyncStorage để lưu danh sách ghi chú và bản nháp trên thiết bị.

Lưu danh sách ghi chú:
export const saveNotes = async (notes) => {
  try {
    await AsyncStorage.setItem(
      NOTES_KEY,
      JSON.stringify(notes)
    );
    return true;
  } catch (error) {
    console.log('Lỗi lưu ghi chú:', error);
    return false;
  }
};
Đọc danh sách ghi chú:
export const loadNotes = async () => {
  try {
    const data = await AsyncStorage.getItem(NOTES_KEY);
    return data ? JSON.parse(data) : [];
  } catch (error) {
    console.log('Lỗi đọc ghi chú:', error);
    return [];
  }
};
6. Các API và chức năng đã triển khai
  API / thành phần   Mục đích sử dụng
  AsyncStorage       Lưu và đọc ghi chú, lưu và khôi phục bản nháp
AppState           Theo dõi khi ứng dụng chuyển sang nền hoặc hoạt động lại
Clipboard          Sao chép và dán nội dung ghi chú
Keyboard           Ẩn bàn phím khi lưu hoặc đóng trình soạn thảo
PanResponder       Nhận biết thao tác vuốt trên thẻ ghi chú
Alert              Hiển thị thông báo và xác nhận trước khi xóa

Ví dụ theo dõi trạng thái ứng dụng:
const subscription = AppState.addEventListener(
  'change',
  (nextAppState) => {
    if (
      nextAppState === 'background' ||
      nextAppState === 'inactive'
    ) {
      // Lưu bản nháp và dữ liệu cần thiết
    }
  }
);

return () => subscription.remove();

8. Hướng dẫn chạy ứng dụng
1. Mở dự án bằng Expo Snack hoặc môi trường Expo phù hợp.
2. Kiểm tra các thư viện đã được thêm vào Dependencies:
   - @react-native-async-storage/async-storage
   - expo-clipboard
   - react-native-safe-area-context
3. Chạy ứng dụng trên Expo Go hoặc thiết bị được hỗ trợ.
4. Thử thêm, sửa, xóa, tìm kiếm, lọc và khôi phục ghi chú.
9. Kết quả
Ứng dụng MY NOTES cung cấp các chức năng quản lý ghi chú cơ bản, hỗ trợ
phân loại và tìm kiếm, thao tác Clipboard, thao tác vuốt và lưu dữ liệu
cục bộ. Giao diện được chia thành các component riêng để dễ quản lý,
chỉnh sửa và mở rộng.
Lưu ý: Các đường dẫn ảnh trong README là vị trí ảnh minh họa mẫu.
Cần tự chụp ảnh giao diện thực tế, tạo thư mục screenshots và lưu ảnh
đúng tên tương ứng để hình ảnh hiển thị khi xem README trên GitHub.
