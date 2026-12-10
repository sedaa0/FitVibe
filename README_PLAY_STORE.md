# FitVibe — Google Play Store (.aab) Derleme Rehberi

Bu paket, FitVibe web uygulamasının Google Play Store'a yüklenebilecek **Capacitor Android** ve **PWA** projesine dönüştürülmüş halidir.

## Gereksinimler (Kendi Bilgisayarınızda)
1. **Node.js** (v18+)
2. **Android Studio** (Android SDK 34+ ve Java JDK 17+)
3. **Google Play Console** geliştirici hesabı

## Adım 1: Android Projesini Oluşturun
Bu klasörün içinde terminal açıp şu komutları çalıştırın:
```bash
npm install
npx cap add android
npx cap sync android
```

## Adım 2: Kamera ve Mikrofon İzinlerini Ekleyin
`android/app/src/main/AndroidManifest.xml` dosyasını açın ve `android-extras/AndroidManifest-permissions.xml` içindeki `CAMERA`, `RECORD_AUDIO` ve `INTERNET` izinlerini `<manifest>` etiketi içine ekleyin. (Böylece fotoğraftan kalori hesaplama ve sesli asistan Android içinde sorunsuz çalışır.)

## Adım 3: İmzalı `.aab` (Android App Bundle) Üretin
1. `npx cap open android` ile projeyi **Android Studio**'da açın.
2. Menüden **Build > Generate Signed Bundle / APK...** yolunu izleyin.
3. **Android App Bundle** seçin, yeni bir **Keystore (.jks)** oluşturup şifrelerini güvenli bir yerde saklayın.
4. **release** derlemesini seçin. Üretilen `app-release.aab` dosyasını Google Play Console'a yükleyebilirsiniz.

## Alternatif (Hızlı Yol): PWA + Bubblewrap (TWA)
`www/` klasörünü bir HTTPS alan adına (örn. Vercel / Netlify / Cloudflare Pages) yüklerseniz, `manifest.webmanifest` ve `sw.js` hazır olduğu için **PWABuilder.com** üzerinden tek tıkla Play Store `.aab` paketi de alabilirsiniz.
