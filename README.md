# Android Emulator SSL Interception

Intercept HTTPS traffic from Android applications using a rooted emulator with Reqable and Frida.

## Prerequisites

- [Android Studio](https://developer.android.com/studio)
- [Reqable](https://reqable.com)
- [Python 3](https://www.python.org)
- [7-Zip](https://www.7-zip.org)
- [Git](https://git-scm.com)

## Setup

### 1. Create the Emulator

1. Open Android Studio > **Device Manager** > **Create Virtual Device**
2. Select any phone hardware profile
3. Choose a system image with **API 35** or **36** (**Google Play** or **Google APIs** variant)
4. Complete the wizard and launch the emulator

### 2. Identify the Emulator Serial

```
adb devices
```

```
List of devices attached
emulator-5554   device
```

Use your serial in place of `<SERIAL>` throughout. When only one emulator is running, `-s <SERIAL>` may be omitted.

### 3. Root with rootAVD

Clone rootAVD and determine the emulator architecture:

```
git clone https://gitlab.com/newbit/rootAVD.git
cd rootAVD
adb -s <SERIAL> shell getprop ro.product.cpu.abi
```

Run rootAVD with the matching system image path:

```
rootAVD.bat system-images\android-36\google_apis_playstore\x86_64\ramdisk.img
```

After rootAVD completes:

1. Open Android Studio Device Manager > cold boot the emulator
2. Launch **Magisk** > **Settings** > enable **Zygisk**
3. Cold boot the emulator again

### 4. Install the Reqable System Certificate

1. In Reqable, open **SSL** settings and export the CA certificate as `reqable-ca.crt`
2. In the certificate dialog, set the ADB path and select **System Credentials** > **Install**

### 5. Configure the Proxy

```
adb -s <SERIAL> shell settings put global http_proxy <YOUR_PC_IP>:<REQABLE_PORT>
```

To clear the proxy:

```
adb -s <SERIAL> shell settings put global http_proxy :0
```

### 6. Install Frida Server

Determine the emulator architecture and download the matching Frida server release:

```
adb -s <SERIAL> shell getprop ro.product.cpu.abi
```

Download `frida-server-<VERSION>-android-<ARCH>.xz` from the [Frida releases page](https://github.com/frida/frida/releases/latest), extract it with 7-Zip, then deploy:

```
adb -s <SERIAL> push frida-server-<VERSION>-android-<ARCH> /data/local/tmp/frida-server
adb -s <SERIAL> shell su -c "chmod 755 /data/local/tmp/frida-server && /data/local/tmp/frida-server &"
```

### 7. Install Frida Tools and Bypass Scripts

```
pip install frida-tools
git clone https://github.com/httptoolkit/frida-interception-and-unpinning.git
```

### 8. Configure the Interception Scripts

Open `frida-interception-and-unpinning/config.js` and set the certificate and proxy values:

```javascript
const CERT_PEM = `-----BEGIN CERTIFICATE-----
<contents of reqable-ca.crt>
-----END CERTIFICATE-----`;

const PROXY_HOST = '<YOUR_PC_IP>';
const PROXY_PORT = <REQABLE_PORT>;
```

### 9. Run Frida

Identify the target application package:

```
adb -s <SERIAL> shell pm list packages | findstr <appname>
```

Launch the application under Frida with all interception scripts:

```
frida -U -f <APP_PACKAGE_ID> -l frida-interception-and-unpinning/config.js -l frida-interception-and-unpinning/android/android-proxy-override.js -l frida-interception-and-unpinning/android/android-certificate-unpinning.js -l frida-interception-and-unpinning/android/android-disable-root-detection.js
```

## After Each Emulator Restart

Start the Frida server and re-run the interception command from step 9:

```
adb -s <SERIAL> shell su -c "/data/local/tmp/frida-server &"
```

## Troubleshooting

| Problem                       | Solution                                                                                            |
| ----------------------------- | --------------------------------------------------------------------------------------------------- |
| Unknown serial                | Run `adb devices` to list connected devices                                                         |
| `adb: no devices found`       | Run `adb connect 127.0.0.1:5565`                                                                    |
| `Failed to spawn`             | The app is already running — use `frida-ps -U` to find its PID, then use `-p <PID>` instead of `-f` |
| `Address already in use`      | Frida server is already running — proceed normally                                                  |
| `unable to find process`      | Open the target app manually in the emulator first                                                  |
| Login fails with proxy active | Verify `PROXY_HOST` and `PROXY_PORT` in `config.js`                                                 |
| HTTPS traffic not captured    | Confirm the system certificate is installed and Zygisk is enabled in Magisk                         |

## Disclaimer

This project is provided for educational and research purposes only. The authors assume no liability for any misuse or damages arising from its use.
