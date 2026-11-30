# VKT SHOP – Ứng dụng mua sắm Thời trang và Mỹ phẩm

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/shoppingapp

## 1. Giới thiệu

VKT SHOP là ứng dụng mua sắm trực tuyến được xây dựng bằng React Native. Ứng dụng hỗ trợ người dùng xem sản phẩm, tìm hiểu thông tin chi tiết, thêm sản phẩm vào giỏ hàng, điều chỉnh số lượng và thực hiện đặt hàng.

Ứng dụng kinh doanh các mặt hàng như:
- Túi xách
- Quần áo nữ
- Chân váy, đầm
- Giày dép
- Mỹ phẩm và chăm sóc da
- Nước hoa

## 2. Công nghệ sử dụng

- React Native
- Expo Snack
- Redux Toolkit
- React Redux
- React Navigation
- JavaScript

## 3. Cấu trúc thư mục

```
ShoppingApp
├── App.js
├── assets/
│   └── banner.png
├── data/
│   └── products.js
├── redux/
│   ├── store.js
│   └── cartSlice.js
├── components/
│   ├── ProductCard.js
│   ├── ProductDetail.js
│   ├── CartItem.js
│   ├── CartBadge.js
│   └── CartSummary.js
├── screens/
│   ├── HomeScreen.js
│   ├── DetailScreen.js
│   ├── CartScreen.js
│   ├── CheckoutScreen.js
│   └── SuccessScreen.js
└── navigation/
    └── AppNavigator.js
```

## 4. Mô tả các màn hình

### 4.1. Màn hình trang chủ (HomeScreen)

Hiển thị banner quảng cáo, danh mục sản phẩm và danh sách sản phẩm. Người dùng có thể lựa chọn danh mục và nhấn vào sản phẩm để xem thông tin chi tiết.

**Giao diện trang chủ:**

![Trang chủ](images/HomeScreen.png)

### 4.2. Màn hình chi tiết sản phẩm (DetailScreen)

Hiển thị hình ảnh, tên, giá, mô tả và đánh giá sản phẩm. Người dùng có thể thêm sản phẩm vào giỏ hàng.

**Giao diện chi tiết sản phẩm:**

![Chi tiết sản phẩm](images/DetailScreen.png)

### 4.3. Màn hình giỏ hàng (CartScreen)

Hiển thị danh sách sản phẩm đã chọn, số lượng và tổng tiền. Người dùng có thể tăng, giảm số lượng hoặc xóa sản phẩm khỏi giỏ hàng.

**Giao diện giỏ hàng:**

![Giỏ hàng](images/CartScreen.png)

### 4.4. Màn hình thanh toán (CheckoutScreen)

Hiển thị thông tin người nhận, phương thức thanh toán và thông tin đơn hàng trước khi xác nhận đặt hàng.

**Giao diện thanh toán:**

![Thanh toán](images/CheckoutScreen.png)

### 4.5. Màn hình đặt hàng thành công (SuccessScreen)

Thông báo đặt hàng thành công và hiển thị thông tin tổng số lượng, tổng tiền của đơn hàng.

**Giao diện đặt hàng thành công:**

![Đặt hàng thành công](images/SuccessScreen.png)

## 5. Mô tả các Component

### 5.1. ProductCard

- Hiển thị hình ảnh sản phẩm.
- Hiển thị tên và giá sản phẩm.
- Cho phép người dùng chọn sản phẩm để xem chi tiết.

**Giao diện Component:**

![ProductCard](images/ProductCard.png)

### 5.2. ProductDetail

- Hiển thị thông tin chi tiết sản phẩm.
- Hiển thị hình ảnh, tên, giá và mô tả.
- Hỗ trợ thao tác thêm sản phẩm vào giỏ hàng.

**Giao diện Component:**

![ProductDetail](images/ProductDetail.png)

### 5.3. CartItem

- Hiển thị từng sản phẩm trong giỏ hàng.
- Cho phép tăng hoặc giảm số lượng.
- Cho phép xóa sản phẩm.

**Giao diện Component:**

![CartItem](images/CartItem.png)

### 5.4. CartBadge

- Hiển thị số lượng sản phẩm trong giỏ hàng.
- Tự động cập nhật khi người dùng thêm hoặc xóa sản phẩm.

**Giao diện Component:**

![CartBadge](images/CartBadge.1.png)
![CartBadge](images/CartBadge.2.png)

### 5.5. CartSummary

- Hiển thị tổng số lượng sản phẩm.
- Tính tổng tiền đơn hàng.
- Cung cấp nút chuyển đến màn hình thanh toán.

**Giao diện Component:**

![CartSummary](images/CartSummary.png)


## 7. Kết quả thực hiện

Sau khi hoàn thành, ứng dụng VKT SHOP có các chức năng:

- Hiển thị danh sách sản phẩm.
- Xem thông tin chi tiết sản phẩm.
- Thêm sản phẩm vào giỏ hàng.
- Tăng, giảm số lượng sản phẩm.
- Xóa sản phẩm khỏi giỏ hàng.
- Tự động tính tổng số lượng và tổng tiền.
- Hiển thị số lượng sản phẩm trên biểu tượng giỏ hàng.
- Thực hiện quy trình thanh toán mô phỏng.
- Hiển thị thông báo đặt hàng thành công.

## 8. Kết luận

Ứng dụng VKT SHOP giúp vận dụng kiến thức React Native, xây dựng Component, điều hướng giữa các màn hình và quản lý trạng thái toàn cục bằng Redux Toolkit. Qua đó, hoàn thiện một ứng dụng mua sắm thời trang và mỹ phẩm với các chức năng cơ bản.
