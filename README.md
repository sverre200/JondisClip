# Munin

Always-on game clipping for Windows. It quietly keeps the last few minutes of your screen and sound, and saves them when you press a hotkey (F8). It's built to stay out of your game's way.

## Download

**[Download Munin for Windows](https://github.com/sverre200/JondisClip/releases/latest/download/Munin-Setup.exe)** (the installer).

1. Run the file you downloaded. Windows may say "Windows protected your PC", because the app isn't signed. Click **More info**, then **Run anyway**. You only need to do this once.
2. Choose where your clips should be saved, or keep the standard folder, and continue to **Install**. It installs for you only and needs no administrator rights.
3. Start **Munin** from the Start menu. It is now in the system tray, by the clock. Press **F8** to save the last 5 minutes.

Requires Windows 10 or 11, 64-bit. A fuller guide, `README.txt`, is installed with the app, in `%LOCALAPPDATA%\Programs\Munin` (paste that into File Explorer's address bar).

Would you rather not install anything? The [release page](https://github.com/sverre200/JondisClip/releases/latest) has it as a zip, marked "without an installer": unzip the folder somewhere it can stay and double-click `Munin.exe`.

## Already have it from a zip, or from when it was called JondisClip?

Click **Update** as usual. Your copy installs itself properly, with your settings, library and clips as they are. If you had unzipped it somewhere yourself, it then asks once whether to remove the old program files from that folder. You don't need to download anything by hand.

## Updates

Munin tells you when a newer version exists. Click **Update** in the notification, in the tray icon's menu or in Settings → Updates. It downloads the newest version, checks that it really is Munin's own, installs it and restarts, and keeps your clips and settings. You get the newest version in one go, however many you skipped; if an update fails, the version you had is put back.

## Removing Munin

Windows Settings → Apps → Installed apps → Munin → **Uninstall**, or Settings → Updates → Uninstall in the app. Your recordings and settings are kept unless you tick otherwise, so installing again brings everything back.

## Something not working?

Recording uses your graphics card's video encoder. It's tested on AMD Radeon and Intel Arc; NVIDIA should work but hasn't been tested. If the tray icon shows a warning or recording doesn't start, [open an issue](https://github.com/sverre200/JondisClip/issues/new) or message whoever gave you Munin, and attach the log file:

```
%LOCALAPPDATA%\Munin\munin.log
```

Paste that path into File Explorer's address bar to find it.

## Privacy

No account, no telemetry, nothing is uploaded. The update check only asks GitHub for the latest version number, and can be turned off in Settings.
