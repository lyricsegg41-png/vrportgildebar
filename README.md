# GlideBar VR (Meta Quest)

A GlideBar-style Launchpad + dock for Meta Quest, as a normal Android **panel app** (APK).

* **Launchpad**: every installed app (normal apps and Quest VR apps), with search. Tap = open. Long-press = pin to the dock.
* **Dock**: pinned apps, grows when you point at an icon with the controller.
* **Looks**: tile style, icon size, names, columns, wallpaper/color/gradient backdrop, blur, darkness, dock size and magnification.
* **Themes**: import `.theme` files made with *GlideBar Themes* on your PC (colors, wallpaper picture and the Launchpad look carry over).

## Get the APK (no Android setup needed)
1. Create a new repository on github.com and upload everything in this folder (keep the `.github` folder).
2. Open the repo's **Actions** tab, run **Build APK** (it also runs on every push).
3. When it finishes, open the run and download the artifact **GlideBarVR-apk**. Unzip it to get `app-debug.apk`.

(Or open this folder in Android Studio and use Build > Build APK.)

## Install on the Quest
1. Turn on **Developer Mode** (Meta Horizon phone app > Devices > Developer Mode).
2. Install with SideQuest, Meta Quest Developer Hub, or: `adb install app-debug.apk`
3. In the headset: **Library > Unknown Sources > GlideBar VR**.

## Importing a theme
Copy a `.theme` file to the headset (Meta Quest Developer Hub, SideQuest file manager, or `adb push my.theme /sdcard/Download/`),
then in GlideBar VR: dock gear > **Import .theme**.

## The overlay limit (important)
Quest does not let apps draw over a running full-screen VR app; only Meta's own system UI can. GlideBar VR therefore runs as a
floating panel in Home that you can keep open beside your other 2D windows. It can launch any app, but it can't float above a game.
