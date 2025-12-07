## How do I add Moonlight to the home screen for quick access?
- After installing Moonlight, highlight the app icon, then **press and hold the OK button** on your remote.
- Select `Add to Home` from the menu and use the cursor to move the app to your preferred position in the home screen launcher row.

---

## How can I view system information in Moonlight?
- Inside the Moonlight app, open `Settings` → `About` → `System information` using your remote.
- This field shows details about your TV model, Moonlight version, and other necessary system information.

---

## How can I find my TV’s specifications and video capabilities?
- To check your TV’s supported **resolution**, **frame rate**, **bitrate**, **codecs**, and other video capabilities, refer to Samsung’s official documentation:
    - [TV Model Groups](https://developer.samsung.com/smarttv/develop/specifications/tv-model-groups.html): helps you identify your TV’s model year and series;
    - [Video Specifications](https://developer.samsung.com/smarttv/develop/specifications/media-specifications/2020-tv-video-specifications.html): shows supported media formats and limitations;
- Once you know your TV’s capabilities, this will help you choose the right video settings in the Moonlight app.

---

## What streaming performance can I expect on Tizen OS?
- General compatibility:
    - Most supported Samsung TVs can reliably stream up to **4K 60 FPS HDR** with **Stereo audio**. This is the recommended configuration for stable performance across all compatible models.
- High-end / experimental capabilities:
    - More powerful TV models may allow you to **experiment** with higher settings, including **4K 120 FPS HDR** and **7.1 surround sound**. These modes are **not officially supported** on all TVs and may vary depending on the hardware and software limitations of each model.
- Performance considerations:
    - Streaming performance may also vary based on your **host PC**, **TV model**, and **network setup**. It is recommended to adjust resolution, frame rate, bitrate, codec, and other settings to achieve the desired performance.

---

## Which video codecs does Moonlight support?
- Moonlight supports the most common video codecs, including:
    - **H.264**,
    - **HEVC** (H.265 – Main, Main10),
    - **AV1** (Main, Main10) – requires **Sunshine** and a supported host GPU.
- HDR streaming requirements:
    - Your device must be **HDR10-capable** – alternatively, you can install the [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) that supports HDR.
    - Your GPU must be able to encode **HEVC Main10** or **AV1 Main10**.
    - The game must support and have **HDR10-enabled**.
    - For games using **DXGI/OS HDR**, an **HDR display** must be connected to your host PC.

---

## Which input devices are supported in Moonlight?
- Moonlight supports **Bluetooth or USB-wired** keyboard, mouse, and gamepad.
- **Important note:** Using a keyboard while streaming may sometimes interfere with Tizen OS or cause unexpected behaviors.
- **Consideration:** Keyboard and mouse input are suitable for **basic operations** and **casual games**, but if your intention is to play **modern or competitive games**, a gamepad is **highly recommended** for the best experience.

---

## Which gamepad controllers are supported in Moonlight?
- Moonlight supports most **Bluetooth or USB-wired** controllers compatible with your Samsung TV.
- Natively supported controllers include:
    - **Microsoft:** Xbox Series X/S, Xbox One, Xbox 360, Xbox Elite Wireless Series 2, and Xbox Adaptive controllers.
    - **PlayStation:** DualShock 4 and DualSense controllers.
    - **Other:** PDP REPLAY Midnight Blue, Amazon Luna Wireless, NVIDIA Shield Wireless, Logitech F310/F510/F710, PowerA MOGA XP5-X Plus Bluetooth, Joytron CYVOX DX, and SteelSeries controllers.
    > For the full list of officially supported controllers, refer to Samsung’s official website [here](https://www.samsung.com/us/tvs/gaming-hub/controllers/).
- Note about unsupported controllers:
    - Since Samsung TVs do not support many other gamepad drivers, using an unsupported controller **may cause unexpected behavior**, such as the gamepad not being detected, unresponsive buttons, different button mapping, or other unknown issues.
    - As the Tizen OS primarily expects standard input protocols like **XInput** (used by Xbox controllers), it is highly recommended to use one of the **supported controllers** for the best possible gaming experience.

---

## How do I connect a gamepad controller to my Samsung TV?
- You can connect your controller in two ways:
    - **USB-wired:** Simply plug your controller into the TV’s USB port. Most standard USB gamepads are detected automatically.
    - **Bluetooth:** To pair your Bluetooth controller, use your TV remote and go to: `Settings` → `Connection` → `External Device Manager` → `Input Device Manager` → `Bluetooth Device List` → `Pair your controller`. For newer Tizen versions, you can also follow Samsung’s official pairing guide [here](https://www.youtube.com/watch?v=DLpbWxkZSCA).
- There are also some connection limitations to keep in mind:
    - Samsung TVs support **up to 4 controllers** connected at the same time.
    - If you need to use more than 4, you can connect additional controllers **directly to the host PC**, but this may introduce **higher input latency** during game streaming.
- You can also test your controller’s functionality:
    - Samsung provides a **Gamepad Checker** app that lets you test and verify all gamepad buttons, sticks, and inputs.
    - Refer to Samsung’s official documentation, agree to the terms and conditions, and follow the instructions in the [Testing Gamepad Functionality](https://developer.samsung.com/smarttv/accessory/gamepad.html#Testing-Gamepad-Functionality) section to download and install the app on your Samsung TV.

---

## Which gamepad features are supported in Moonlight?
- Moonlight provides several useful features that enhance gamepad compatibility and customization on Samsung TVs:
    - **Rumble (Vibration) Feedback:** Moonlight supports rumble on any Bluetooth or USB-wired controller that includes a vibration motor. You can enable or disable this feature by going to: `Settings` → `Input Settings` → `Rumble feedback`.
    - **Mouse Emulation:** Moonlight allows you to control the mouse pointer using your gamepad. You can enable or disable this feature by going to: `Settings` → `Input Settings` → `Mouse emulation`. Once enabled, you can toggle the mouse emulation state during a streaming session by pressing and holding the `START` button for at least 1 second.
    - **Swap Face Buttons (ABXY):** If your controller uses a non-standard face button layout (e.g., Nintendo-style) or you’re experiencing incorrect mappings, Moonlight lets you flip the buttons for correct in-game behavior. These options are available under: `Settings` → `Input Settings` → `Flip A/B face buttons` and `Flip X/Y face buttons`.

---

## What input shortcuts are available in Moonlight?

- Moonlight provides several input shortcuts to control streaming sessions and access additional features quickly.
- **Stop Streaming Session** — Stop the streaming session using one of the following methods:
    - Remote control: Press the `RED` button.
    - Keyboard: Press `CTRL` + `ALT` + `SHIFT` + `Q` or alternatively `F1`.
    - Gamepad: Press `BACK` + `START` + `LB` + `RB` simultaneously.
- **Performance Stats Overlay** — Display the performance statistics overlay using one of the following methods:
    - Remote control: Press the `YELLOW` button.
    - Keyboard: Press `CTRL` + `ALT` + `SHIFT` + `S` or alternatively `F3`.
    - Gamepad: Press `SELECT` + `LB` + `RB` + `X` simultaneously.
> For more information on additional input shortcuts and navigation while streaming, you can check the **Navigation Guide** dialog in Moonlight by going to: `Settings` → `About` → `Navigation guide`.

---

## Can I access the Samsung Game Bar while streaming in Moonlight?
- Unfortunately, the Samsung Game Bar feature **cannot be accessed** while streaming games on Samsung TVs using Moonlight, as this is a Tizen platform limitation and not controlled by Moonlight or any other apps.
- On Samsung TVs, the Game Bar typically only appears when a physical game console is **connected via HDMI**, even if Game Mode is enabled. There is currently no workaround to enable the Game Bar during Moonlight streaming.

---

## Why isn't this repository a fork like the others?

- This repository is now **independent**, but in **September 2023** it originally began as a [fork](https://web.archive.org/web/20231101171228/https://github.com/ndriqimlahu/moonlight-chrome-tizen) based on **KyroFrCode’s** repository (see the [About](https://github.com/ndriqimlahu/moonlight-tizen#about) section for details on the full development history).
- At that time, very few developers were actively contributing, and most eventually stopped. When the [upstream repository](https://github.com/KyroFrCode/moonlight-chrome-tizen) became inactive, I remained the only fork still actively maintaining the project.
- For personal reasons, the work was later migrated to a **new standalone and private repository**, allowing development to continue independently. During that period, another fork — **OneLiberty’s** repository, began development from a local copy of my fork as a **starting point** in **November 2023**, incorporating parts of my work, including:
    - [Features and improvements carried over from my fork](https://github.com/OneLiberty/moonlight-chrome-tizen/commit/7e19783d9cbbf7b90067f25268bc006cbabe356c),
    - [The brand-new app logo designed by me](https://github.com/OneLiberty/moonlight-chrome-tizen/commit/d4841231fc1eb024c224d11da4178f0ab1930286),
    - [Refactored code and general enhancements](https://github.com/OneLiberty/moonlight-chrome-tizen/commit/a31b469d78ef0f1bf940ba291b44075e0bb1f415),
    - [Later removal of acknowledgment for my contributions](https://github.com/OneLiberty/moonlight-chrome-tizen/commit/e361479fec30631a61540edfd40d54b49155d2d6#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5),
    > These are verifiable facts shown in the commit history and explain why that fork became widely used. Therefore, my repository is **not a copy of any other fork** — in fact, it’s quite the opposite.
- While some features or ideas from other forks have occasionally been adapted to enhance the app for the community, unlike others who used my work without direct acknowledgment, all key contributors are credited in the [Acknowledgements](https://github.com/ndriqimlahu/moonlight-tizen#acknowledgements) section. However, the refactored core structure, bug fixes, improvements, features, and long-term evolution of this project are the result of continuous, independent development that began long before other popular forks appeared.

---