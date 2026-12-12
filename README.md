# اپ راننده (Flutter)

## راه‌اندازی
1. Flutter SDK (نسخه ۳.۲۲ به بعد) را نصب کنید.
2. در پوشه‌ای خالی: `flutter create driver_app --platforms=android`
3. محتوای `lib/` و `pubspec.yaml` این پروژه را جایگزین کنید.
4. `flutter pub get`
5. در `lib/config.dart` آدرس سرور را بگذارید.
6. در `android/app/src/main/AndroidManifest.xml` داخل تگ manifest اضافه کنید:
   `<uses-permission android:name="android.permission.INTERNET"/>`
7. در `android/app/build.gradle` مقدار `minSdkVersion` را روی 23 بگذارید (برای secure storage).
8. `flutter run`

## قرارداد API (برای بک‌اند)
| متد | مسیر | بدنه | پاسخ |
|---|---|---|---|
| POST | /auth/request-otp | {phone} | 200 |
| POST | /auth/verify-otp | {phone, code} | {token, driver: {...} یا null} |
| POST | /drivers/me | {first_name, last_name, plate_number} | driver |
| POST | /drivers/me/status | {odometer_km, fuel_level(0-4), technical_inspection_due, periodic_service_due, insurance_due, license_renewal_due, recorded_at} | 200 |

تاریخ‌ها میلادی (YYYY-MM-DD) ارسال می‌شوند؛ نمایش در اپ شمسی است.
