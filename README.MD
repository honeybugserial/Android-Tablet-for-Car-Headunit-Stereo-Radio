# Android Tablet Head Unit: Setup Informations

Use an Android tablet as automotive headunit

## Tested Setup

| Tablet                         | Software                              |
| ------------------------------ | ------------------------------------- |
| Lenovo Tab K11 (TB330XU)       | Stock Android 14, rooted              |

| Component       | Version                |
| --------------- | ----------------------------- |
| Magisk          | 31.1                          |
| `bt_a2dp_sink`  | 2.6                           |
| QWOP            | v6                            |
| Bluetooth AVRCP | 1.6                           |
| Bluetooth MAP   | 1.4                           |
| Phone           | Google Pixel 10a - GrapheneOS |


| Function                                               | Component                    | Section                                    |
| ------------------------------------------------------ | ---------------------------- | ------------------------------------------ |
| Bluetooth audio receiver (A2DP sink, AVRCP controller) | `bt_a2dp_sink` Magisk module | [2](#2-bluetooth-audio-receiver)           |
| Android Auto receiver                                  | Open Headunit                | [3](#3-android-auto-open-headunit)         |
| Apple CarPlay receiver                                 | DiPlay                       | [4](#4-alternative---apple-carplay-diplay) |
| Media control widget                                   | QWOP                         | [5](#5-media-widget-qwop)                  |

> [!WARNING]
> Unlocking the bootloader erases all data on the tablet. Flashing an incorrect image can render the device inoperable. Perform all setup with the vehicle parked.

## 1. Tablet Preparation H

### 1.1 Enable USB debugging

1. Open **Settings → About tablet** and tap **Build number** seven times.
2. Open **Settings → System → Developer options** and enable **USB debugging**.
3. Connect the tablet to the PC and accept the authorization prompt on the tablet.
4. Verify the connection:

```
adb devices
```


### 1.2 Root

The procedure is device-specific. Use instructions written for the exact model number. Search google / xda for root information for your device.

General sequence:

1. Back up all required data.
2. Enable **OEM unlocking** in Developer options.
3. Unlock the bootloader.
4. Obtain the boot image matching the installed firmware build. Some devices use `init_boot` in place of `boot`.
5. Patch the image with [Magisk](https://github.com/topjohnwu/Magisk/releases).
6. Flash the patched image with `fastboot`.
7. Open Magisk and verify that a version number is shown next to **Installed**.

> [!IMPORTANT]
> - Do not relock the bootloader while the device is modified. Relocking can render it inoperable.
> - If Magisk does not display a root request, grant access manually in **Magisk → Superuser**. The `su` commands in this manual require access for **Shell**.

## 2. Enable Bluetooth audio receiver profile(s) with Magisk

|                     |                                                                                                                                        |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Source**          | [Magisk-Module-for-Bluetooth-Reciever-AVRCP](https://github.com/honeybugserial/Magisk-Module-for-Bluetooth-Reciever-AVRCP)             |
| **File**            | [`bt_a2dp_sink_v2.6.zip`](https://github.com/honeybugserial/Magisk-Module-for-Bluetooth-Reciever-AVRCP/raw/main/bt_a2dp_sink_v2.6.zip) |
| **Android version** | 8 or later                                                                                                                             |
| **Root**            | Required                                                                                                                               |
| **Magisk version**  | 20.4 or later for installation.                                                                                                        |

By default, Android tablets transmit Bluetooth audio but do not receive it. The module enables the following profile roles:

| Profile                                    | Role       | Function                                                                         |
| ------------------------------------------ | ---------- | -------------------------------------------------------------------------------- |
| A2DP (Advanced Audio Distribution Profile) | Sink       | Receives stereo audio from the phone                                             |
| AVRCP (Audio/Video Remote Control Profile) | Controller | Sends play, pause and skip commands. Receives track title, artist and album art. |

### 2.1 Installation

1. Copy `bt_a2dp_sink_v2.6.zip` to the tablet. Do not extract the archive.
2. Open **Magisk → Modules → Install from storage** and select the file.
3. Reboot the tablet.

After a new installation, the module starts in SINK mode.

### 2.2 Bluetooth version

1. Open **Developer options** on the tablet and set **Bluetooth AVRCP version** to **1.6**.
2. Repeat on the phone if it runs Android. iOS has no equivalent setting.

AVRCP 1.6 is required for album art. The **Bluetooth MAP version** setting applies to message access and does not require modification.

### 2.3 Pairing

Pair the devices after completing 2.1 and 2.2. Phones cache the capabilities detected during pairing, so existing pairings must be removed.

1. Remove the existing pairing on both devices.
2. Disable and re-enable Bluetooth on both devices.
3. On the tablet, open **Settings → Connected devices → Pair new device** and keep the screen open.
4. Initiate pairing from the phone. (It may appear to be broken if the phone disconnects right away, just ensure you have the toggles below enabled phone side.)
5. On an Android phone, open the Bluetooth device details for the tablet and enable **Media audio** and **HD audio**.
6. Start playback on the phone and verify audio output from the tablet.

### 2.4 Magisk Module Operating modes

| Mode       | Function                                                               |
| ---------- | ---------------------------------------------------------------------- |
| **SINK**   | Receives audio from the phone                                          |
| **NORMAL** | Transmits audio to Bluetooth headphones and speakers (Android default) |

The modes are mutually exclusive. To change modes, open **Magisk → Modules** and tap **Action** on the module.
NOTE: The name for which mode the module is in will not change until magick is re-launched.

| Android version | Mode change takes effect |
| --------------- | ------------------------ |
| 8 to 11         | After reboot             |
| 12 and later    | Immediately              |


## 3. Android Auto: Open Headunit

The Main Launcher

|                       |                                                                                        |
| --------------------- | -------------------------------------------------------------------------------------- |
| **Source**            | [andreknieriem/open-headunit](https://github.com/andreknieriem/open-headunit/releases) |
| **Package**           | `com.andrerinas.headunitrevived`                                                       |
| **Android version**   | 4.1 or later                                                                           |
| **Root**              | Not required                                                                           |
| **Phone requirement** | Android Auto installed                                                                 |

The application was formerly named Headunit Revived.

### 3.1 Wired connection

1. Connect the phone to the tablet with USB.
2. Open Open Headunit on the tablet and tap **USB**.
3. Locate the phone in the device list and tap the button to its right to grant USB access.
4. Tap the phone's entry in the list.
5. Accept all prompts on the phone.


### 3.2 Wireless connection

1. Enable Bluetooth and Wi-Fi on both devices.
2. Pair the phone with the tablet over Bluetooth.
3. In Open Headunit, set **Settings → Wireless Connection → Wireless Mode** to **Native**.
4. Leave **Network transport** set to **WiFi Direct** (default). If the connection fails, select **Hotspot**.
5. Accept all prompts on the phone.

The connection is initiated over Bluetooth and then transferred to Wi-Fi.

Alternative wireless modes are documented in the [project wiki](https://github.com/andreknieriem/open-headunit/wiki/Wireless).

> [!NOTE]
> **Wireless Helper** mode requires Android Auto 17.3 or earlier. Later versions require a rooted phone and the workaround in the project wiki. Native mode is not affected.

## 4. Alternative - Apple CarPlay: DiPlay

|                        |                                                                          |
| ---------------------- | ------------------------------------------------------------------------ |
| **Source**             | [shihabal3amri/DiPlay](https://github.com/shihabal3amri/DiPlay/releases) |
| **Package**            | `com.shihab.diplay`                                                      |
| **Android version**    | 7.0 or later                                                             |
| **Root**               | Not required                                                             |
| **iPhone requirement** | Siri enabled                                                             |

DiPlay connects directly to the iPhone. A CarPlay dongle, an external MFi authentication chip and a jailbreak are not required.

### 4.1 iPhone configuration

Enable Siri. CarPlay does not start when Siri is disabled. Voice activation ("Hey Siri") can be disabled separately. Verify CarPlay operation after changing this setting.

### 4.2 Wired connection

1. Close Open Headunit. Only one projection application can run at a time.
2. Open DiPlay and grant the requested permissions. Microphone access is used for Siri and calls.
3. Unlock the iPhone and connect it to the tablet with a USB data cable.
4. Tap **Connect with USB**.
5. Accept the USB access prompt on the tablet.
6. Accept the **Trust** and **CarPlay** prompts on the iPhone.
7. Accept the VPN request on the tablet, if displayed. The VPN is a local interface for the USB link and does not route internet traffic.

### 4.3 Wireless connection

Supported transports: tablet hotspot, Wi-Fi Direct and shared Wi-Fi network. Configure the transport in **Settings → Connection → Connection setup**.


### 4.4 Alternative: Open Headunit with USB dongle

(Have not personally tested this)

Open Headunit supports CarPlay through a Carlinkit CPC200-CCPA or compatible USB dongle. Enable **Settings → CarPlay → USB CarPlay Box**.

Open Headunit also provides a CarPlay mode without a dongle. That mode requires a user-supplied MFi certificate and private key.

## 5. Media widget: QWOP

|                     |                                                                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Source**          | [QWOP-Android-Car-Media-Widget-Big-Buttons](https://github.com/honeybugserial/QWOP-Android-Car-Media-Widget-Big-Buttons)        |
| **File**            | [`quoo-custom-v6.apk`](https://github.com/honeybugserial/QWOP-Android-Car-Media-Widget-Big-Buttons/raw/main/quoo-custom-v6.apk) |
| **Package**         | `com.quoo.app.custom`                                                                                                           |
| **Android version** | 12 or later. Versions 7 to 11 are limited to the single-row layout.                                                             |
| **Root**            | Not required. Control of phone audio over Bluetooth requires section 2.                                                         |

QWOP is a modified build of [Quoo](https://github.com/ovibobi/quoo) widget settings has options to resize buttons and text to make it more automotive friendly.
Widget can be added in LiteDash under Settings → Home & Look → -Layout- Arrange home




## 9. APKs Enjoyments

| Application                                                                                                                                                               | Function                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [LiteDash](https://github.com/IrvingGuerra/litedash)                                                                                                                      | Vehicle dashboard launcher                                                             |
| [DiPlay](https://github.com/shihabal3amri/DiPlay/releases)                                                                                                                | Apple CarPlay receiver. No dongle required.                                            |
| [32Steps](https://github.com/nulldio/32steps) ([Github](https://github.com/nulldio/32steps))                                                                              | Set number of steps on system volume controller                                        |
| [OsmAnd](https://f-droid.org/packages/net.osmand.plus/)                                                                                                                   | Offline maps and navigation                                                            |
| [Shizuku](https://github.com/RikkaApps/Shizuku/releases)                                                                                                                  | Elevated permissions for supported applications without root                           |
| [App Manager](https://f-droid.org/packages/io.github.muntashirakon.AppManager/)                                                                                           | Package manager. Some functions require root or ADB.                                   |
| [Wireless ADB](https://play.google.com/store/apps/details?id=com.origiq.wirelessadb) ([APKPure](https://apkpure.com/wireless-adb-adb-over-tcp-ip/com.origiq.wirelessadb)) | ADB over Wi-Fi without a USB connection. Requires root.  (removed the pair code junks  |
| [Universal Installer](https://f-droid.org/en/packages/app.pwhs.universalinstaller/)                                                                                       | Installer for APK, XAPK and split APK files                                            |
| [JamesDSP (root build)](https://nightly.timschneeberger.me/jamesdsp-rootfull/)																						                                                | System-wide equalizer and audio effects. Requires root and the JamesDSP Magisk module. |

Android home screen widgets do not support video playback. Video applications require a floating window or split-screen mode.

## 10. Troubled Troubleshooting

### 10.1 Android Auto

| Symptom                                       | Corrective action                                                                                  |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Phone not detected                            | Replace the cable with a verified data cable. Confirm that the tablet supports USB host mode.      |
| Phone prompts for a file manager              | Dismiss the prompt. Set the phone's USB mode to charging only. Tap **USB** in Open Headunit again. |
| Display remains at "Android Auto is starting" | Set the video codec to **H.264** in the Open Headunit settings.                                    |

### 10.2 CarPlay

| Symptom                                  | Corrective action                                                                                                       |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Black screen or no start after pairing   | Verify that Siri is enabled on the iPhone.                                                                              |
| Wired connection drops every few seconds | Set **Settings → Connection → USB connection → iPhone charging** to **Reduced**. If the fault persists, select **Low**. |
| Unresolved fault                         | Export a report from **Settings → Diagnostics**. Review the report for personal information before publishing it.       |

### 10.3 Bluetooth receiver

| Symptom                                            | Cause                                                                      | Corrective action                                                                                                                                                    |
| -------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pairing fails, or the connection drops immediately | Module in NORMAL mode, or outdated pairing data                            | Set the module to SINK mode. Repeat [2.3](#23-pairing).                                                                                                              |
| Track information displayed without album art      | AVRCP version below 1.6, or no support in the media application            | Set AVRCP to 1.6 on both devices and repeat [2.3](#23-pairing). Android supplies album art as a URI, which some applications do not read. QWOP supports this format. |
| Low-resolution album art                           | Bluetooth cover art is commonly transferred as a 200 x 200 pixel thumbnail | None                                                                                                                                                                 |

**Verify the operating mode:**

```
adb shell "dumpsys bluetooth_manager | grep -iE 'Profile:|A2DP (Source|Sink) State'"
```

Expected result in SINK mode: `A2DP Sink State: Enabled`.

**Bluetooth does not turn on:** disable the module and reboot.

```
adb shell "su -c 'touch /data/adb/modules/bt_a2dp_sink/disable'"
adb reboot
```

Log collection and reset scripts are documented in the [module README](https://github.com/honeybugserial/Magisk-Module-for-Bluetooth-Reciever-AVRCP).


## 99. Acknowledgements

| Project                                                         | Author                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [Open Headunit](https://github.com/andreknieriem/open-headunit) | André Knieriem, based on the original headunit project by Michael Reid    |
| [DiPlay](https://github.com/shihabal3amri/DiPlay)               | shihabal3amri, based on [xcertplay](https://github.com/shilapi/xcertplay) |
| [32Steps](https://github.com/nulldio/32steps)                   | nulldio																	  |
| [Quoo](https://github.com/ovibobi/quoo)                         | ovibobi                                                                   |
| [OsmAnd](https://osmand.net/)                                   | OsmAnd and OpenStreetMap contributors                                     |
| [Magisk](https://github.com/topjohnwu/Magisk)                   | topjohnwu                                                                 |
