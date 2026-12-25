# Reevoo Masala: APK kevi rite banavvi

1. github.com par free account banavo, pachhi "New repository" (naam: reevoo-masala, Public).
2. "uploading an existing file" dabavi aa folder ni andar ni badhi files ane folders drag karo (`.github` folder pan). "Commit changes" dabavo.
3. Upar "Actions" tab kholo. "Build Android app" puru thay (lilu nishan) tyare ene kholo.
4. Niche "Artifacts" ma `reevoo-masala-apk` download karo. ZIP kholi `app-debug.apk` phone ma install karo.

`.github` folder dekhay nahi to: Mac par Cmd+Shift+. dabavo.

## Bhav badalva
App ma Hisab > Dukan ni vigat > "Grahako ne navo bhav moklo" mathi lakhan copy karo. GitHub par `catalog.json` kholi, pencil dabavi, junu lakhan kadhi navu muko, Commit karo. App fari kholta grahak ne navo bhav dekhay.

## Play Store
Signing key banavi GitHub ma Settings > Secrets and variables > Actions ma muko: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD` (key nu alias `reevoo`). Pachhi build ma `reevoo-masala-play-store` (AAB) pan aavshe. Key ne kyarey repository ma na muko. Icon `play-store/icon-512.png` ma chhe, privacy policy `privacy.md` ma.
