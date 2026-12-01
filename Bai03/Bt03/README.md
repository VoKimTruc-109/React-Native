# VKT PREMIUM STORE

### Đẳng cấp trong từng phong cách


 Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/screenapp
 

Ứng dụng VKT PREMIUM STORE được xây dựng bằng React Native, áp dụng kỹ thuật Responsive để giao diện tự động thích ứng với kích thước và hướng hiển thị của màn hình.

Giao diện sử dụng phong cách **Mocha Luxury**, kết hợp ba màu chủ đạo: nâu mocha, kem và vàng đồng.

---

## 1. Giới thiệu dự án

### Mục tiêu

- Hiển thị chiều rộng và chiều cao vùng hiển thị.
- Xác định giao diện đang ở chế độ ngang hay dọc.
- Thiết kế danh sách sản phẩm dưới dạng các thẻ.
- Hiển thị một cột khi vùng hiển thị hẹp và hai hoặc ba cột khi vùng hiển thị rộng.
- Tự động cập nhật giao diện khi kích thước cửa sổ thay đổi.
- Tách mỗi thẻ sản phẩm thành một Component riêng.

## 2. Cấu trúc thư mục

```
ScreenApp/
│
├── App.js
│
└── components/
    └── ProductCard.js
```

## 3. Các Component trong ứng dụng

Ứng dụng được xây dựng từ hai Component chính:

### 3.1. App Component

**Tập tin:** `App.js`

Đây là Component chính, quản lý dữ liệu sản phẩm và toàn bộ giao diện ứng dụng.

Các thành phần giao diện bên trong App:

**a. Header – Tiêu đề thương hiệu**

- Icon vương miện.
- Tên thương hiệu VKT PREMIUM STORE.
- Slogan Đẳng cấp trong từng phong cách.
- Hai đường kẻ ngang màu vàng đồng.

Hình ảnh giao diện Header:

![Header](images/Tieu-de-thuong-hieu.png)

**b. InfoBox – Thông tin màn hình**

Hiển thị:
- Chiều rộng vùng hiển thị.
- Chiều cao vùng hiển thị.
- Hướng màn hình.
- Số cột sản phẩm.

Hình ảnh giao diện InfoBox:

![InfoBox](DÁN_LINK_ẢNH_INFOBOX)

**c. Category – Danh mục sản phẩm**

Sử dụng `Pressable` để tạo các nút lựa chọn danh mục:

- TẤT CẢ
- THỜI TRANG
- PHỤ KIỆN
- MỸ PHẨM
- GIÀY DÉP

Khi người dùng chọn danh mục, ứng dụng lọc và hiển thị những sản phẩm tương ứng.

Hình ảnh giao diện Category:

![Category](DÁN_LINK_ẢNH_CATEGORY)

**d. Product List – Danh sách sản phẩm**

Sử dụng `map()` để duyệt dữ liệu và hiển thị nhiều `ProductCard`.

Số cột được điều chỉnh theo chiều rộng màn hình.

Hình ảnh danh sách sản phẩm:

![Product List](DÁN_LINK_ẢNH_PRODUCT_LIST)

### 4.2. ProductCard Component

**Tập tin:** `components/ProductCard.js`

Đây là Component được tách riêng để hiển thị thông tin từng sản phẩm.

Các thành phần bên trong ProductCard:

- `Image`: Hiển thị hình ảnh sản phẩm.
- `categoryBadge`: Hiển thị nhãn danh mục.
- `name`: Hiển thị tên sản phẩm.
- `description`: Hiển thị mô tả sản phẩm.
- `price`: Hiển thị giá sản phẩm.
- `cartIcon`: Hiển thị biểu tượng dấu cộng.

Component nhận dữ liệu thông qua Props:

```jsx
<ProductCard product={item} />
```

Nhờ đó, một Component có thể tái sử dụng để hiển thị nhiều sản phẩm khác nhau.

Hình ảnh giao diện ProductCard:

![ProductCard](DÁN_LINK_ẢNH_PRODUCTCARD)

## 5. Mối quan hệ giữa các Component

Sơ đồ cấu trúc ứng dụng:

```text
             APP COMPONENT
                  |
     +------------+------------+
     |            |            |
   Header       InfoBox     Category
                  |
             Product List
                  |
             ProductCard
                  |
        Hiển thị từng sản phẩm
```

Trong đó:
- `App` là Component chính.
- `ProductCard` là Component con được gọi và tái sử dụng trong danh sách sản phẩm.
- Header, InfoBox, Category và Product List là các khu vực giao diện được xây dựng bên trong App, không phải các Component độc lập.

## 6. Thiết kế giao diện Responsive

Ứng dụng sử dụng `useWindowDimensions()` để lấy kích thước vùng hiển thị và tự động thay đổi số cột.

| Chiều rộng màn hình | Số cột |
|---|---:|
| Nhỏ hơn 600 dp | 1 |
| Từ 600 đến dưới 900 dp | 2 |
| Từ 900 dp trở lên | 3 |

### Giao diện một cột

![Responsive 1 cột](DÁN_LINK_ẢNH_1_COT)

### Giao diện hai cột

![Responsive 2 cột](DÁN_LINK_ẢNH_2_COT)

### Giao diện ba cột

![Responsive 3 cột](DÁN_LINK_ẢNH_3_COT)

Khi kích thước cửa sổ thay đổi, `useWindowDimensions()` tự động cập nhật chiều rộng và chiều cao, giúp giao diện bố trí lại phù hợp.

## 7. Bảng màu Mocha Luxury

| Thành phần | Mã màu |
|---|---|
| Nền chính | `#F5EFE6` |
| Nâu mocha | `#49372F` |
| Nâu đậm | `#634B3D` |
| Vàng đồng | `#B58B58` |
| Nền thẻ | `#FFFCF7` |
| Chữ mô tả | `#8A7667` |
| Nền thông tin | `#E8DCCB` |

Hình ảnh giao diện sau khi thay đổi màu sắc:

![Mocha Luxury](DÁN_LINK_ẢNH_MOCHA)

## 8. Kết quả đạt được

- Hiển thị chiều rộng và chiều cao vùng hiển thị.
- Xác định hướng màn hình ngang hoặc dọc.
- Hiển thị danh sách sản phẩm.
- Tự động thay đổi bố cục một, hai hoặc ba cột.
- Tự động cập nhật giao diện khi kích thước cửa sổ thay đổi.
- Lọc sản phẩm theo danh mục.
- Tách riêng và tái sử dụng ProductCard Component.
- Thiết kế giao diện theo phong cách Mocha Luxury.

## 9. Kết luận

Thông qua bài tập, em đã vận dụng kiến thức React Native để xây dựng giao diện Responsive, sử dụng `useWindowDimensions()` để theo dõi kích thước màn hình và chia Component để tổ chức mã nguồn rõ ràng, dễ quản lý và tái sử dụng.

**VKT PREMIUM STORE – Đẳng cấp trong từng phong cách.**
