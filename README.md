<p align="center"><img src="docs/FunWall_logo.png" width="128" alt="FunWall logo"></p>

# FunWall

FunWall is an Android live wallpaper that brings your photo to life with 3D depth, tilt parallax and touch-shake effects. It needs Android 7.0 or later.

## Features

- **Depth sway:** the object in your photo moves as you tilt the phone.
- **Touch shake:** paint an area of the photo and it shakes when you touch it.
- **Shape frame:** place the photo in a shape, with parts of the object sticking out past its edges.

## Tutorial: build with CodeAssist

You need the CodeAssist IDE app, [`funwall.caproj`](funwall.caproj) and your own keystore file (`.jks` or `.keystore`) with its store password, key alias and key password.

1. Open CodeAssist and import `funwall.caproj`. Install the Android Support plugin if asked.
2. Wait for the project to sync. Stay online so dependencies can download.
3. Import your keystore file into the app project.
4. Go to **More → Modules → app → Build → Build types**.
5. Open the `release` build type and set up its signing config with your keystore file, store password, key alias and key password. Save.
6. Build the release APK and install it.

**Keep your keystore private.** Never upload it or its passwords to GitHub, and keep a backup: updates must be signed with the same key.

## Using the app

1. Open FunWall and choose which wallpaper to make.
2. Choose a photo, then adjust it or paint the area that should move.
3. Tap **Set wallpaper** and apply it to your home screen and lock screen.

## Automatic GitHub build

Open the **Actions** tab, pick the latest **Build APK** run and download **FunWall-debug-apk**. This is a debug build, not signed with your keystore, so uninstall any other version first.

## Owner

**HaldarAi** (individual company)  
Owner: **Subhojit Haldar**

## Credits and license

The in-app credits name Vynn as designer and developer. Released under the [MIT License](LICENSE).
