# RedRay Game

HTML game packaged as Android APK using Capacitor + GitHub Actions.

## Package Name
`ir.mza.redray`

## App Name
RedRay

## How to build APK

1. Put your game files in the `www/` folder (must have `index.html`). Replace the placeholder.
2. (Recommended) Add GitHub Secrets for signing:
   - `ANDROID_KEYSTORE_BASE64`: base64 of your .jks / .keystore file
   - `ANDROID_KEYSTORE_PASSWORD`
   - `ANDROID_KEY_ALIAS`
   - `ANDROID_KEY_PASSWORD`
3. Go to **Actions** tab → **Build APK** → **Run workflow**.
4. Download the APK from **Artifacts** after the job finishes.

### Generate keystore (if needed)
```bash
keytool -genkey -v -keystore redray.keystore -alias redray -keyalg RSA -keysize 2048 -validity 10000
```
Then: `base64 -w 0 redray.keystore` (on Linux/Mac) and add as secret.

---

Repo created for packaging the RedRay HTML game to Android.
