## How can I add the Moonlight app to the home screen for easy access?
- Once you install the Moonlight app, hover over the app icon and long press the "OK" button on your TV remote. Then select `Add to Home`. Use the cursor to move the icon where you want it to be in the app launcher row on the home screen.

---

## How can I find information about my TV model and the Moonlight app?
- Using your remote or gamepad controller, follow these steps: `Settings` -> `About` -> `System information`.

---

## How to find specifications and video capabilities for my TV?
- To learn more about your TV's specifications and capabilities, such as supported resolution, frame rate, bit rate, video codecs and their limitations. You can refer to the official [Samsung TV specifications](https://developer.samsung.com/smarttv/develop/specifications/media-specifications/2020-tv-video-specifications.html) and based on the [TV model groups](https://developer.samsung.com/smarttv/develop/specifications/tv-model-groups.html) you can find the model and year of your TV.
- You will then be able to find all the necessary information about your TV's specifications and capabilities, which will help you set the right settings in the Moonlight app.

---

## What is the best streaming performance achievable in Moonlight?
- Based on the latest TV video specifications, the high-end devices are powerful enough to push streaming up to `4K 60 FPS HDR` with Stereo and 7.1 surround sound (experimental feature).
- Streaming performance may vary based on your host device, client device and network configuration. So, it is recommended that you adjust the streaming resolution, frame rate, bit rate, and other settings to achieve the desired performance.

---

## What video codecs are supported in Moonlight?
- Most common video codecs such as `H.264`, `HEVC (H.265 - Main, Main10)` and `AV1 (Main, Main10)` are supported.
- To use HDR for streaming, then you must have an HDR10-capable device, a GPU that can encode HEVC Main10 or AV1 Main10, and HDR10-enabled game. Games that use DXGI/OS HDR also require an HDR display connected to your host PC.

---

## Are keyboard and mouse inputs supported in Moonlight?
- Yes, Moonlight can support any Bluetooth or USB-wired keyboard and mouse input.

---

## What are the supported gamepad controllers that I can use on my TV?
- You can use the most popular Bluetooth or USB-wired controllers such as `Xbox Series X/S`, `Xbox One`, `Xbox 360`, `Xbox Elite Wireless Series 2`, `Xbox Adaptive`, `PlayStation DualShock 4`, `PlayStation DualSense`, `Amazon Luna Wireless`, `NVIDIA Shield`, `Logitech F310/F510/F710`, `PowerA MOGA XP5-X Plus Bluetooth` and `Joytron CYVOX DX`.

---

## Why am I having some problems with unsupported gamepad controllers on my TV?
- If you use any Bluetooth or USB 2.0 controllers other than those mentioned in the previous question, then unfortunately due to the lack of a large number of unsupported gamepad controllers on Samsung TV, you may encounter such problems like the unresponsive D-PAD and Guide button, face buttons swapped, and other gamepad controller issues.
- We advise you to use one of the supported gamepad controllers to enjoy the best possible gaming experience.

---

## How do I connect my Bluetooth gamepad controller to my TV?
- Using your remote, follow these steps: `Settings` -> `Connection` -> `External Device Manager` -> `Input Device Manager` -> `Bluetooth Device List` -> `Pair your controller`.

---

## How many controllers can I connect to my Samsung TV?
- According to Samsung, a maximum of 4 controllers can be connected to the TV simultaneously, as confirmed in this [Samsung support reference](https://www.samsung.com/us/support/answer/ANS00090902/) under the **"Navigate Gaming Hub with a controller"** section.
- If you need to use more than 4 controllers, you can connect additional gamepads directly to the host PC, but doing so may **increase input lag** while game streaming.

---

## Does the rumble feedback work for gamepad controllers in Moonlight?
- Yes, Moonlight supports any wired Bluetooth or USB gamepad controller that has a built-in vibration rumble motor.

---

## How do I enable/disable rumble feedback in Moonlight?
- Enabling or disabling rumble feedback can be done as follows:
    - Open the `Settings` page and select `Input Settings`, then enable or disable the `Rumble feedback` setting.

---

## How do I enable/disable mouse emulation in Moonlight?
- Enabling or disabling mouse emulation can be done as follows:
    - Open the `Settings` page and select `Input Settings`, then enable or disable the `Mouse emulation` setting.
    - Start the streaming session using the gamepad, then press and hold the `START` button for 1 second to change the mouse emulation state.

---

## How can I stop the streaming session in Moonlight?
- Stopping the streaming session can be done in three ways as follows:
    - If you are using the remote control, simply press the `RED` button.
    - If you are using a keyboard, then simultaneously press the key combination: `CTRL` + `ALT` + `SHIFT` + `Q` or alternatively you can press the `F1` key.
    - If you are using a gamepad, then simultaneously press the button combination: `BACK` + `START` + `LB` + `RB`.

---

## How can I display the performance statistics overlay in Moonlight?
- Displaying the performance statistics overlay can be done in three ways as follows:
    - If you are using the remote control, simply press the `YELLOW` button.
    - If you are using a keyboard, then simultaneously press the key combination: `CTRL` + `ALT` + `SHIFT` + `S` or alternatively you can press the `F3` key.
    - If you are using a gamepad, then simultaneously press the button combination: `SELECT` + `LB` + `RB` + `X`.

---

## How can I test the functionality of the gamepad controller on my TV?
- To test the functionality of the gamepad controller on Samsung Smart TV, you can use the [GamepadChecker](https://developer.samsung.com/smarttv/accessory/gamepad.html) application.
- Please visit the above link and follow all the instructions in the `Testing Gamepad Functionality` section to download and install the app on your Samsung Smart TV.

---

## Does this repository originate from another fork?

- This repository is now **independent**, but in **September 2023** it originally began as a [fork](https://web.archive.org/web/20231101171228/https://github.com/ndriqimlahu/moonlight-chrome-tizen) based on **KyroFrCode’s** repository (see the [About](https://github.com/ndriqimlahu/moonlight-tizen#about) section for details on the full development history).
- At that time, very few developers were working on the Moonlight Tizen project, and most eventually stopped contributing. When the [upstream repository](https://github.com/KyroFrCode/moonlight-chrome-tizen) became inactive, I continued development as the only **actively maintained fork**.
- For personal reasons, I later migrated my work to a **new standalone and private repository**, where development has continued. During that period, another fork — such as the **OneLiberty’s** repository, began development from a local copy of my fork as a **starting point** in **November 2023**, incorporating parts of my work (which is permitted by the project’s license), including:
    - [Features and improvements carried over from my fork](https://github.com/OneLiberty/moonlight-chrome-tizen/commit/7e19783d9cbbf7b90067f25268bc006cbabe356c),
    - [The brand-new app logo designed by me](https://github.com/OneLiberty/moonlight-chrome-tizen/commit/d4841231fc1eb024c224d11da4178f0ab1930286),
    - [Refactored code and general enhancements](https://github.com/OneLiberty/moonlight-chrome-tizen/commit/a31b469d78ef0f1bf940ba291b44075e0bb1f415),
    - [Later removal of acknowledgment for my contributions](https://github.com/OneLiberty/moonlight-chrome-tizen/commit/e361479fec30631a61540edfd40d54b49155d2d6#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5),
    > These are verifiable facts shown in the commit history and explain why that fork became widely used. Therefore, my repository is **not a copy of any other fork** — in fact, it is the complete opposite.
- While I have occasionally incorporated or adapted certain features and ideas that appeared in other forks, unlike others who used my work without direct acknowledgements, I **always credit contributors** in the [Acknowledgements](https://github.com/ndriqimlahu/moonlight-tizen#acknowledgements) section. Meanwhile, the core structure, bug fixes, improvements, features, and long-term evolution of this project are the result of continuous, independent development that began long before other popular forks appeared.

---