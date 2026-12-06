# ENGLISH QUEST — APK

GitHub Actions orqali avtomatik APK yig'iladi (Capacitor 6 + Java 17).

## Qadamlar
1. GitHub'da yangi repozitoriy yarating (nomi ixtiyoriy, branch: `main`).
2. Shu papkadagi **barcha fayllarni** (`.github` papkasi bilan) repozitoriyga yuklang.
3. **Actions** bo'limiga o'ting → **Build APK** ishga tushadi (yoki **Run workflow** tugmasini bosing).
4. 4–6 daqiqadan so'ng yashil belgi chiqadi. Ishga tushish sahifasining pastidagi **Artifacts** → `english-quest-apk` ni yuklab oling.
5. ZIP ichidagi `app-debug.apk` ni telefonga o'tkazing va o'rnating (Sozlamalar → "Noma'lum manbalardan o'rnatish"ga ruxsat bering).

## Eslatma
- O'yin kodi: `www/index.html`. O'zgartirsangiz, qayta push qiling — yangi APK yig'iladi.
- Ilova nomi va ID: `capacitor.config.json` (`appName`, `appId`).
- Bu debug APK: telefonga o'rnatish uchun yetarli. Google Play uchun alohida imzolangan (release) build kerak.
