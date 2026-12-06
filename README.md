# Clinic Pulse

**The Heartbeat of Your Clinic** · آپ کے کلینک کی دھڑکن
By Power Pulse Group.

Clinic management app for doctors and staff: live token queue, patient token link, doctor leave auto-stop, patients, prescriptions in English and Urdu, medicine stock with barcode, daily report, and license keys that set the number of doctors and branches.

## Download the test APK

Every push to `main` builds a debug APK and attaches it to a new pre-release under **Releases**.

## Layout

- `www/` – the app (single HTML file, fonts bundled for offline use)
- `android/` – Capacitor Android project
- `assets/` – app icon and splash source images
- `admin/` – Power Pulse license key generator (internal, not part of the app)

## Build locally

Requires Node 24 and JDK 21.

```
npm ci
npx cap sync android
cd android && ./gradlew assembleDebug
```

After changing the icon or splash in `assets/`, run `npm run android:assets`.
