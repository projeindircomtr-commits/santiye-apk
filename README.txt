Salman Şantiye Stok - Cordova WebView Projesi

Bu paket APK değildir. Cordova kaynak proje dosyalarıdır.
Uygulama açılış adresi:
https://projeindir.com.tr/stok/

Özellikler:
- Hafif Cordova WebView
- Kamera / galeri dosya seçimi için Android izinleri
- İndirme ve yazdırma için dış bağlantı izinleri
- Ağ durumu kontrolü
- Hata durumunda tekrar dene butonu
- Android için config.xml hazır

Kurulum:
1) Bilgisayarda Node.js kur
2) Cordova kur:
   npm install -g cordova
3) Proje klasöründe:
   npm install
   cordova platform add android
   cordova prepare android
   cordova build android
4) APK çıktısı:
   platforms/android/app/build/outputs/apk/

Notlar:
- Sitedeki input type="file" + capture="environment" alanları Android WebView içinde çalışır.
- Yazdırma işlemi site tarafındaki window.print() veya PDF sayfası ile yapılır.
- İndirme işlemi site linkleri üzerinden yürür.
- Site SSL ile açıldığı için önerilen kullanım HTTPS'dir.
