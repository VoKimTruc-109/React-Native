## MY NOTEBOOK -- Ứng dụng quản lý ghi chú

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/notebookapp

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

**4.1. Giao diện tổng quan :** 

Ảnh dưới đây là ảnh chụp giao diện ứng dụng được cung cấp trong quá trình thực hiện dự án.

**Hình ảnh Giao diện**

<img src="images/Giao-dien.jpg" width="300">

**4.2. Header -- Phần đầu ứng dụng**

**Chức năng:** 

- Hiển thị tên ứng dụng MY NOTEBOOK, biểu tượng quyển sổ.
- Sử dụng nền vàng, biểu tượng đặt trong ô trắng bo góc, tên ứng dụng in đậm và phần mô tả ngắn.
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

**Hình ảnh Header**

<img src="images/Header.jpg" width="300">

**4.3. SearchBar -- Tìm kiếm và thêm ghi chú**

**Chức năng:**

- Nhập từ khóa tìm kiếm và mở biểu mẫu tạo ghi chú mới.
- Thanh tìm kiếm chiếm khoảng 70% chiều ngang, nút Thêm chiếm khoảng 30%.
- Nút Thêm dùng màu vàng chủ đạo, bo góc và có biểu tượng dấu cộng.

**Đoạn code minh họa:**

      <Text style={styles.searchIcon}>🔍</Text>

      <TextInput
        style={styles.input}
        placeholder="Tìm kiếm..."
        placeholderTextColor="#8C8577"
        value={value}
        onChangeText={onChangeText}
        autoCorrect={false}
        returnKeyType="search"
        numberOfLines={1}
      />

        <TouchableOpacity
          style={[
            styles.addButton,
            selectionMode && styles.disabledButton,
          ]}
          onPress={openAddModal}
          disabled={loading || processing || selectionMode}
          activeOpacity={0.8}
        >
          <Text style={styles.addButtonIcon}>＋</Text>
          <Text style={styles.addButtonText}>Thêm</Text>
        </TouchableOpacity>

**Hình ảnh SearchBar** 

<img src="images/SearchBar.jpg" width="300">

- Hình ảnh tìm kiếm theo tên **Danh mục**

<img src="images/SearchBar.1.jpg" width="300">

- Hình ảnh tìm kiếm theo tên **Danh sách**

<img src="images/SearchBar.2.jpg" width="300">

**4.4. Statistics -- Thống kê và lọc danh mục**

**Chức năng:** 

- Hiển thị số lượng ghi chú và số lượng theo danh mục; cho phép chọn danh mục để lọc danh sách.
- Các thông tin thống kê được trình bày thành những khu vực/chip dễ quan sát.
- Danh mục đang chọn được làm nổi bật bằng màu vàng.

**Đoạn code minh họa:**

  const statistics = {};

  notes.forEach((note) => {
    const category = note.category?.trim() || 'Chưa phân loại';
    statistics[category] = (statistics[category] || 0) + 1;
  });

  const categoryList = Object.entries(statistics);handleSelectCategory}


       <TouchableOpacity
        style={[
          styles.totalCard,
          selectedCategory === null && styles.totalCardActive,
        ]}
        activeOpacity={0.8}
        onPress={() => onSelectCategory?.(null)}
        >

**Hình ảnh Statistics** 

<img src="images/Statistics.jpg" width="300">
        
**4.5. NoteCard -- Thẻ ghi chú**

**Chức năng:** 

- Hiển thị mã ghi chú, danh mục, thời gian cập nhật, tiêu đề và nội dung.
- Chạm vào thẻ để mở chức năng chỉnh sửa.
- Vuốt sang phải để hiện nút xóa màu đỏ.
- Trong chế độ chọn nhiều, chạm thẻ để đánh dấu chọn hoặc bỏ chọn.

**Giao diện:** 

- Thẻ có nền trắng, viền màu kem, góc bo tròn.
- Mã ghi chú nằm ở hàng đầu; danh mục và thời gian nằm ở hàng kế tiếp.
- Tiêu đề được in đậm, nội dung hiển thị tối đa hai dòng.

**Đoạn code minh họa:**

- Hiển thị mã ghi chú, danh mục, thời gian cập nhật, tiêu đề và nội dung.

{/* MÃ GHI CHÚ */}
<View style={styles.idContainer}>
  <Text style={styles.idLabel}>MÃ GHI CHÚ</Text>
  <Text style={styles.idText} numberOfLines={1}>
    {note.id || 'Chưa có mã'}
  </Text>
</View>

{/* DANH MỤC VÀ NGÀY CẬP NHẬT */}
<View style={styles.topRow}>
  <View style={styles.categoryBadge}>
    <Text style={styles.categoryText} numberOfLines={1}>
      {note.category || 'Chưa phân loại'}
    </Text>
  </View>

  <Text style={styles.date}>
    {formatDate(note.updatedAt)}
  </Text>
</View>

{/* TIÊU ĐỀ */}
<Text style={styles.title} numberOfLines={1}>
  {note.title}
</Text>

{/* NỘI DUNG */}
<Text style={styles.content} numberOfLines={2}>
  {note.content}
</Text>>

- Chạm vào thẻ để mở chức năng chỉnh sửa.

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

- Đoạn giao diện gọi hàm khi người dùng chạm:

<Pressable
  style={styles.cardContent}
  onPress={handlePress}
>

- Đoạn nhận diện thao tác vuốt:

const panResponder = useRef(
  PanResponder.create({
    onMoveShouldSetPanResponder: (_, gesture) =>
      Math.abs(gesture.dx) > 8 &&
      Math.abs(gesture.dx) > Math.abs(gesture.dy),

    onPanResponderMove: (_, gesture) => {
      const nextX = isOpen.current
        ? SWIPE_DISTANCE + gesture.dx
        : gesture.dx;

      translateX.setValue(
        Math.max(0, Math.min(SWIPE_DISTANCE, nextX))
      );
    },

    onPanResponderRelease: (_, gesture) => {
      let shouldOpen = isOpen.current;

      if (gesture.dx > 35) {
        shouldOpen = true;
      } else if (gesture.dx < -25) {
        shouldOpen = false;
      }

      isOpen.current = shouldOpen;

      Animated.spring(translateX, {
        toValue: shouldOpen ? SWIPE_DISTANCE : 0,
        useNativeDriver: true,
      }).start();
    },
  })
).current;

- Đoạn hiển thị nút xóa:

{!selectionMode && (
  <View style={styles.deleteBackground}>
    <TouchableOpacity
      style={styles.deleteButton}
      onPress={handleDelete}
      activeOpacity={0.8}
    >
      <Text style={styles.trashIcon}>🗑️</Text>
    </TouchableOpacity>
  </View>
)}

- Đoạn xử lý chọn/bỏ chọn:

if (selectionMode) {
  onToggleSelect?.(note.id);
  return;
}

- Đoạn hiển thị dấu tích:

{selectionMode && (
  <View style={styles.selectionRow}>
    <View
      style={[
        styles.checkbox,
        selected && styles.checkboxSelected,
     ]}
    >
      {selected && (
        <Text style={styles.checkIcon}>✓</Text>
      )}
    </View>

    <Text style={styles.selectHint}>
      {selected ? 'Đã chọn ghi chú' : 'Chạm để chọn'}
    </Text>
  </View>
)}

**Hình ảnh NoteCard** 

- Hiển thị mã ghi chú, danh mục, thời gian cập nhật, tiêu đề và nội dung.

<img src="images/NoteCard.1.jpg" width="300">

- Chạm vào thẻ để mở chức năng chỉnh sửa.

<img src="images/NoteCard.2.jpg" width="300">

- Vuốt sang phải để hiện nút xóa màu đỏ.

<img src="images/NoteCard.3.jpg" width="300">

- Trong chế độ chọn nhiều, chạm thẻ để đánh dấu chọn hoặc bỏ chọn.

<img src="images/NoteCard.4.jpg" width="300">

**4.6. NoteList -- Danh sách ghi chú**

**Chức năng:**

- Hiển thị danh sách ghi chú bằng FlatList, hỗ trợ cuộn và kết xuất từng ghi chú thông qua NoteCard.

**Đoạn code minh họa:**

<FlatList
  data={notes}
  keyExtractor={(item) => item.id.toString()}
  extraData={{ selectionMode, selectedNoteIds }}

  renderItem={({ item }) => (
    <NoteCard
      note={item}
      onEdit={onEdit}
      onDelete={onDelete}
      selectionMode={selectionMode}
      selected={selectedNoteIds.includes(item.id)}
      onToggleSelect={onToggleSelect}
    />
  )}

  showsVerticalScrollIndicator={false}
  contentContainerStyle={styles.listContent}
/>

**Hình ảnh NoteList với 10 ghi chú** 

<img src="images/NoteList.jpg" width="300">

**4.7. BackupControls -- Sao lưu, khôi phục và quản lý dữ liệu**

**Chức năng:**

- Cung cấp các thao tác tải lại dữ liệu, sao lưu, khôi phục và xóa dữ liệu ghi chú.
- Chức năng chọn và xóa nhiều thẻ được kết nối với trạng thái quản lý lựa chọn trong App.js.

**Giao diện:**

- Các thao tác được bố trí thành những nút biểu tượng nhỏ gọn, đồng bộ với tông màu vàng-kem.
- Thao tác xóa dữ liệu cần có bước xác nhận trước khi thực hiện.

**Đoạn code minh họa:**

- Cung cấp các thao tác tải lại dữ liệu, sao lưu, khôi phục và xóa dữ liệu ghi chú.

const actions = [
  {
    icon: '↻',
    label: 'Tải lại',
    color: '#9B7617',
    background: '#FFF0BD',
    onPress: onReload,
  },
  {
    icon: '☁',
    label: 'Sao lưu',
    color: '#9B7617',
    background: '#FFF0BD',
    onPress: onBackup,
  },
  {
    icon: '↓',
    label: 'Khôi phục',
    color: '#9B7617',
    background: '#FFF0BD',
    onPress: onRestore,
  },
  {
    icon: '☷',
    label: 'Chọn xóa',
    color: '#C33E36',
    background: '#FCE6E3',
    onPress: onSelectDelete,
  },
];

- Thao tác xóa dữ liệu cần có bước xác nhận trước khi thực hiện.

const confirmDeleteFile = () => {
  Alert.alert(
    'Xóa dữ liệu',
    'Bạn có chắc chắn muốn xóa toàn bộ dữ liệu ghi chú hiện tại không?',
    [
      {
        text: 'Hủy',
        style: 'cancel',
      },
      {
        text: 'Xóa',
        style: 'destructive',
        onPress: onDeleteFile,
      },
    ]
  );
};

**Hình ảnh BackupControls** 

<img src="images/BackupControls.1.jpg" width="300">

- Thao tác xóa dữ liệu cần có bước xác nhận trước khi thực hiện.

<img src="images/BackupControls.2.jpg" width="300">

**5. Quản lý dữ liệu với storage.js**

Ứng dụng sử dụng expo-file-system/legacy để thao tác với hai tệp: 
- notes.json: dữ liệu ghi chú chính.
- notes-backup.json: dữ liệu sao lưu.
- Xử lý trường hợp tệp dữ liệu không tồn tại hoặc JSON không hợp lệ.

**Đoạn code minh họa:**

import * as FileSystem from 'expo-file-system/legacy';

const NOTES_FILE =
  FileSystem.documentDirectory + 'notes.json';

const BACKUP_FILE =
  FileSystem.documentDirectory + 'notes-backup.json';
  
- Lưu dữ liệu:

export const saveNotes = async (notes) => {
  try {
    if (!isValidNotes(notes)) {
      throw new Error('Dữ liệu ghi chú không hợp lệ!');
    }

    await FileSystem.writeAsStringAsync(
      NOTES_FILE,
      JSON.stringify(notes, null, 2)
    );

    console.log('Đã lưu notes.json thành công!');
    return true;
  } catch (error) {
    console.log('Lỗi lưu ghi chú:', error);
    return false;
  }
};

- Đọc dữ liệu:

export const loadNotes = async () => {
  try {
    const fileInfo =
      await FileSystem.getInfoAsync(NOTES_FILE);

    if (!fileInfo.exists) {
      await saveNotes(initialNotes);
      return initialNotes;
    }

    const content =
      await FileSystem.readAsStringAsync(NOTES_FILE);

    const data = JSON.parse(content);

    if (!isValidNotes(data)) {
      console.log('Dữ liệu JSON không hợp lệ!');
      await saveNotes(initialNotes);
      return initialNotes;
    }

    console.log('Đọc notes.json thành công!');
    return data;
  } catch (error) {
    console.log('Lỗi đọc dữ liệu:', error);
    await saveNotes(initialNotes);
    return initialNotes;
  }
};

- Sao lưu

export const backupNotes = async () => {
  try {
    const fileInfo =
      await FileSystem.getInfoAsync(NOTES_FILE);

    if (!fileInfo.exists) {
      console.log('Không tìm thấy notes.json để sao lưu!');
      return false;
    }

    const content =
      await FileSystem.readAsStringAsync(NOTES_FILE);

    const data = JSON.parse(content);

    if (!isValidNotes(data)) {
      console.log('Dữ liệu notes.json không hợp lệ!');
      return false;
    }

    await FileSystem.writeAsStringAsync(
      BACKUP_FILE,
      JSON.stringify(data, null, 2)
    );

    console.log('Sao lưu thành công!');
    return true;
  } catch (error) {
    console.log('Lỗi sao lưu:', error);
    return false;
  }
};

- Khôi phục:

export const restoreNotes = async () => {
  try {
    const backupInfo =
      await FileSystem.getInfoAsync(BACKUP_FILE);

    if (!backupInfo.exists) {
      console.log('Không tìm thấy file sao lưu!');
      return null;
    }

    const content =
      await FileSystem.readAsStringAsync(BACKUP_FILE);

    const data = JSON.parse(content);

    if (!isValidNotes(data)) {
      console.log('File sao lưu không hợp lệ!');
      return null;
    }

    const success = await saveNotes(data);

    if (!success) {
      return null;
    }

    console.log('Khôi phục thành công!');
    return data;
  } catch (error) {
    console.log('Lỗi khôi phục:', error);
    return null;
  }
};

- Hàm backupNotes() kiểm tra sự tồn tại của tệp notes.json, sau đó đọc dữ liệu, kiểm tra tính hợp lệ và ghi dữ liệu vào tệp notes-backup.json để tạo bản sao lưu.
- Hàm restoreNotes() kiểm tra tệp sao lưu có tồn tại hay không, đọc và kiểm tra dữ liệu, sau đó sử dụng hàm saveNotes() để ghi dữ liệu đã khôi phục trở lại notes.json.

**Hình ảnh storage** 

- Lưu dữ liệu:

<img src="images/storage.1.jpg" width="300">

- Đọc dữ liệu:

<img src="images/storage.2.jpg" width="300">

- Sao lưu:

<img src="images/storage.3.jpg" width="300">

- Khôi phục:

<img src="images/storage.4.jpg" width="300">


**6. Mã ghi chú tự động**

- Mã ghi chú theo định dạng: NOTE + YYYYMMDD + số thứ tự
- Ví dụ:

NOTE2026120901,
NOTE2026120902,
NOTE2026120903

Trong đó: 
- NOTE: tiền tố mã ghi chú.
- 2026: năm.
- 12: tháng.
- 09: ngày.
- 01: số thứ tự ghi chú trong ngày.

- Mã được tạo tự động khi mở biểu mẫu thêm ghi chú. Khi chỉnh sửa ghi chú, mã hiện tại được giữ nguyên.

**Đoạn code minh họa:**

- Tạo mã ghi chú tự động theo ngày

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
    const number = Number(String(note.id).slice(datePrefix.length));
    return Number.isFinite(number) ? Math.max(max, number) : max;
  }, 0);

  return `${datePrefix}${String(maxNumber + 1).padStart(2, '0')}`;
};

- Hiển thị mã tự động trên từng thẻ ghi chú

<View style={styles.idContainer}>
  <Text style={styles.idLabel}>
    MÃ GHI CHÚ
  </Text>

  <Text
    style={styles.idText}
    numberOfLines={1}
  >
    {note.id || 'Chưa có mã'}
  </Text>
</View>

**Hình ảnh Mã ghi chú tự động** 

- Mã được tạo tự động khi mở biểu mẫu thêm ghi chú.

<img src="images/Ma-ghi-chu.1.jpg" width="300">

- Khi chỉnh sửa ghi chú, mã hiện tại được giữ nguyên.

<img src="images/Ma-ghi-chu.2.jpg" width="300">

- Hiển thị mã tự động trên thẻ ghi chú.

<img src="images/Ma-ghi-chu.3.jpg" width="300">

**7. Quản lý trạng thái trong App.js**

App.js là component chính, kết nối các component giao diện và các hàm trong storage.js.

**Một số trạng thái chính:**

export default function App() {
  const [notes, setNotes] = useState([]);
  const [searchText, setSearchText] = useState('');
  const [selectedCategory, setSelectedCategory] = useState(null);

  const [loading, setLoading] = useState(true);
  const [processing, setProcessing] = useState(false);
  const [message, setMessage] = useState('Đang khởi tạo ứng dụng...');

  // Chọn nhiều ghi chú
  const [selectionMode, setSelectionMode] = useState(false);
  const [selectedNoteIds, setSelectedNoteIds] = useState([]);

  // Thêm ghi chú
  const [addVisible, setAddVisible] = useState(false);
  const [newId, setNewId] = useState('');
  const [newTitle, setNewTitle] = useState('');
  const [newContent, setNewContent] = useState('');
  const [newCategory, setNewCategory] = useState('');

  // Sửa ghi chú
  const [editVisible, setEditVisible] = useState(false);
  const [editingNote, setEditingNote] = useState(null);
  const [editId, setEditId] = useState('');
  const [editTitle, setEditTitle] = useState('');
  const [editContent, setEditContent] = useState('');
  const [editCategory, setEditCategory] = useState('');

**Tải dữ liệu khi ứng dụng khởi tạo:**

useEffect(() => {
  initializeNotes();
}, []);

const initializeNotes = async () => {
  try {
    setLoading(true);

    const data = await loadNotes();

    if (!Array.isArray(data)) {
      throw new Error('Dữ liệu ghi chú không hợp lệ.');
    }

    setNotes(data);
    setMessage(`Đã tải ${data.length} ghi chú từ notes.json`);
  } catch (error) {
    console.log('Lỗi khởi tạo:', error);
    setMessage('Không thể đọc dữ liệu ghi chú.');

    Alert.alert(
      'Lỗi dữ liệu',
      'Không thể đọc danh sách ghi chú. Vui lòng kiểm tra lại notes.json.'
    );
  } finally {
    setLoading(false);
  }
};

9. Kiểm thử các chức năng
- Tạo ghi chú mới.
- Mã ghi chú được tạo tự động.
- Chỉnh sửa ghi chú và giữ nguyên mã.
- Tìm kiếm theo từ khóa.
- Lọc ghi chú theo danh mục.
- Chạm thẻ để chỉnh sửa.
- Vuốt thẻ để xóa.
- Chọn nhiều ghi chú và xóa các ghi chú đã chọn.
- Dữ liệu vẫn còn sau khi khởi động lại ứng dụng.
- Sao lưu dữ liệu thành công.
- Khôi phục dữ liệu thành công.
- Xử lý trường hợp tệp dữ liệu không tồn tại hoặc JSON không hợp lệ.

10. Kết luận
- Ứng dụng MY NOTEBOOK được xây dựng theo hướng chia nhỏ giao diện thành các component để dễ quản lý và bảo trì. Dữ liệu được lưu bằng JSON thông qua **expo-file-system/legacy**, đồng thời có chức năng sao lưu và khôi phục.
- Giao diện vàng -- kem giúp các khu vực chức năng đồng bộ và dễ
quan sát.
