## MY NOTEBOOK -- Ứng dụng quản lý ghi chú

**1. Giới thiệu:**

- **MY NOTEBOOK** là ứng dụng quản lý ghi chú được xây dựng bằng React Native và Expo Snack. Ứng dụng cho phép người dùng tạo, xem, tìm kiếm, chỉnh sửa, phân loại, chọn nhiều và xóa ghi chú. Dữ liệu được lưu trong tệp notes.json; người dùng có thể sao lưu và khôi phục dữ liệu.

- Giao diện sử dụng với tông màu vàng -- kem, các thẻ ghi chú nền trắng và bố cục gọn gàng.

**2. Công nghệ và thư viện:**

- React Native: xây dựng giao diện ứng dụng.
- Expo: chạy và kiểm thử ứng dụng.
- expo-file-system/legacy: đọc, ghi, sao lưu và khôi phục tệp JSON.
- FlatList: hiển thị danh sách ghi chú.
- Animated và PanResponder: xử lý thao tác vuốt thẻ ghi chú.
- useState, useEffect, useRef: quản lý trạng thái và vòng đời component.

**3. Cấu trúc thư mục**

NotebookApp/

├── components/

│   ├── Header.js

│   ├── SearchBar.js

│   ├── Statistics.js

│   ├── NoteCard.js

│   ├── NoteList.js

│   └── BackupControls.js

├── services/

│   └── storage.js

├── App.js

├── package.json

└── README.md

**4. Các component và thay đổi giao diện**

**4.1. Header -- Phần đầu ứng dụng**

**Chức năng:** 

- Hiển thị tên ứng dụng MY NOTEBOOK, biểu tượng quyển sổ.
- Thay đổi giao diện: Sử dụng nền vàng, biểu tượng đặt trong ô trắng bo góc, tên ứng dụng in đậm và phần mô tả ngắn.
- Bố cục được thu gọn để dành nhiều không gian hơn cho danh sách ghi chú.

**Đoạn code minh họa:**

    <View style={styles.container}>
      <StatusBar
        backgroundColor="#F5C542"
        barStyle="dark-content"
      />

      <View style={styles.logoContainer}>
        <Text style={styles.logo}>📒</Text>
      </View>

      <View style={styles.textContainer}>
        <Text style={styles.title}>MY NOTEBOOK</Text>
        <Text style={styles.subtitle}>
          Quản lý ghi chú
        </Text>
      </View>

      <View style={styles.badge}>
        <Text style={styles.badgeText}>🐼</Text>
      </View>
    </View>

Đoạn code trên minh họa cấu trúc hiển thị; đối chiếu với Header.js
thực tế nếu tên biến hoặc cách bố trí trong dự án khác.

4.2. SearchBar -- Tìm kiếm và thêm ghi chú
Chức năng: Nhập từ khóa tìm kiếm và mở biểu mẫu tạo ghi chú mới.

Thay đổi giao diện: Thanh tìm kiếm chiếm khoảng 70% chiều ngang, nút
Thêm chiếm khoảng 30%. Nút Thêm dùng màu vàng chủ đạo, bo góc và có biểu
tượng dấu cộng.

Đoạn code minh họa:
<TextInput
  value={searchText}
  onChangeText={onSearch}
  placeholder="Tìm kiếm..."
/>

<TouchableOpacity onPress={onAdd}>
  <Text>＋ Thêm</Text>
</TouchableOpacity>
4.3. Statistics -- Thống kê và lọc danh mục
Chức năng: Hiển thị số lượng ghi chú và số lượng theo danh mục; cho
phép chọn danh mục để lọc danh sách.

Thay đổi giao diện: Các thông tin thống kê được trình bày thành
những khu vực/chip dễ quan sát. Danh mục đang chọn được làm nổi bật bằng
màu vàng.

Luồng xử lý minh họa:
<Statistics
  selectedCategory={selectedCategory}
  onSelectCategory={handleSelectCategory}
/>
4.4. NoteCard -- Thẻ ghi chú
Chức năng: - Hiển thị mã ghi chú, danh mục, thời gian cập nhật, tiêu
đề và nội dung. - Chạm vào thẻ để mở chức năng chỉnh sửa. - Vuốt sang
phải để hiện nút xóa màu đỏ. - Trong chế độ chọn nhiều, chạm thẻ để đánh
dấu chọn hoặc bỏ chọn.

Thay đổi giao diện: Thẻ có nền trắng, viền màu kem, góc bo tròn. Mã
ghi chú nằm ở hàng đầu; danh mục và thời gian nằm ở hàng kế tiếp. Tiêu
đề được in đậm, nội dung hiển thị tối đa hai dòng.

Đoạn code hiển thị mã ghi chú:
<View style={styles.idContainer}>
  <Text style={styles.idLabel}>MÃ GHI CHÚ</Text>
  <Text style={styles.idText} numberOfLines={1}>
    {note.id || 'Chưa có mã'}
  </Text>
</View>
Đoạn code xử lý chạm thẻ:
const handlePress = () => {
  if (selectionMode) {
    onToggleSelect?.(note.id);
    return;
  }

  if (isOpen.current) {
    closeSwipe();
    return;
  }

  onEdit?.(note);
};
Đoạn code xử lý vuốt:
const panResponder = useRef(
  PanResponder.create({
    onMoveShouldSetPanResponder: (_, gesture) =>
      Math.abs(gesture.dx) > 8 &&
      Math.abs(gesture.dx) > Math.abs(gesture.dy),

    onPanResponderRelease: (_, gesture) => {
      const shouldOpen = gesture.dx > 35;

      isOpen.current = shouldOpen;

      Animated.spring(translateX, {
        toValue: shouldOpen ? SWIPE_DISTANCE : 0,
        useNativeDriver: true,
      }).start();
    },
  })
).current;
4.5. NoteList -- Danh sách ghi chú
Chức năng: Hiển thị danh sách ghi chú bằng FlatList, hỗ trợ cuộn
và kết xuất từng ghi chú thông qua NoteCard.

Đoạn code minh họa:
<FlatList
  data={notes}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <NoteCard
      note={item}
      onEdit={onEdit}
      onDelete={onDelete}
    />
  )}
/>
4.6. BackupControls -- Sao lưu, khôi phục và quản lý dữ liệu
Chức năng: Cung cấp các thao tác tải lại dữ liệu, sao lưu, khôi phục
và xóa dữ liệu ghi chú. Chức năng chọn và xóa nhiều thẻ được kết nối với
trạng thái quản lý lựa chọn trong App.js.

Thay đổi giao diện: Các thao tác được bố trí thành những nút biểu
tượng nhỏ gọn, đồng bộ với tông màu vàng -- kem. Thao tác xóa dữ liệu
cần có bước xác nhận trước khi thực hiện.

Đoạn code kết nối minh họa:
<BackupControls
  onBackup={handleBackup}
  onRestore={handleRestore}
  onReload={initializeNotes}
  onDeleteFile={handleDeleteFile}
  onSelectDelete={handleDeleteSelected}
/>
5. Quản lý dữ liệu với storage.js
Ứng dụng sử dụng expo-file-system/legacy để thao tác với hai tệp:
- notes.json: dữ liệu ghi chú chính.
- notes-backup.json: dữ liệu sao lưu.
Khai báo đường dẫn:
import * as FileSystem from 'expo-file-system/legacy';

const NOTES_FILE =
  FileSystem.documentDirectory + 'notes.json';

const BACKUP_FILE =
  FileSystem.documentDirectory + 'notes-backup.json';
Lưu dữ liệu:
export const saveNotes = async (notes) => {
  try {
    if (!isValidNotes(notes)) {
      throw new Error('Dữ liệu ghi chú không hợp lệ!');
    }

    await FileSystem.writeAsStringAsync(
      NOTES_FILE,
      JSON.stringify(notes, null, 2)
    );

    return true;
  } catch (error) {
    console.log('Lỗi lưu ghi chú:', error);
    return false;
  }
};
Đọc dữ liệu:
const content =
  await FileSystem.readAsStringAsync(NOTES_FILE);

const data = JSON.parse(content);
Sao lưu và khôi phục: backupNotes() đọc dữ liệu từ notes.json
rồi ghi sang notes-backup.json. restoreNotes() đọc tệp sao lưu, kiểm
tra dữ liệu và ghi trở lại notes.json.
6. Mã ghi chú tự động
Mã ghi chú theo định dạng:
NOTE + YYYYMMDD + số thứ tự
Ví dụ:
NOTE2026120901
NOTE2026120902
NOTE2026120903
Trong đó: - NOTE: tiền tố mã ghi chú. - 2026: năm. - 12: tháng. -
09: ngày. - 01: số thứ tự ghi chú trong ngày.

Mã được tạo tự động khi mở biểu mẫu thêm ghi chú. Khi chỉnh sửa ghi chú,
mã hiện tại được giữ nguyên.

Đoạn code tạo mã theo ngày:
const generateNoteId = () => {
  const now = new Date();

  const year = now.getFullYear();
  const month = String(now.getMonth() + 1).padStart(2, '0');
  const day = String(now.getDate()).padStart(2, '0');

  const datePrefix = `NOTE${year}${month}${day}`;

  const todayNotes = notes.filter((note) =>
    String(note.id).startsWith(datePrefix)
  );

  const maxNumber = todayNotes.reduce((max, note) => {
    const match = new RegExp(`^${datePrefix}(\\d+)$`).exec(
      String(note.id)
    );

    return match
      ? Math.max(max, Number(match[1]))
      : max;
  }, 0);

  return `${datePrefix}${String(maxNumber + 1).padStart(2, '0')}`;
};
Khi chuyển đổi mã cũ, cần lưu ý sao lưu dữ liệu trước khi ghi mã mới.
Không xóa hoặc tạo lại ghi chú chỉ để đổi mã.

7. Quản lý trạng thái trong App.js
App.js là component chính, kết nối các component giao diện và các hàm
trong storage.js.

Một số trạng thái chính:
const [notes, setNotes] = useState([]);
const [selectedCategory, setSelectedCategory] = useState('Tất cả');
const [selectionMode, setSelectionMode] = useState(false);
const [selectedNoteIds, setSelectedNoteIds] = useState([]);
Tải dữ liệu khi ứng dụng khởi tạo:
useEffect(() => {
  initializeNotes();
}, []);
8. Hình ảnh giao diện
8.1. Giao diện tổng quan
Ảnh dưới đây là ảnh chụp giao diện ứng dụng được cung cấp trong quá
trình thực hiện dự án.

8.2. Các ảnh cần bổ sung khi kiểm thử
Để báo cáo thể hiện đầy đủ sự thay đổi của từng component, hãy chụp và
bổ sung ảnh thực tế vào thư mục images/:
  Tên ảnh đề xuất                     Nội dung cần chụp
  header.png                        Header và nút cài đặt

  search-add.png                    Thanh tìm kiếm và nút Thêm

  statistics.png                    Thống kê và bộ lọc danh mục

  note-card.png                     Thẻ ghi chú có mã, danh mục, ngày,
tiêu đề và nội dung

  swipe-delete.png                  Thẻ sau khi vuốt để hiện nút xóa

  selection-mode.png                Giao diện chọn nhiều ghi chú

  backup-controls.png               Các nút sao lưu, khôi phục và quản
lý dữ liệu
edit-note.png                     Biểu mẫu thêm và chỉnh sửa ghi chú
Ví dụ chèn ảnh sau khi đã thêm ảnh vào thư mục:
![Thẻ ghi chú](images/note-card.png)
9. Kiểm thử chức năng
Đánh dấu các mục sau sau khi đã kiểm tra trên ứng dụng:
- [ ] Tạo ghi chú mới.
- [ ] Mã ghi chú được tạo tự động.
- [ ] Chỉnh sửa ghi chú và giữ nguyên mã.
- [ ] Tìm kiếm theo từ khóa.
- [ ] Lọc ghi chú theo danh mục.
- [ ] Chạm thẻ để chỉnh sửa.
- [ ] Vuốt thẻ để xóa.
- [ ] Chọn nhiều ghi chú và xóa các ghi chú đã chọn.
- [ ] Dữ liệu vẫn còn sau khi khởi động lại ứng dụng.
- [ ] Sao lưu dữ liệu thành công.
- [ ] Khôi phục dữ liệu thành công.
- [ ] Xử lý trường hợp tệp dữ liệu không tồn tại hoặc JSON không hợp
  lệ.
- [ ] Chuyển đổi mã cũ sang định dạng mã mới và kiểm tra dữ liệu không
  bị mất.
10. Kết luận
Ứng dụng MY NOTEBOOK được xây dựng theo hướng chia nhỏ giao diện thành
các component để dễ quản lý và bảo trì. Dữ liệu được lưu bằng JSON thông
qua expo-file-system/legacy, đồng thời có chức năng sao lưu và khôi
phục. Giao diện vàng -- kem giúp các khu vực chức năng đồng bộ và dễ
quan sát.

Lưu ý: Các đoạn code minh họa trong tài liệu cần được đối chiếu với
phiên bản cuối cùng của từng file trong Expo Snack trước khi nộp báo
cáo. Ảnh tổng quan được đính kèm; các ảnh component còn lại cần chụp từ
phiên bản ứng dụng đã hoàn thiện.
