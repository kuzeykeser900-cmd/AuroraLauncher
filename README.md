# Aurora Launcher 1.0 — Kaynak Proje

## Android Studio'da açma
1. ZIP dosyasını çıkar.
2. Android Studio > Open ile `AuroraLauncher` klasörünü seç.
3. Android SDK 35 ve JDK 17 kurulu olsun.
4. Gradle senkronizasyonunun tamamlanmasını bekle.
5. Build > Build Bundle(s) / APK(s) > Build APK(s).

## Telefona kurma
APK'yı telefona aktar ve kur. İlk açılışta Android ana ekran uygulaması seçimini gösterirse Aurora'yı seç. Daha sonra Ayarlar > Uygulamalar > Varsayılan uygulamalar > Ana ekran uygulaması yolundan da seçebilirsin.

## Şu an çalışan özellikler
- Android launcher HOME intent-filter
- Yüklü uygulamaları listeleme ve başlatma
- Uygulama adına göre arama
- Uygulama çekmecesi
- Klasör oluşturma, uygulamaya uzun basarak klasöre ekleme, klasörden uygulama açma ve klasör silme
- Karanlık/açık tema tercihini saklama
- Izgara sütunu, simge boyutu ve geçiş süresi ayarlarını saklama
- Android duvar kâğıdı seçicisini açma

## Henüz tamamlanmayanlar
- Gerçek sistem seviyesinde uygulama açılış/kapanış animasyonlarını kontrol etme: Android, başka uygulamaların pencere animasyonlarını üçüncü taraf launcher'a tam olarak bırakmaz.
- Bildirim rozetlerinin canlı sayımı: servis iskeleti var; kullanıcıdan Bildirim erişimi izni ve rozet UI bağlantısı henüz yok.
- Ana ekranda sürükle-bırak yerleşim, widget barındırma, ikon paketi ve yedekleme.
- Gerçek cihazda derleme ve test bu ortamda yapılmadı.

## Teknik
- Kotlin, Jetpack Compose, Material 3
- minSdk 26, compileSdk 35, targetSdk 35
- JDK 17, Gradle 8.9 wrapper dağıtımı

## Telefon üzerinden APK oluşturma (GitHub Actions)
Bu çalışma ortamında Android SDK/Gradle bulunmadığı ve internet erişimi kapalı olduğu için APK burada derlenemedi. Projeye `.github/workflows/android.yml` eklendi:
1. ZIP'i telefonda çıkar.
2. GitHub'da yeni, tercihen private bir repository oluştur.
3. Çıkardığın proje dosyalarını repository'nin ana dizinine yükle ( `.github/workflows/android.yml` dahil).
4. Repository > Actions sekmesine gir. `Build Aurora APK` iş akışını seçip `Run workflow` düğmesine bas.
5. İşlem başarılı olunca ilgili çalıştırmanın sayfasındaki Artifacts bölümünden `AuroraLauncher-debug-apk` dosyasını indir.
6. ZIP içindeki `app-debug.apk` dosyasını Android telefonuna kur.
