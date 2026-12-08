# Legal notice and disclaimer

**English** · [Español](AVISO-LEGAL.md)

Read this notice before downloading, installing or using **G8 Control** or the information in this repository. By doing so, you accept its terms.

## 1. Unofficial project

G8 Control is an **independent, personal, non‑profit** project. It is **not affiliated with, sponsored, endorsed or approved** by GameSir / Guangzhou Xiaoji Technology, Lenovo or any other company.

GameSir, Lenovo, Legion and all other trademarks mentioned belong to their respective owners. They are mentioned only to identify the hardware the app is compatible with.

## 2. Source of the information

The technical information behind G8 Control was obtained by:

- observing the behavior of the controller connected to a device owned by the author (Bluetooth traffic, responses to commands and input events);
- analyzing the official app, **solely for the purpose of achieving interoperability** between the controller and an alternative app.

Neither this repository nor the app **contains or distributes** third‑party code, binaries, resources, firmware, manuals or screenshots. No protection measure has been circumvented.

## 3. No warranty

The app and the documentation are provided **“as is”**, **without warranty of any kind**, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, accuracy and absence of errors.

The information may be **incomplete or incorrect**. It was tested with a single controller and a single device: GameSir G8+ with firmware 2.12 (GCM protocol 1.0) and a Lenovo Legion Y700 Gen5 tablet. Other firmware versions, hardware revisions or Android versions may behave differently.

## 4. Use at your own risk

Using G8 Control or sending commands to the controller **is the sole responsibility of whoever does it**. Keep in mind that:

- The app **modifies the configuration stored in the controller**. It saves a backup before allowing any change; keep it.
- The G8+ has no factory‑reset command over Bluetooth: “Factory values” writes the default value of each setting, as GameSir’s app does.
- The frame console (Advanced) only sends frames on the app’s allowlist, but those frames change the controller’s settings. Use it only if you know what you are doing.
- G8 Control **does not update the firmware**. Do not attempt it with unofficial tools.
- Using unofficial software **may affect the manufacturer’s warranty**. Check its terms.

## 5. Limitation of liability

To the maximum extent permitted by applicable law, **the authors shall not be liable for any damage**, whether direct, indirect, incidental, special or consequential, arising from the use of or inability to use G8 Control or the information in this repository. This includes, but is not limited to:

- damage to the controller, the tablet or other devices;
- loss of configuration or data;
- malfunction in games or applications;
- loss of warranty.

## 6. Privacy

G8 Control contains no ads or analytics and **does not request the internet permission**: it cannot send anything off your device. It only asks for the **Nearby devices** permission, to talk to the paired controller; it does not scan for devices or use your location. Backups and the traffic log are stored in the app’s storage on your device and do not include the controller’s Bluetooth address or chip ID.

**Accessibility service (optional).** G8 Control includes an accessibility service for using the tablet with the controller attached. It does nothing until you turn it on in Android’s Accessibility settings, and you can turn it off at any time. When it is on:
- it only reads the GameSir G8+’s buttons (in its DS4, Pro Controller and Xbox modes, while its Bluetooth LE link is connected; if another controller of those kinds is connected at the same time, it also reads that one’s, unless you turn that option off);
- it **does not read the screen** or other apps’ content, does not store what you press and sends nothing (the app has no internet permission);
- it only simulates one gesture, the long press on the navigation bar, when you ask for Circle to Search.

## 7. Law

Laws on reverse engineering and interoperability vary by country. This notice **is not legal advice**. If you have questions about how it applies in your jurisdiction, consult a professional.

## 8. Takedown

If you hold any right and believe this repository infringes it, open an *issue* or contact the maintainer. The content will be reviewed and, if appropriate, removed.
