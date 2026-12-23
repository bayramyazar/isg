# Saha Gözlem Android

## APK oluşturma

GitHub deposuna `android/` klasörü dahil olmak üzere proje dosyalarını yükleyin. `main` dalına gönderince **Android APK** iş akışı otomatik çalışır. İsterseniz GitHub'da **Actions → Android APK → Run workflow** ile elle başlatın. Tamamlanan çalışmanın `saha-gozlem-apk` artifact'inden `app-debug.apk` dosyasını indirip Android telefona yükleyebilirsiniz.

Yerel derleme için Node.js 20+, JDK 21 ve Android SDK gerekir:

```sh
npm ci
npm run android:apk
```
