# Galeri (Android 11+)

Tasarıma uygun galeri uygulaması: Kitaplık (Yıllar/Aylar/Günler/Tümü), Koleksiyonlar, Anılar,
Albümler, Harita, Akıllı Arama, Gizli albüm (parmak izi/ekran kilidi), Son Silinenler,
fotoğraf bilgisi (EXIF + mini harita), düzenleyici (filtreler + kırpma), açık/koyu tema.

## APK'yı GitHub ile derleme
1. github.com'da yeni bir **boş** depo oluştur (ör. `galeri`).
2. Bu klasörün **içindekileri** (`.github` klasörü dahil) depoya yükle.
   - Git ile: `git init && git add . && git commit -m "ilk" && git branch -M main && git remote add origin <depo-adresi> && git push -u origin main`
3. Depoda **Actions** sekmesine gir. "APK derle" çalışır (5-10 dk). Çalışmazsa "Run workflow" butonuna bas.
4. Bitince çalışmanın sayfasındaki **Artifacts → Galeri-apk** dosyasını indir, zip'ten `app-release.apk` çıkar.
5. APK'yı telefona at, aç, "bilinmeyen kaynaklardan yüklemeye izin ver" de, kur.

Derleme hata verirse Actions sayfasındaki hata günlüğünü kopyalayıp gönder.
