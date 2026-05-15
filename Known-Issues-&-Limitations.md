## H.264 Codec Limitations on Samsung Tizen TVs

H.264 (AVC) on Samsung Tizen TVs is **generally limited to 1080p** because it is a **legacy and less-efficient codec** compared to H.265 (HEVC) or AV1. While the H.264 standard technically supports 4K at Level 5.1 and above, most Samsung TV hardware decoders are capped at **H.264 Level 4.1 or 4.2** to maximize efficiency. This limitation exists due to the high bitrate requirements of H.264 at higher resolutions such as 4K, which can exceed the **TV’s internal memory bandwidth** and cause **playback instability**. Consequently, manufacturers prioritize dedicated hardware resources for modern codecs that handle UHD data more efficiently.

### Alternative Solutions

Switch from H.264 to a high-efficiency codec such as **HEVC** or **AV1** (requires a supported host GPU). These modern codecs are specifically designed to stream high-resolution content with much lower bitrates while remaining compatible with the TV’s dedicated hardware decoders.

---

## Video Stuttering or Frame Skipping While Streaming

You may have encountered video stuttering or “clunky” frames while streaming, despite the FPS stats reporting the correct value. This happens due to a **display synchronization issue** at the Tizen system level, where TVs may fail to initialize the maximum display refresh rate, resulting in frame skipping. On the other hand, the Moonlight app simply renders within whatever refresh rate configuration the TV provides to the application. This behavior is tied to how Tizen OS handles refresh rates at the system/application level and is not something that can be controlled or caused by Moonlight itself.

### Known Workarounds

Based on user reports, the only reliable workaround is to **switch to an external HDMI source** (e.g., gaming console) before launching Moonlight. Powering on a device on the HDMI port appears to force the TV to reinitialize its display refresh rate, after which Moonlight runs smoothly. Be aware that simply switching to the HDMI input without powering on the console does not fix it, and the issue returns after the TV is powered off, since the state resets.

---

## Streaming Issues When Game Mode Is Enabled (Tizen 9.0)

With Tizen 9.0, Samsung introduced platform-level changes to the **Game Mode pipeline** that appear to have unintended side effects, making **Ultra Low Latency** unstable for **WASM-based internal applications**, such as Moonlight. As a result, the TV fails to properly activate Game Mode during streaming, even when **Game Mode (Ultra Low Latency)** is enabled in Moonlight’s settings.

These changes can lead to various streaming issues, including video freezing on the first rendered frame, black screens, corrupted output at higher resolutions, instability at higher frame rates or bitrates, video codecs failing to initialize correctly, choppy or crackling audio, and other unpredictable behavior. For clarification, these issues are **not caused by Moonlight**, but are the result of **breaking changes** introduced by the Samsung Tizen platform.

### Available Workarounds

Due to the inconsistent behavior of Game Mode on Tizen 9.0, there are currently **two alternative solutions**, neither of which guarantees a perfect experience across all affected TVs.

#### Option 1: Game Mode Metadata + Low Latency (Best Combination)

To force Game Mode on affected Tizen TVs, download the variant `Moonlight-ForceGM.wgt` from the latest release and install it using either the [Jellyfin2Samsung](https://github.com/brightcraft/moonlight-tizen/wiki/Installation-Guide#installation-using-jellyfin2samsung) or [Tizen Studio](https://github.com/brightcraft/moonlight-tizen/wiki/Installation-Guide#installation-using-tizen-studio) installation method. This specific build package includes the required Game Mode metadata, allowing the Tizen platform to properly enable Game Mode and prioritize low-latency optimization for the Moonlight app. Once installed, leave **Game Mode disabled** in Moonlight’s settings to utilize **Low Latency**. This combination allows Game Mode to activate properly and avoids streaming issues that occur when using **Ultra Low Latency**.

> [!WARNING]
> Game Mode metadata is considered experimental. It may still cause unstable performance, black screens, resolution corruption, or forced HDR activation (which prevents changing HDR from Moonlight's settings). Behavior varies significantly depending on your TV model and firmware version; while some users report total success, others continue to experience these known issues.

#### Option 2: Low Latency Only (Without Game Mode)

If you experience issues due to Game Mode metadata, the safest alternative is to install the standard `Moonlight.wgt` from the latest release, and keep **Game Mode disabled** in Moonlight’s settings to utilize **Low Latency**. While this results in slightly higher latency compared to **Ultra Low Latency** or **Game Mode Metadata**, it still avoids several streaming issues that occur specifically when **Game Mode** is enabled.

> [!TIP]
> To further reduce latency in this mode, it is highly recommended to open your TV's **Picture Settings** menu and disable post-processing features such as **Picture Clarity**, **Contrast Enhancer**, and any other artificial video enhancements.

---