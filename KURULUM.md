# Telefondan Bilgisayarsız Gerçek APK Alma (GitHub Actions)

1. Telefon tarayıcısından **github.com**'a gir ve yeni bir repo (depo) aç (ör: `ezan-vakti`).
2. Bu zip'in içindeki tüm dosya ve klasörleri (`.github` klasörü dahil!) repo'ya yükle.
3. GitHub'da üstteki **Actions** sekmesine dokun.
4. **"Build Ezan Vakti APK"** çalışmasını bekle (~3–5 dakika).
5. Yeşil tik (✓) çıkınca çalışmanın içine gir, en alttaki **`Artifacts → ezan-vakti-apk`** bölümüne dokunarak gerçek **`.apk`** dosyasını telefonuna indir ve kur!

Not: `.github/workflows/build.yml` dosyası Gradle 8.7 ile otomatik derler; bilgisayar veya Android Studio gerekmez.
