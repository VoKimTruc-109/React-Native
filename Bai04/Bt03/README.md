# BÀI 4 -- ỨNG DỤNG QUẢN LÝ SINH VIÊN (STUDENT MANAGER)

 Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/studentapp

## 1. Giới thiệu

- **Student Manager** là ứng dụng quản lý lớp học và sinh viên được xây dựng bằng React Native trên Expo Snack.
- Ứng dụng sử dụng **`expo-sqlite`** để lưu trữ dữ liệu trên thiết bị iOS/Android, tổ chức mã nguồn theo các module `database`, `components` và `screens`.
- Ứng dụng đáp ứng các chức năng: quản lý lớp học, quản lý sinh viên, tìm kiếm, lọc, sắp xếp, thống kê, kiểm tra dữ liệu đầu vào, chống trùng mã sinh viên và lưu dữ liệu sau khi khởi động lại.

## 2. Công nghệ sử dụng

-   React Native và Expo Snack.
-   JavaScript.
-   `expo-sqlite`: tạo và thao tác cơ sở dữ liệu SQLite trên thiết bị.

## 3. Cấu trúc dự án

``` text
StudentApp/
├── database/
│   └── database.js
├── components/
│   ├── Header.js
│   ├── ClassList.js
│   ├── ClassForm.js
│   ├── StudentList.js
│   ├── StudentForm.js
│   ├── SearchBar.js
│   └── Statistics.js
├── screens/
│   ├── HomeScreen.js
│   ├── ClassesScreen.js
│   ├── StudentsScreen.js
│   └── StatisticsScreen.js
└── App.js
```

- `App.js` điều phối các màn hình và trạng thái ứng dụng.
- Thư mục `components` chứa các thành phần giao diện có thể tái sử dụng.
- Thư mục `screens` tổ chức các màn hình/chức năng.
- `database/database.js` phụ trách khởi tạo cơ sở dữ liệu và các thao tác dữ liệu, tách biệt với giao diện.

**Ảnh Giao diện**

<img src="images/giao-dien.jpg" width="300">

## 4. Thiết kế cơ sở dữ liệu

- Cơ sở dữ liệu gồm hai bảng có quan hệ một--nhiều: một lớp có thể có nhiều sinh viên; mỗi sinh viên thuộc một lớp thông qua `class_id`.

### 4.1. Bảng `classes`

  -----------------------------------------------------------------------
  Trường                  Kiểu dữ liệu            Ý nghĩa
  ----------------------- ----------------------- -----------------------
  `id`                    INTEGER PRIMARY KEY     Mã lớp, khóa chính
                          AUTOINCREMENT           

  `name`                  TEXT NOT NULL UNIQUE    Tên lớp, không để trống
                                                  và không trùng
  -----------------------------------------------------------------------

### 4.2. Bảng `students`

  -----------------------------------------------------------------------
  Trường                  Kiểu dữ liệu            Ý nghĩa
  ----------------------- ----------------------- -----------------------
  `id`                    INTEGER PRIMARY KEY     Mã bản ghi sinh viên,
                          AUTOINCREMENT           khóa chính

  `class_id`              INTEGER NOT NULL        Khóa ngoại tham chiếu
                                                  `classes.id`

  `code`                  TEXT NOT NULL UNIQUE    Mã sinh viên, không
                                                  trùng

  `fullname`              TEXT NOT NULL           Họ và tên

  `email`                 TEXT                    Email

  `phone`                 TEXT                    Số điện thoại

  `score`                 REAL NOT NULL DEFAULT 0 Điểm sinh viên
  -----------------------------------------------------------------------

### 4.3. Code tạo bảng

- Trong `database/database.js`, cơ sở dữ liệu được mở bằng `expo-sqlite` và bật kiểm tra khóa ngoại:

``` javascript
import { Platform } from 'react-native';
import * as SQLite from 'expo-sqlite';

const getDatabase = async () => {
  if (Platform.OS === 'web') return null;

  const db = await SQLite.openDatabaseAsync('studentmanager.db');
  await db.execAsync('PRAGMA foreign_keys = ON;');

  return db;
};
```

- Câu lệnh tạo hai bảng:

``` sql
CREATE TABLE IF NOT EXISTS classes (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL UNIQUE
);

CREATE TABLE IF NOT EXISTS students (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  class_id INTEGER NOT NULL,
  code TEXT NOT NULL UNIQUE,
  fullname TEXT NOT NULL,
  email TEXT,
  phone TEXT,
  score REAL NOT NULL DEFAULT 0,
  FOREIGN KEY (class_id)
    REFERENCES classes(id)
    ON DELETE CASCADE
);
```

-   `classes.id`: là khóa chính của bảng lớp.
-   `students.class_id`: là khóa ngoại tham chiếu đến `classes.id`.
-   `ON DELETE CASCADE`: quy định sinh viên thuộc lớp sẽ bị xóa theo khi lớp bị xóa.
-   `UNIQUE` trên `students.code`: ngăn mã sinh viên bị trùng ở cấp cơ sở dữ liệu.

## 5. Các chức năng quản lý lớp học

### 5.1. Hiển thị danh sách lớp

- `ClassList.js` nhận danh sách lớp từ màn hình cha và hiển thị từng lớp.
- Mỗi mục có thao tác sửa và xóa.

**Ảnh Danh sách lớp học**

<img src="images/danh-sach-lop.jpg" width="300">

### 5.2. Thêm lớp học

- `ClassesScreen.js` quản lý trạng thái hiển thị biểu mẫu.
- `ClassForm.js`nhận dữ liệu tên lớp và gọi hàm thêm lớp khi người dùng lưu.

``` javascript
const [formVisible, setFormVisible] = useState(false);
const [editingClass, setEditingClass] = useState(null);

const handleAdd = () => {
  setEditingClass(null);
  setFormVisible(true);
};
```

**Ảnh Thêm lớp học**

<img src="images/them-lop-hoc.jpg" width="300">

**Ảnh Thêm lớp học thành công**

<img src="images/them-thanh-cong.jpg" width="300">

### 5.3. Sửa lớp học

Khi chọn sửa, màn hình lưu lớp đang chọn vào `editingClass`, sau đó mở
biểu mẫu với dữ liệu hiện tại để người dùng cập nhật.

``` javascript
const handleEdit = (item) => {
  setEditingClass(item);
  setFormVisible(true);
};
```

**Ảnh Sửa lớp học**

<img src="images/sua-lop-hoc.jpg" width="300">

**Ảnh Sửa lớp học thành công**

<img src="images/sua-thanh-cong.jpg" width="300">

### 5.4. Xóa lớp học

- Ứng dụng yêu cầu xác nhận trước khi xóa.
- Thao tác xóa được thực hiện thông qua hàm trong module cơ sở dữ liệu; quan hệ khóa ngoại được thiết lập với `ON DELETE CASCADE`.

**Ảnh Xóa lớp học**

<img src="images/xoa-lop-hoc.jpg" width="300">

**Ảnh Xóa lớp học thành công**

<img src="images/xoa-thanh-cong.jpg" width="300">

## 6. Các chức năng quản lý sinh viên

### 6.1. Hiển thị danh sách sinh viên

- `StudentList.js` sử dụng `FlatList` để hiển thị dữ liệu sinh viên.
- Mỗi mục hiển thị các thông tin chính như mã sinh viên, họ tên, lớp và điểm; đồng thời cung cấp thao tác sửa và xóa.

**Ảnh Danh sách sinh viên**

<img src="images/danh-sach-sinh-vien.jpg" width="300">

### 6.2. Thêm sinh viên

- `StudentForm.js` cung cấp các trường mã sinh viên, họ tên, email, số điện thoại, điểm và lớp.
- Sau khi kiểm tra dữ liệu, biểu mẫu gọi hàm thêm sinh viên từ `App.js`/module cơ sở dữ liệu.

**Ảnh Thêm sinh viên**

<img src="images/them-sinh-vien.jpg" width="300">

**Ảnh Thêm sinh viên thành công**

<img src="images/them-sv-thanh-cong.jpg" width="300">

### 6.3. Sửa sinh viên

- Khi người dùng chọn sửa, biểu mẫu được mở với dữ liệu sinh viên hiện tại.
- Sau khi lưu, danh sách được tải/cập nhật lại để phản ánh thông tin mới.

**Ảnh Sửa sinh viên**

<img src="images/sua-sinh-vien.jpg" width="300">

**Ảnh Sửa sinh viên thành công**

<img src="images/sua-thanh-cong.jpg" width="300">

### 6.4. Xóa sinh viên

- Ứng dụng hiển thị hộp thoại xác nhận trước khi xóa sinh viên.
- Sau khi xóa thành công, danh sách được cập nhật.

**Ảnh Xác nhận xóa sinh viên**

<img src="images/xoa-sinh-vien.jpg" width="300">

**Ảnh Xóa thành công**

<img src="images/xoa-thanh-cong.jpg" width="300">

## 7. Tìm kiếm, lọc và sắp xếp

- Các điều khiển tìm kiếm, lọc và sắp xếp được tổ chức trong `SearchBar.js`;
- `StudentsScreen.js` quản lý giá trị tìm kiếm, lớp đang chọn và kiểu sắp xếp, sau đó cập nhật danh sách hiển thị.

### 7.1. Tìm kiếm theo mã sinh viên

- Từ khóa được đối chiếu với trường `code`.

``` javascript
const keyword = searchText.trim().toLowerCase();

const matchedByCode = student.code
  .toLowerCase()
  .includes(keyword);
```

**Ảnh Tìm kiếm sv theo mã**

<img src="images/tim-kiem-sv-theo-ma.jpg" width="300">

### 7.2. Tìm kiếm theo họ tên

- Từ khóa cũng được đối chiếu với trường `fullname`, không phân biệt chữ hoa/chữ thường.

``` javascript
const matchedByName = student.fullname
  .toLowerCase()
  .includes(keyword);
```

**Ảnh Tìm kiếm sv theo tên**

<img src="images/tim-kiem-sv-theo-ten.jpg" width="300">

### 7.3. Lọc sinh viên theo lớp

- Danh sách chỉ hiển thị sinh viên có `class_id` tương ứng với lớp được chọn.
- Khi chọn chế độ tất cả, ứng dụng hiển thị lại toàn bộ sinh viên.

``` javascript
const filteredStudents = students.filter((student) => {
  return selectedClass === 'all'
    || String(student.class_id) === String(selectedClass);
});
```
**Ảnh Lọc sv theo lớp**

<img src="images/loc-sinh-vien-theo-lop.jpg" width="300">

### 7.4. Sắp xếp theo họ của tên

- Ứng dụng hỗ trợ sắp xếp tên theo thứ tự tăng dần hoặc giảm dần.
- So sánh chuỗi sử dụng locale tiếng Việt.

``` javascript
const sortedByName = [...students].sort((a, b) =>
  a.fullname.localeCompare(b.fullname, 'vi')
);
```
**Ảnh Sắp xếp theo chữ cái đầu**

<img src="images/sap-xep-sv-theo-chu-cai-dau.jpg" width="300">

### 7.5. Sắp xếp theo điểm

- Điểm được so sánh theo kiểu số, hỗ trợ thứ tự tăng dần hoặc giảm dần.

``` javascript
const sortedByScore = [...students].sort(
  (a, b) => Number(a.score) - Number(b.score)
);
```
**Ảnh sắp xếp theo điểm**

<img src="images/sap-xep-sv-theo-diem.jpg" width="300">

## 8. Thống kê theo lớp

- `StatisticsScreen.js` và `Statistics.js` trình bày số lượng sinh viên và điểm trung bình của từng lớp.
- Truy vấn `LEFT JOIN` giúp lớp chưa có sinh viên vẫn xuất hiện trong kết quả thống kê.

``` sql
SELECT
  c.id,
  c.name,
  COUNT(s.id) AS studentCount,
  COALESCE(AVG(s.score), 0) AS averageScore
FROM classes c
LEFT JOIN students s ON s.class_id = c.id
GROUP BY c.id, c.name
ORDER BY c.id;
```
**Ảnh Thống kê theo lớp**

<img src="images/thong-ke-theo-lop.jpg" width="300">

## 9. Kiểm tra dữ liệu đầu vào và mã sinh viên trùng

- Biểu mẫu kiểm tra các trường bắt buộc, định dạng email/số điện thoại theo quy tắc của ứng dụng, điểm hợp lệ trong khoảng 0--10 và lớp được chọn.
- Cơ sở dữ liệu đồng thời đặt `UNIQUE` cho `students.code`; nếu mã đã tồn tại, thao tác thêm/sửa bị từ chối và ứng dụng hiển thị thông báo.

- Ví dụ kiểm tra điểm:

``` javascript
const score = Number(formData.score);

if (!Number.isFinite(score) || score < 0 || score > 10) {
  throw new Error('Điểm phải nằm trong khoảng từ 0 đến 10.');
}
```
**Ảnh  Kiểm tra dữ liệu đầu vào**

<img src="images/kiem-tra-du-lieu-dau-vao.jpg" width="300">

- Ví dụ thêm dữ liệu bằng tham số:

``` javascript
await db.runAsync(
  `INSERT INTO students
   (class_id, code, fullname, email, phone, score)
   VALUES (?, ?, ?, ?, ?, ?)`,
  [
    class_id,
    code,
    fullname,
    email,
    phone,
    score,
  ]
);
```
**Ảnh Kiểm tra mã sinh viên trùng**

<img src="images/kiem-tra-ma-sinh-vien-trung.jpg" width="300">

## 10. Sử dụng truy vấn SQL có tham số

- Các giá trị do người dùng nhập được truyền qua dấu `?` và mảng tham số, không ghép trực tiếp vào chuỗi SQL.
- Ví dụ cập nhật sinh viên:

``` javascript
await db.runAsync(
  `UPDATE students
   SET class_id = ?, code = ?, fullname = ?,
       email = ?, phone = ?, score = ?
   WHERE id = ?`,
  [
    class_id,
    code,
    fullname,
    email,
    phone,
    score,
    id,
  ]
);
```

- Ví dụ tìm kiếm theo mã hoặc họ tên:

``` javascript
const rows = await db.getAllAsync(
  `SELECT *
   FROM students
   WHERE code LIKE ? OR fullname LIKE ?`,
  [`%${keyword}%`, `%${keyword}%`]
);
```

- Tên cột sắp xếp được chọn từ danh sách cố định trong mã nguồn; không lấy trực tiếp tên cột từ nội dung người dùng nhập.

## 11. Dữ liệu mẫu và kiểm thử lưu trữ

- Dữ liệu khởi tạo gồm ít nhất **3 lớp** và **20 sinh viên** (SV001--SV020). Khi chạy trên iPhone/Android, dữ liệu được lưu trong SQLite với tên cơ sở dữ liệu `studentmanager.db`.

- Quy trình kiểm thử lưu trữ:

1.  Thêm một lớp kiểm thử có tên `Kiểm thử SQLite`.
2.  Thêm sinh viên `SV021` và gán vào lớp vừa tạo.
3.  Đóng ứng dụng/Expo Go hoàn toàn.
4.  Mở lại ứng dụng.
5.  Kiểm tra lớp `Kiểm thử SQLite` và sinh viên `SV021` vẫn còn.

- Bản Web của Expo Snack sử dụng `localStorage` làm phương án tương thích; kiểm thử SQLite thực tế được thực hiện trên thiết bị di động bằng Expo Go.

**Ảnh Kiểm tra lưu dữ liệu 1**

<img src="images/kiem-tra-luu-du-lieu.1.jpg" width="300">

**Ảnh Kiểm tra lưu dữ liệu 1**

<img src="images/kiem-tra-luu-du-lieu.2.jpg" width="300">
