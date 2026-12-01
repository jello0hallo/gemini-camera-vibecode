# Xiaomi Leica Camera (Poco X5 Pro Edition)

Native Android CameraX app styled after Xiaomi's Leica Camera interface, with **Extended Digital Zoom** (unlocks 30x, 50x, or 100x software crop zoom past your phone's 10x hardware limit) and automatic **Leica Watermark** framing.

## How to turn this into an APK using GitHub (No Android Studio needed)

1. Extract this ZIP file on your phone or PC.
2. Create a new repository on [GitHub](https://github.com/new) (e.g. `leica-camera`).
3. Upload **all** files and folders from inside this extracted folder (make sure `.github/workflows/build-apk.yml` is included!).
4. Open the **Actions** tab in your GitHub repository.
5. Wait ~2–3 minutes for **Build Android APK** to turn green.
6. Click the completed workflow run, scroll down to **Artifacts**, and download **`LeicaCamera-PocoX5Pro-debug`**.
7. Extract the downloaded ZIP to get `app-debug.apk` and install it on your **Poco X5 Pro**.
