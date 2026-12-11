# Pixel Studio (phone app) + ESP32 player

## Get the APK (pick one)

**A. Android Studio (easiest to understand)**
1. Install Android Studio. Install Node.js (nodejs.org).
2. In this folder run:  `npm install`  then  `npx cap sync android`
3. Android Studio -> Open -> choose the `android` folder. Wait for Gradle to finish.
4. Phone: Settings -> Developer options -> USB debugging ON, plug in, press the green Run button.
   (Or Build -> Build APK(s), then copy `android/app/build/outputs/apk/debug/app-debug.apk` to the phone and open it.)

**B. GitHub, no Android Studio**
Make a free GitHub repo, upload this whole folder, open the Actions tab, run "Build APK",
download the `pixel-studio-apk` artifact, unzip, install `app-debug.apk` on the phone.

After editing `www/index.html`, run `npx cap sync android` and rebuild.

## ESP32
Open `pixel_player/pixel_player.ino`, type your Wi-Fi name/password at the top, upload.
The display shows its address (e.g. 192.168.1.50). Type that in the app's step 4.
Phone and ESP32 must be on the same Wi-Fi (a phone hotspot works too).
If the Wi-Fi can't be reached, the board creates a network "PixelCat" (password pixelcat1), address 192.168.4.1
(the phone then has no internet, so the Claude prompt won't work while connected to it).

Tip: the page also works on a computer. Open `www/index.html` in Chrome to try it.
