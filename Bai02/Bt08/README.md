## VKT TRAVEL -- Ứng dụng khám phá du lịch

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/-travellingapp

## 1. Giới thiệu

- **VKT TRAVEL** là ứng dụng di động hỗ trợ người dùng khám phá các địa điểm du lịch, xem thông tin chi tiết, lưu địa điểm yêu thích và xem thông tin cá nhân.
- Ứng dụng được xây dựng bằng **React Native và Expo**, tổ chức thành nhiều khu vực chức năng và kết hợp ba kiểu điều hướng: **Tab Navigation, Drawer Navigation và Stack Navigation**.

### Mục tiêu

-   Tổ chức ứng dụng thành các màn hình chính và màn hình phụ rõ ràng.
-   Kết hợp nhiều kiểu điều hướng trong cùng một ứng dụng.
-   Tái sử dụng các component giao diện.
-   Hiển thị danh sách địa điểm bằng `FlatList`.
-   Sử dụng Flexbox để bố trí giao diện linh hoạt.

## 2. Cấu trúc mã nguồn

-Các component giao diện được tách thành những tệp riêng; phần màn hình và cấu hình điều hướng được tổ chức trong mã ứng dụng.

``` text
VKT-TRAVEL/
├── App.js
└── components/
    ├── TravelHeader.js
    ├── DestinationCard.js
    ├── CategoryList.js
    ├── FavoriteCard.js
    └── ProfileInfo.js
```

## 4. Tổ chức điều hướng

Ứng dụng kết hợp ba cấp điều hướng:

1.  **Stack Navigation:** điều hướng từ khu vực chính đến màn hình chi tiết địa điểm.
2.  **Drawer Navigation:** mở các khu vực Trang chủ, Giới thiệu, Cài đặt à Liên hệ.
3.  **Tab Navigation:** chuyển đổi giữa Trang chủ, Yêu thích và Cá nhân.

### Đoạn mã minh họa cấu hình điều hướng

Các navigator được tạo từ React Navigation:

``` jsx
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createDrawerNavigator } from '@react-navigation/drawer';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';

const Stack = createNativeStackNavigator();
const Drawer = createDrawerNavigator();
const Tab = createBottomTabNavigator();
```

**Vị trí đối chiếu trong mã nguồn:** 

- tìm các lệnh `createNativeStackNavigator`, `createDrawerNavigator`, `createBottomTabNavigator`,
- Các phần khai báo `Stack.Navigator`, `Drawer.Navigator` và `Tab.Navigator`.

### Minh chứng điều hướng Tab

Ba tab chính của ứng dụng là Trang chủ, Yêu thích và Cá nhân.

<img src="images/tab-navigation.jpg" width="300">

### Minh chứng Drawer Navigation

Drawer chứa các mục Giới thiệu, Cài đặt và Liên hệ.

<img src="images/drawer-navigation.jpg" width="300">

## 5. Các component bắt buộc

### 5.1. TravelHeader

**Vai trò:** 

- Hiển thị tiêu đề màn hình, nút mở Drawer và biểu tượng nhận diện ứng dụng.
- Header được điều chỉnh chiều cao và vùng an toàn để không che thanh trạng thái của điện thoại; hỗ trợ màu sắc theo chế độ sáng/tối.

**Tệp mã nguồn:** `components/TravelHeader.js`

Đoạn mã sử dụng component:

``` jsx
<TravelHeader
  title="..."
  openDrawer={...}
  darkMode={darkMode}
/>
```

**Ảnh TravelHeader:** 

<img src="images/travelheader.jpg" width="300">

### 5.2. DestinationCard

**Vai trò:**
- Trình bày thông tin một địa điểm du lịch dưới dạng thẻ, gồm hình ảnh, tên địa điểm và thông tin mô tả theo thiết kế của ứng dụng.
- Người dùng có thể nhấn vào thẻ để mở màn hình chi tiết và thao tác yêu thích theo chức năng đã triển khai.

**Tệp mã nguồn:** `components/DestinationCard.js`

Đoạn mã sử dụng component:

``` jsx
<DestinationCard
  item={item}
  onPress={...}
  isFavorite={...}
  onFavorite={...}
/>
```

**Thay đổi giao diện cần thể hiện:** 
-Thẻ địa điểm được bố trí bằng Flexbox, hình ảnh và nội dung có khoảng cách hợp lý, màu nền và chữ thayđổi phù hợp với chế độ sáng/tối.

**Ảnh minh chứng:** 

<img src="images/chi-tiet-dia-diem.jpg" width="300">

### 5.3. CategoryList

**Vai trò:**
- Hiển thị danh sách danh mục để người dùng chọn và lọc địa điểm theo loại hình du lịch.

**Tệp mã nguồn:** `components/CategoryList.js`

Đoạn mã sử dụng component:

``` jsx
<CategoryList
  categories={...}
  selectedCategory={...}
  onSelectCategory={...}
/>
```

**Thay đổi giao diện cần thể hiện:**

- Danh mục được trình bày thành các mục dễ nhấn; trạng thái danh mục đang chọn được phân biệt bằng màu sắc.

**Ảnh minh chứng:** 

<img src="images/categorylist.jpg" width="300">

### 5.4. FavoriteCard

**Vai trò:**

- Hiển thị từng địa điểm đã được người dùng thêm vào danh sách yêu thích.

**Tệp mã nguồn:** `components/FavoriteCard.js`

Đoạn mã sử dụng component:

``` jsx
<FavoriteCard
  item={item}
  onPress={...}
  onFavorite={...}
/>
```

**Thay đổi giao diện cần thể hiện:**

- Các địa điểm yêu thích được trình bày thành thẻ riêng, dễ quan sát và thao tác.

**Ảnh minh chứng:** 

<img src="images/yeu-thich.jpg" width="300">

### 5.5. ProfileInfo

**Vai trò:** 

- Hiển thị thông tin cá nhân của người dùng trong màn hình Cá nhân.

**Tệp mã nguồn:** `components/ProfileInfo.js`

Đoạn mã sử dụng component:

``` jsx
<ProfileInfo
  ... 
/>
```

Các props cụ thể cần giữ đúng theo định nghĩa `ProfileInfo` trong dự án.

**Thay đổi giao diện cần thể hiện:** 
- Thông tin được nhóm thành các khu vực rõ ràng, căn chỉnh bằng Flexbox và đổi màu theo chế độ sáng/tối.

**Ảnh minh chứng:** 

<img src="images/thong-tin-ca-nhan.jpg" width="300">

## 6. Các màn hình chức năng

### 6.1. Trang chủ và banner du lịch

- Trang chủ là khu vực giới thiệu ứng dụng, có banner du lịch nổi bật, danh mục và danh sách địa điểm.
- Ứng dụng có ít nhất 6 địa điểm du lịch.

<img src="images/trang-chu.jpg" width="300">

### 6.2. Danh sách địa điểm

- Danh sách địa điểm được hiển thị bằng `FlatList`, giúp trình bày nhiều mục theo dạng danh sách và tối ưu việc hiển thị.

Đoạn mã minh họa:

``` jsx
<FlatList
  data={destinations}
  renderItem={({ item }) => (
    <DestinationCard
      item={item}
      onPress={() => openDetail(item)}
    />
  )}
  keyExtractor={(item) => String(item.id)}
/>
```
<img src="images/danh-sach-dia-diem.jpg" width="300">

### 6.3. Chi tiết địa điểm

- Khi người dùng nhấn vào một địa điểm, ứng dụng điều hướng đến màn hình chi tiết bằng Stack Navigation.

<img src="images/chi-tiet-dia-diem.jpg" width="300">

### 6.4. Danh sách yêu thích

- Màn hình Yêu thích hiển thị các địa điểm người dùng đã lưu.
- Danh sách sử dụng component `FavoriteCard` và `FlatList`.

**Ảnh minh chứng bổ sung khuyến nghị:** 

<img src="images/yeu-thich.jpg" width="300">

### 6.5. Thông tin cá nhân

- Màn hình Cá nhân trình bày thông tin người dùng thông qua component `ProfileInfo`.

<img src="images/thong-tin-ca-nhan.jpg" width="300">

### 6.6. Giới thiệu

- Màn hình cung cấp thông tin giới thiệu ứng dụng VKT TRAVEL.

<img src="images/gioi-thieu.jpg" width="300">

### 6.7. Cài đặt

- Màn hình Cài đặt cho phép người dùng thay đổi tùy chọn giao diện, bao gồm chế độ sáng/tối.

<img src="images/cai-dat.jpg" width="300">

### 6.8. Liên hệ

- Màn hình hiển thị thông tin liên hệ của ứng dụng.

<img src="images/lien-he.jpg" width="300">

## 7. Thiết kế Flexbox và giao diện thích ứng

- Flexbox được sử dụng để sắp xếp các thành phần theo hàng hoặc cột, căn chỉnh nội dung và phân chia không gian.

Một số thuộc tính cần đối chiếu trong StyleSheet:

``` jsx
container: {
  flex: 1,
},

header: {
  flexDirection: 'row',
  alignItems: 'center',
  justifyContent: 'space-between',
},

content: {
  flex: 1,
}
```

- Các thuộc tính `flex`, `flexDirection`, `alignItems` và `justifyContent` giúp giao diện bố trí linh hoạt trên các kích thước màn hình khác nhau.

## 8. Chế độ sáng và tối

Ứng dụng hỗ trợ hai bảng màu. Khi người dùng thay đổi tùy chọn trong Cài
đặt, màu nền, thẻ, chữ và các thành phần giao diện được cập nhật theo
chế độ đã chọn.

**Ảnh giao diện tối -- Trang chủ:**

<img src="images/giao-dien-toi.1.jpg" width="300">

**Ảnh giao diện tối -- Yêu thích:**

<img src="images/giao-dien-toi.2.jpg" width="300">

**Ảnh giao diện tối -- Cá nhân**

<img src="images/giao-dien-toi.3.jpg" width="300">

## 10. Kết quả đạt được

Ứng dụng VKT TRAVEL đáp ứng các nội dung chính của đề bài:

-   Có trang chủ với banner du lịch.
-   Hiển thị ít nhất 6 địa điểm du lịch.
-   Có màn hình danh sách yêu thích.
-   Có giao diện thông tin cá nhân.
-   Sử dụng Tab Navigation cho 3 màn hình chính.
-   Sử dụng Drawer Navigation cho Giới thiệu, Cài đặt và Liên hệ.
-   Sử dụng Stack Navigation để mở chi tiết địa điểm.
-   Xây dựng đủ 5 component bắt buộc: `TravelHeader`, `DestinationCard`, `CategoryList`, `FavoriteCard`, `ProfileInfo`.
-   Sử dụng `FlatList` và Flexbox.
-   Có giao diện sáng/tối và hệ thống điều hướng nhất quán.
