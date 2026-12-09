## My Settings -- Ứng dụng cài đặt cá nhân

Link ứng dụng từ Expo: https://snack.expo.dev/@vkt-109/settingsapp

## 1. Giới thiệu

My Settings là ứng dụng React Native được xây dựng bằng Expo, cho phép người dùng quản lý thông tin cá nhân và tùy chỉnh các thiết lập của ứng dụng.

## Ứng dụng hỗ trợ: 
- Nhập và chỉnh sửa họ tên, email.
- Chọn ngôn ngữ Tiếng Việt hoặc English.
- Thay đổi cỡ chữ Nhỏ, Vừa hoặc Lớn.
- Chuyển đổi giao diện sáng và tối.
- Bật hoặc tắt thông báo bằng Switch.
- Lưu cấu hình bằng @react-native-async-storage/async-storage.
- Tự động khôi phục cấu hình khi mở lại ứng dụng.
- Khôi phục cài đặt mặc định với hộp thoại xác nhận.

## 2. Công nghệ và thư viện

  Công nghệ | thư viện Phiên bản Mục đích
  
  React Native : Theo Expo SDK của dự án Xây dựng ứng dụng di động
  
  react-native-paper : 4.9.2 Hỗ trợ các thành phần giao diện
  
  @expo/vector-icons : ^15.0.2 Hiển thị biểu tượng
  
  react-native-safe-area-context : ~5.7.0 Quản lý vùng hiển thị an toàn
  
  @react-native-async-storage/async-storage : 2.2.0 Lưu và đọc cấu hình cục bộ
  
## 3. Cấu trúc thư mục

My Settings/

├── App.js

├── components/

│   ├── ProfileSettings.js

│   ├── ThemeSettings.js

│   └── NotificationSettings.js

├── constants/

│   ├── colors.js

│   └── translations.js

└── services/

    └── storage.js
    
## 4. Mô tả các thành phần và đoạn code chính

## 4.1. App.js -- Thành phần chính

- App.js kết hợp các component, quản lý trạng thái cài đặt, tải dữ liệu khi ứng dụng khởi động, tự động lưu dữ liệu khi có thay đổi và hiển thị hộp thoại xác nhận khôi phục.

- Quản lý trạng thái cài đặt:

const [settings, setSettings] = useState({
  ...DEFAULT_SETTINGS,
});

const [isReady, setIsReady] = useState(false);
const [showResetModal, setShowResetModal] = useState(false);

- Tải cấu hình đã lưu khi mở ứng dụng:

useEffect(() => {
  const restoreSettings = async () => {
    try {
      const savedSettings = await loadSettings();

      if (savedSettings) {
        setSettings({
          ...DEFAULT_SETTINGS,
          ...savedSettings,
        });
      }
    } finally {
      setIsReady(true);
    }
  };

  restoreSettings();
}, []);

- Tự động lưu khi cấu hình thay đổi:

useEffect(() => {
  if (isReady) {
    saveSettings(settings);
  }
}, [settings, isReady]);

- Kết hợp các component:

<ProfileSettings
  settings={settings}
  setSettings={setSettings}
  colors={colors}
  t={t}
  fontScale={fontScale}
/>

<ThemeSettings
  settings={settings}
  setSettings={setSettings}
  colors={colors}
  t={t}
  fontScale={fontScale}
/>

<NotificationSettings
  settings={settings}
  setSettings={setSettings}
  colors={colors}
  t={t}
  fontScale={fontScale}
/>

## Hình ảnh giao diện tổng thể:

<img src="images/Giao-dien.jpg" width="300">


## 4.2. ProfileSettings.js -- Thông tin cá nhân

- Component này cho phép người dùng nhập họ tên, email và lựa chọn ngôn ngữ, cỡ chữ.

- Cập nhật họ tên và email:

const updateSetting = (key, value) => {
  setSettings(prev => ({
    ...prev,
    [key]: value,
  }));
};

- Ô nhập họ tên:

<TextInput
  value={settings.fullName}
  onChangeText={value => updateSetting('fullName', value)}
  placeholder={t.fullNamePlaceholder}
/>

- Ô nhập email:

<TextInput
  value={settings.email}
  onChangeText={value => updateSetting('email', value)}
  placeholder={t.emailPlaceholder}
  keyboardType="email-address"
  autoCapitalize="none"
/>

- Chọn ngôn ngữ:
  
<OptionButton
  label={t.vietnamese}
  selected={settings.language === 'vi'}
  onPress={() => updateSetting('language', 'vi')}
/>

<OptionButton
  label={t.english}
  selected={settings.language === 'en'}
  onPress={() => updateSetting('language', 'en')}
/>

- Chọn cỡ chữ:

<OptionButton
  label={t.small}
  selected={settings.fontSize === 'small'}
  onPress={() => updateSetting('fontSize', 'small')}
/>

<OptionButton
  label={t.medium}
  selected={settings.fontSize === 'medium'}
  onPress={() => updateSetting('fontSize', 'medium')}
/>

<OptionButton
  label={t.large}
  selected={settings.fontSize === 'large'}
  onPress={() => updateSetting('fontSize', 'large')}
/>

## Hình ảnh component thông tin cá nhân:

<img src="images/Thong-tin-ca-nhan-TV.jpg" width="300">

## Hình ảnh thay đổi ngôn ngữ và cỡ chữ:

<img src="images/Thong-tin-ca-nhan-EL.jpg" width="300">

## 4.3. ThemeSettings.js -- Cài đặt giao diện

- Component sử dụng Switch để chuyển đổi giữa chế độ sáng và tối.

- Cập nhật trạng thái giao diện:

const toggleTheme = (value) => {
  setSettings(prev => ({
    ...prev,
    isDarkMode: value,
  }));
};

- Switch chuyển đổi giao diện:

<Switch
  value={settings.isDarkMode}
  onValueChange={toggleTheme}
  trackColor={{
    false: colors.switchTrack,
    true: colors.primaryDark,
  }}
  thumbColor="#FFFFFF"
/>

## Hình ảnh chế độ sáng:

<img src="images/Che-do-sang.jpg" width="300">

## Hình ảnh chế độ tối:

<img src="images/Che-do-toi.jpg" width="300">

## 4.4. NotificationSettings.js -- Cài đặt thông báo

- Component cho phép người dùng bật hoặc tắt tùy chọn nhận thông báo.

- Cập nhật trạng thái thông báo:

const toggleNotifications = (value) => {
  setSettings(prev => ({
    ...prev,
    notifications: value,
  }));
};

- Switch bật/tắt thông báo:

<Switch
  value={settings.notifications}
  onValueChange={toggleNotifications}
  trackColor={{
    false: colors.switchTrack,
    true: colors.primaryDark,
  }}
  thumbColor="#FFFFFF"
/>

## Hình ảnh component thông báo:

<img src="images/Thong-bao.jpg" width="300">

## 4.5. storage.js -- Lưu trữ dữ liệu

- File này sử dụng AsyncStorage để lưu, đọc và xóa cấu hình cài đặt.

- Import AsyncStorage và khai báo khóa lưu trữ:

import AsyncStorage from '@react-native-async-storage/async-storage';
const SETTINGS_KEY = '@personal_settings';

- Lưu cấu hình:

export const saveSettings = async (settings) => {
  try {
    await AsyncStorage.setItem(
      SETTINGS_KEY,
      JSON.stringify(settings)
    );
  } catch (error) {
    console.log('Lỗi lưu cài đặt:', error);
  }
};

- Đọc cấu hình:

export const loadSettings = async () => {
  try {
    const data = await AsyncStorage.getItem(SETTINGS_KEY);
    return data ? JSON.parse(data) : null;
  } catch (error) {
    console.log('Lỗi đọc cài đặt:', error);
    return null;
  }
};

- Xóa cấu hình đã lưu:

export const resetSettings = async () => {
  try {
    await AsyncStorage.removeItem(SETTINGS_KEY);
  } catch (error) {
    console.log('Lỗi khôi phục cài đặt:', error);
  }
};

## 4.6. colors.js -- Màu sắc và giá trị mặc định

- File khai báo bảng màu cho giao diện sáng/tối và cấu hình mặc định của ứng dụng.

- Cấu hình mặc định:

export const DEFAULT_SETTINGS = {
  fullName: '',
  email: '',
  language: 'vi',
  fontSize: 'medium',
  isDarkMode: false,
  notifications: true,
};

## Hình ảnh màu sắc giao diện:

- Giao diện sáng
  
<img src="images/Sang.jpg" width="300">

- Giao diện tối

<img src="images/Toi.jpg" width="300">

## 4.7. translations.js -- Nội dung đa ngôn ngữ

- File chứa nội dung hiển thị bằng Tiếng Việt và English. App.js lấy nội dung tương ứng theo lựa chọn của người dùng.

const t = TRANSLATIONS[settings.language] || TRANSLATIONS.vi;

- Cỡ chữ được điều chỉnh bằng hệ số:
  
const fontScale = {
  small: 0.85,
  medium: 1,
  large: 1.2,
}[settings.fontSize] || 1;

## 4.8. Khôi phục cài đặt mặc định

- Khi người dùng nhấn nút khôi phục, ứng dụng hiển thị hộp thoại xác nhận.
- Nếu người dùng đồng ý, ứng dụng xóa cấu hình cũ, lưu cấu hình mặc định và cập nhật giao diện.

- Mở hộp thoại:
  
const handleReset = () => {
  setShowResetModal(true);
};

- Xác nhận khôi phục:
  
const confirmReset = async () => {
  await resetSettings();

  const defaultData = { ...DEFAULT_SETTINGS };
  await saveSettings(defaultData);

  setSettings(defaultData);
  setShowResetModal(false);
};

## Hình ảnh hộp thoại xác nhận:

<img src="images/Khoi-phuc.jpg" width="300">

## Hình ảnh sau khi khôi phục:

<img src="images/Sau-khi-khoi-phuc.jpg" width="300">

## 5. Kiểm thử ứng dụng

STT   Nội dung kiểm thử           Kết quả mong đợi

1     Nhập họ tên và email        Hiển thị đúng thông tin đã nhập

2     Chọn English                Nội dung giao diện chuyển sang tiếng Anh

3     Chọn cỡ chữ Nhỏ, Vừa, Lớn   Kích thước chữ thay đổi tương ứng

4     Bật/tắt giao diện tối       Màu sắc giao diện thay đổi

5     Bật/tắt thông báo           Switch thể hiện đúng trạng thái

6     Đóng và mở lại ứng dụng     Các cài đặt đã lưu được khôi phục

7     Nhấn nút khôi phục          Hiển thị hộp thoại xác nhận

8     Xác nhận khôi phục          Các cài đặt trở về giá trị mặc định

## Kết quả kiểm thử lưu dữ liệu: 
Thực hiện nhập thông tin, thay đổi ngôn ngữ, cỡ chữ, giao diện và trạng thái thông báo. Sau đó đóng ứng dụng hoàn toàn và mở lại để kiểm tra dữ liệu.

## Ảnh chụp màn hình trước khi đóng ứng dụng

<img src="images/Truoc.jpg" width="300">

## Ảnh chụp màn hình sau khi mở lại ứng dụng 

<img src="images/Sau.jpg" width="300">

## 6. Hướng dẫn chạy ứng dụng

- Cài đặt các dependencies của dự án.
- Mở dự án bằng Expo Snack hoặc môi trường Expo đã cấu hình.
- Chạy ứng dụng trên thiết bị hoặc môi trường được hỗ trợ.
- Thay đổi các tùy chọn và kiểm tra giao diện.
- Đóng ứng dụng, mở lại và kiểm tra khả năng khôi phục dữ liệu.

## Kết luận: My Settings cung cấp các chức năng quản lý thông tin cá nhân và tùy chỉnh trải nghiệm sử dụng. Ứng dụng sử dụng AsyncStorage để lưu cấu hình cục bộ, tự động đọc lại khi khởi động và hỗ trợ khôi phục cài đặt mặc định có xác nhận.
