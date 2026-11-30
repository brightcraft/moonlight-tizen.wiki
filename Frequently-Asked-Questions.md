## How do I add Moonlight to the home screen for quick access?

After installing Moonlight, highlight the app icon, then press and hold the **Enter/Select/OK** button on your remote control:

- Select `Add to Home` from the menu and use the cursor to move the app to your preferred position in the home screen launcher row.

---

## How can I view system information in Moonlight Tizen?

Inside the Moonlight app, navigate to `Settings` → `About` → **System information** using your remote control:

- This section shows details about your TV model, Tizen version, Moonlight version, and other system information that may be useful when troubleshooting or reporting an issue.

---

## How can I find my TV’s specifications and video capabilities?

To check your TV’s supported **resolution**, **frame rate**, **bitrate**, **codecs**, and other video capabilities, refer to Samsung’s official documentation:
- [TV Model Groups](https://developer.samsung.com/smarttv/develop/specifications/tv-model-groups.html): helps you identify your TV’s model year and series.
- [Video Specifications](https://developer.samsung.com/smarttv/develop/specifications/media-specifications/2020-tv-video-specifications.html): shows supported media formats and limitations.

Knowing your TV’s capabilities can help you choose appropriate video settings in Moonlight.

---

## What is the difference between standard Moonlight and the ForceGM variant?

There are two Moonlight Tizen variants available:

- `Moonlight.wgt` is the standard build and is recommended for most users.
- `Moonlight-ForceGM.wgt` is a specialized variant that includes additional **Game Mode metadata** to force-enable Game Mode at the application level.

The **ForceGM** variant is primarily intended for **Tizen 9.0 and newer**, where changes introduced by Samsung prevent the standard Game Mode behavior from working correctly. When using the **ForceGM** variant, **Game Mode** is already force-enabled through the application’s metadata. The **Game Mode** setting inside Moonlight’s settings should therefore remain **disabled**, as the setting controls the latency mode used by the decoder and does not affect the **Game Mode metadata** state itself.

---

## What streaming performance can I expect on Moonlight Tizen?

Streaming performance depends on your **host PC hardware**, **TV model capabilities**, and **network configuration**. The maximum stable configuration can vary significantly between TV models and host systems.

Most Samsung TVs can reliably stream up to **4K 60 FPS HDR with Stereo audio**, which represents a broadly compatible configuration across supported models. Some higher-end TV models may allow you to **experiment** with higher settings, such as **4K 120 FPS HDR with 7.1 Surround Sound**, but these configurations are not officially supported across all TV models.

For this reason, start with settings that are known to be supported by your TV and gradually increase the **resolution**, **frame rate**, **bitrate**, and other settings until you find a configuration that works reliably with your setup.

---

## Why does streaming performance vary between Samsung TVs?

Samsung TVs can differ in their **Tizen version**, hardware capabilities, supported video decoding formats, display capabilities, and network interfaces.

As a result, a streaming configuration that works correctly on one Samsung TV may not work reliably on another model. Always check the specifications and capabilities of your specific TV when choosing higher resolutions, frame rates, bitrates, codecs, or audio configurations.

---

## What video codecs are supported on Moonlight Tizen?

Moonlight supports the following video codecs:

- **H.264**,
- **HEVC** (H.265, Main and Main10),
- **AV1** (Main and Main10), which requires **Sunshine** and a supported host GPU.

The actual codecs and profiles available to you depend on your TV’s decoding capabilities and the encoding capabilities of the host PC.

---

## What are the requirements for HDR streaming?

HDR streaming requires support from the entire streaming setup, including the host PC, game, video encoder, and TV.

The following requirements apply:

- Your device must be **HDR10-capable**.
   - Alternatively, you can use a **Virtual Display Driver** if your host PC does not have an HDR-capable display connected.
- Your GPU must be capable of encoding **HEVC Main10** or **AV1 Main10**.
- The game must support **HDR10** and have HDR enabled.
- For games using **DXGI/OS HDR**, an **HDR-capable display** must be connected to the host PC.

---

## Why does streaming at 120 FPS not appear smoother in Moonlight Tizen?

Tizen has a platform limitation that can **cap application rendering at around 60 FPS**, even when the TV panel itself supports **120 Hz**. This affects Tizen applications, such as cloud gaming services and web apps including Moonlight, due to limitations in how applications handle video decoding and rendering.

For this reason, streaming above **60 FPS is considered experimental** in Moonlight Tizen and may not provide a noticeable improvement in smoothness compared to 60 FPS.

If you want to experiment with higher frame rates, you can try:

- Disabling **Game Mode** in Moonlight’s settings, although this may introduce slightly higher input latency.
- Enabling **Picture Clarity** (motion interpolation) in the TV settings, which may improve the perceived smoothness of 120 FPS streaming.

For the most reliable streaming experience, **60 FPS is recommended**.

---

## Why is Game Mode grayed out on Tizen 5.5?

Game Mode (Ultra Low Latency) is not available on **Tizen 5.5** due to platform limitations and lack of support in the **Tizen WASM Player**. The setting is therefore **disabled and cannot be enabled** on this platform.

Even if you could enable it in Moonlight, the setting would have no effect, as the decoder would force a fallback to the standard **Low Latency** mode instead to maintain streaming stability.

As a result, streaming on Tizen 5.5 may have **slightly higher input latency** compared to supported Tizen versions. To minimize additional latency, disable TV-side post-processing features such as **Picture Clarity**, **Contrast Enhancer**, and other picture enhancements in the TV’s **Picture Settings**.

---

## Does Moonlight Tizen support Surround Sound?

Partially. Moonlight supports **5.1 and 7.1 Surround Sound** using Linear PCM, but Samsung TVs currently have limitations on **multichannel audio output** from applications running on Tizen OS.

Even when **5.1 or 7.1** options are selected in Moonlight, the TV may only output **2-channel Stereo PCM**, as multichannel audio may fail to initialize properly during streaming. Attempting to use multichannel audio on Samsung TVs during streaming may result in **distorted**, **metallic**, or **no audio**.

An alternative is to route the host PC's audio directly to a separate audio system, such as a soundbar, using an HDMI connection or an HDMI-over-Ethernet extender. This bypasses Moonlight's audio output through the TV. In this setup, surround sound depends on the host PC, soundbar, and HDMI connection supporting multichannel audio.

As a result, **Surround Sound** is not guaranteed to work through Moonlight's native audio output due to **Tizen platform limitations**. Routing audio directly from the host PC to a separate audio system is an alternative, provided the connected equipment supports multichannel audio. For this reason, **Stereo** audio is currently the most reliable configuration when using Moonlight's audio output.

---

## Does Moonlight Tizen support Spatial Audio?

No. Spatial audio is **not supported** in Moonlight Tizen. Spatial-audio technologies such as **Windows Sonic** and **Dolby Atmos**, as well as encoded formats such as **Dolby Digital** and **DTS**, are not supported by Moonlight, and Sunshine does not output these formats either.

This limitation is separate from **5.1 or 7.1 Surround Sound**, which uses multichannel PCM audio and depends on the audio configuration supported by Moonlight, Sunshine, the Samsung TV, and the connected audio equipment.

---

## How can I play the host PC's audio output during streaming?

If you want to hear the host PC's audio through both your TV and the host's audio output device simultaneously, enable **Play audio on host** from the `Audio Settings` category. This allows audio to play locally on the host PC while still being transmitted to your TV through Moonlight.

If you want audio to play **only through the host PC**, without playback on your TV, you must also disable Moonlight's audio output by setting **Audio Backend** to **Disabled** from the `Audio Settings` category.

---

## How can I disable the TV's audio output during streaming?

If you have a separate audio setup and want to route the host PC's audio through another device, such as a soundbar connected through an HDMI-over-Ethernet extender, you can disable Moonlight's audio output to prevent audio from also playing through your TV. This is also useful if you simply want to disable audio playback on the TV entirely during streaming.

To do so, navigate to `Settings` → `Audio Settings` → `Audio backend` and select **Disabled** option.

---

## How can I avoid audio issues on Wolf and Punktfunk-style hosts?

Wolf and Punktfunk-style hosts may encrypt GameStream audio using AES-CBC without advertising that encryption, which can cause audio distortion or other audio issues during streaming. To resolve this, navigate to `Settings` → `Audio Settings` → **Decrypt host audio** and enable it. This allows Moonlight to decrypt the host's audio stream correctly.

---

## What input devices are supported on Moonlight Tizen?

Moonlight supports **Bluetooth and USB-wired** keyboards, mice, and gamepads.

- Keyboard and mouse input may sometimes interact with Tizen OS or cause unexpected behavior. They are generally more suitable for **basic operations** and **casual games**.
- A **gamepad is recommended** for gaming, particularly for single-player and multiplayer games, as it generally provides better compatibility and a more consistent experience.

---

## Which gamepad controllers are officially supported on Samsung TVs?

Samsung TVs support a range of **modern and popular gamepad controllers**, primarily those designed for console gaming. Compatibility is generally best with controllers that use **standard input protocols** and are officially supported by Samsung.

Natively supported controllers include:

- **Microsoft:** Xbox Series X/S, Xbox One, Xbox 360, Xbox Elite Wireless Series 2, and Xbox Adaptive controllers.
- **PlayStation:** DualShock 4 and DualSense controllers.
- **Other:** PDP REPLAY Midnight Blue, Amazon Luna Wireless, NVIDIA Shield Wireless, Logitech F310/F510/F710, PowerA MOGA XP5-X Plus Bluetooth, Joytron CYVOX DX, and SteelSeries controllers.

Other controllers may also work, but they are **not guaranteed to function correctly** if they are not officially supported by Samsung.

For the full and up-to-date list of officially supported controllers, refer to Samsung’s official [controller compatibility list](https://www.samsung.com/us/tvs/gaming-hub/controllers/).

---

## What happens if I use an unsupported gamepad controller on Samsung TV?

Since Samsung TVs do not include drivers for many third-party controllers, using an **unsupported controller** may result in unexpected behavior, such as the **controller not being detected**, **unresponsive buttons**, **incorrect button mapping**, or **other input issues**.

Because Tizen OS primarily expects standard input protocols such as **XInput**, which is used by Xbox controllers, using one of the officially **supported controllers** is strongly recommended for the best compatibility and overall experience.

---

## Which gamepad controllers are most recommended for Moonlight Tizen?

**Xbox Wireless Controllers**, including Xbox Series X/S and Xbox One controllers, are considered the **best choice** for Moonlight on Tizen due to their broad compatibility, use of the **XInput** standard, and generally reliable input behavior. They also provide a **plug-and-play experience** in most setups, with minimal configuration required.

Although Samsung officially supports a range of other gamepad controllers, being on Samsung’s supported list does not necessarily guarantee the same level of compatibility with Moonlight. Some supported controllers have been reported to experience issues such as **controller not being detected**, **connection/disconnection issues**, **input lag**, **incorrect button mapping**, and **other input issues**.

For the most consistent experience with Moonlight Tizen, **Xbox Wireless Controllers are recommended**. Other controllers may still work correctly depending on the **controller model**, **connection method**, and **Samsung TV model**.

---

## How do I connect a gamepad controller to my Samsung TV?

You can connect a gamepad using either a wired USB connection or Bluetooth, depending on the controller.

**USB-wired**:
- Connect the controller to a USB port on the TV. Most standard USB gamepads are detected automatically.

**Bluetooth**:
- Using the TV remote, open `Settings` → `Connection` → `External Device Manager` → `Input Device Manager` → **Bluetooth Device List**.
- Select the option to pair a new controller and follow the on-screen instructions.

For newer Tizen versions, you can also follow Samsung’s official [controller pairing guide](https://www.youtube.com/watch?v=DLpbWxkZSCA).

---

## How many gamepads can I connect to my Samsung TV?

Samsung TVs support **up to 4 controllers** connected simultaneously.

If you need to use more than 4 controllers, additional controllers can be connected directly to the host PC. However, this may introduce **higher input latency** during game streaming.

---

## How can I test whether my gamepad works correctly on my Samsung TV?

Samsung provides a **Gamepad Checker** application that can be used to test and verify gamepad buttons, analog sticks, and other inputs.

Refer to Samsung’s official [Gamepad documentation](https://developer.samsung.com/smarttv/accessory/gamepad.html), agree to the terms and conditions, and follow the instructions in the **Testing Gamepad Functionality** section to download and install the application on your Samsung TV.

---

## How can I enable or disable rumble for a gamepad?

Moonlight supports **rumble (vibration) feedback** on Bluetooth and USB-wired controllers that include a vibration motor.

To enable or disable rumble feedback globally, navigate to `Settings` → `Input Settings` and enable or disable the **Rumble feedback**.

The availability and behavior of rumble may also depend on the **controller model**, **connection method**, and **streaming game**.

---

## How can I enable or disable mouse emulation with a gamepad?

Moonlight allows you to use a gamepad to **control the mouse pointer**, which can be useful for games or applications that require mouse input.

To enable or disable mouse emulation globally, navigate to `Settings` → `Input Settings` and enable or disable the **Mouse emulation**.

When **Mouse emulation** is enabled in the settings, you can activate or deactivate it during a streaming session by **pressing and holding the `START` button for at least 1 second**. If **Mouse emulation** is disabled in the settings, the `START` button shortcut will have no effect during streaming.

---

## Can I use gyro or motion controls with a gamepad?

No. Gyroscope and motion controls are **not supported** in Moonlight Tizen due to a **Tizen platform limitation**. Tizen OS does not expose gyroscope or motion-sensor data from standard gamepads through the **Gamepad API**. Since Moonlight runs as a Tizen Web App, it can only access the input data provided by this API.

As a result, gyro and motion controls cannot currently be implemented by Moonlight Tizen unless the Tizen platform provides access to this sensor data.

---

## Does Moonlight Tizen support auto-rotate and vertical orientation?

No. Moonlight Tizen does not support **auto-rotate** or **vertical (9:16) orientation**. The app targets Samsung TVs, which use a native **16:9 landscape** display orientation, and supported streaming resolutions are based on that aspect ratio.

If the physical display is rotated to portrait (e.g., Samsung Monitor), Tizen preserves the original video aspect ratio, resulting in a **horizontal image with black bars**. For the best experience, use the display in **landscape orientation** when streaming with Moonlight.

---

## How can I display the stream menu?

During an active streaming session, press the `PLAY/PAUSE` key on your remote control to open the stream menu. It provides several options, including sending keyboard shortcuts (`WIN`, `ALT + TAB`, `ALT + F4`, and `F11`), toggling performance statistics, and disconnecting the streaming session.

---

## How can I stop a streaming session?

You can stop an active streaming session using any of the following methods:

- **Remote control:** Press the `PLAY/PAUSE` key and select the `DISCONNECT` button or alternatively press the `RED` key.
- **Keyboard:** Simultaneously press the `CTRL` + `ALT` + `SHIFT` + `Q` key combination or alternatively press the `F1` key.
- **Gamepad:** Simultaneously press the `BACK` + `START` + `LB` + `RB` button combination.

---

## How can I automatically quit the app when streaming ends?

If you want the running app or game on the host PC to close automatically when you end a streaming session, navigate to `Settings` → `Host Settings` → **Quit app on host** and enable it.

---

## How can I display performance statistics while streaming?

Moonlight provides a **performance statistics overlay** that can help you monitor the streaming session and identify potential performance issues.

You can use any of the following methods to enable or disable the performance statistics setting:

- **In-app:** Go to `Settings` → `Advanced Settings` → **Performance statistics** and enable it.
- **Remote control:** During an active streaming session, press the `PLAY/PAUSE` key and select the `TOGGLE PERFORMANCE STATS` button or alternatively press the `YELLOW` key.
- **Keyboard:** During an active streaming session, simultaneously press the `CTRL` + `ALT` + `SHIFT` + `S` key combination or alternatively press the `F3` key.
- **Gamepad:** During an active streaming session, simultaneously press the `SELECT` + `LB` + `RB` + `X` button combination.

---

## Can I display the Samsung Game Bar while streaming on Moonlight Tizen?

No. The Samsung Game Bar **cannot be displayed or accessed** while streaming games through Moonlight, even when Game Mode is enabled, due to a **Tizen platform limitation**. It is generally available when a physical game console is connected via HDMI.

There is currently **no workaround** to enable the Game Bar during Moonlight streaming.

---

## Will Moonlight Tizen be available on the Samsung App Store?

No. Moonlight Tizen will **not be available** through the Samsung App Store. Samsung’s TV app distribution process has **strict review guidelines and technical requirements** for application packaging, certification, and platform compliance. There is also already an existing Moonlight app available through the Samsung App Store (US region) from another developer, which may prevent or complicate publishing another Moonlight app under the same name.

Because of these distribution and platform requirements, Moonlight Tizen is provided through manual installation methods instead.

---

## How do I disable Developer Mode on my Samsung TV?

Disabling Developer Mode on a Samsung TV is straightforward, but be aware that once it is disabled, you will no longer be able to sideload or update Moonlight Tizen on your TV until you enable Developer Mode again.

If you still want to proceed, follow the steps below:

- Navigate to the **Apps** panel, select the **App Settings** panel and press `1 2 3 4 5` on your remote control to trigger the developer menu.
   > Note: If your remote control lacks a physical number pad, use the `123` button to bring up the virtual on-screen keypad.
- Switch **Developer mode** to `OFF` and then click the `OK` button to close the dialog.
- Now you need to completely restart the TV by pressing and holding the power button for at least 5 seconds on the remote control.
   > Note: If you can see the `Smart TV Powered by Tizen` boot screen, it means you have successfully restarted the TV and Developer Mode has taken effect.
- Navigate back to the **Apps** panel and depending on your TV model, a `DEVELOP MODE` tag will disappear from the top of the screen.

---

_This documentation is written by [BrightCraft](https://github.com/brightcraft/moonlight-tizen) with great effort and dedication, providing detailed guidance, tips, and support to help users use the Moonlight Tizen effectively._