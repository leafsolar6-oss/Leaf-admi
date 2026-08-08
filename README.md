# Leaf Admin — Android app for inventory & orders

Native Android app for managing your Leaf Solar WooCommerce store.

## Features
- Secure login with WordPress username + Application Password (stored on device only)
- Orders: list all orders, view customer/items/total, tap to change status (pending → on-hold → processing → completed → cancelled)
- Inventory: search by name/SKU, see stock levels, set stock quantity with one tap
- Dashboard counts (orders, revenue, pending, low stock)
- Works with the live store via WooCommerce REST API

## Build the APK
1. Open Android Studio
2. File → Open → select this `leaf-admin` folder
3. Wait for Gradle sync (downloads dependencies automatically)
4. Build → Build Bundle(s)/APK(s) → Build APK(s)
5. APK: `app/build/outputs/apk/debug/app-debug.apk`

### Command line (if Gradle is installed)
```
cd leaf-admin
gradle wrapper
./gradlew assembleDebug
```

## Login
- Username: your WordPress admin username
- Password: an Application Password (wp-admin → Users → Profile → Application Passwords → Add New)
- The app only stores credentials locally on the device.

## Customise
- Store URL: `app/src/main/java/ng/leafsolar/admin/MainActivity.kt` → `Api.base`
- Brand colors: `res/values/colors.xml`
- App name/icon: `res/values/strings.xml`, `res/mipmap-anydpi-v26/`
