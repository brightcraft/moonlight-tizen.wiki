## H.264 Codec Limitations on Samsung Tizen TVs

H.264 (AVC) on Samsung Tizen TVs is **generally limited to 1080p** because it is a **legacy and less-efficient codec** compared to H.265 (HEVC) or AV1. While the H.264 standard technically supports 4K at Level 5.1 and above, most Samsung TV hardware decoders are capped at **H.264 Level 4.1 or 4.2** to maximize efficiency. This limitation exists due to the high bitrate requirements of H.264 at higher resolutions such as 4K, which can exceed the **TV’s internal memory bandwidth** and cause **playback instability**.

### Alternative Solutions

Switch from H.264 to a high-efficiency codec such as **HEVC** or **AV1** (requires a supported host GPU). These modern codecs are specifically designed to stream high-resolution content with much lower bitrates while remaining compatible with the TV’s dedicated hardware decoders.

---

## Video Stuttering or Frame Skipping While Streaming

Probably you may have encountered video stuttering or “clunky” frames during streaming, despite the FPS stats reporting the correct value. This may occur due to a **display synchronization issue** at the Tizen system level, where TVs fail to initialize the maximum display refresh rate, resulting in frame skipping. On the other side, the Moonlight app simply renders within whatever refresh rate configuration the TV provides to the application. This behavior is related to how Tizen OS handles refresh rates at the system/application level and is not something that can be controlled or caused by Moonlight itself.

### Known Workarounds

Based on user reports, the only reliable workaround is to **switch to an external HDMI source** (e.g., gaming console) before launching Moonlight. Powering on a device on the HDMI port appears to force the TV to reinitialize its display refresh rate, after which Moonlight runs smoothly. Be aware that simply switching to the HDMI input without powering on the console does not fix it, and the issue returns after the TV is powered off, since the state resets.

---

## Streaming Issues When Game Mode Is Enabled (Tizen 9.0)

With Tizen 9.0, Samsung introduced platform-level changes to the **Game Mode pipeline** that can negatively affect **WASM-based internal applications**, such as Moonlight. As a result, the TV fails to properly activate Game Mode during streaming, even when **Game Mode (Ultra Low Latency)** is enabled in Moonlight’s settings. These changes can lead to various streaming issues, including video freezing on the first rendered frame, black screens, corrupted output at higher resolutions, instability at higher frame rates or bitrates, codec initialization failures, choppy or crackling audio, and other unpredictable behavior.

**Important Note:** These issues are **not caused by Moonlight**, but are the result of **breaking changes** introduced by the Samsung Tizen platform.

### Available Workarounds

Due to inconsistent behavior of Game Mode across TV models and firmware versions on this affected platform, there are only two workarounds available (neither guarantees a perfect experience in all cases).

#### Option 1: Game Mode Metadata + Low Latency Mode (Experimental Combination)

The following option attempts to enable Game Mode at the application-level using Game Mode metadata, which can provide the lowest possible latency when it works correctly. It can be applied either by using the prebuilt ForceGM variant (Option 1A) or by manually injecting the metadata (Option 1B), with both approaches relying on the same underlying mechanism and sharing the same limitations.

##### Option 1A: Use Prebuilt Force Game Mode Variant (Available in Release Assets)

To force Game Mode on affected Tizen TVs, download the variant `Moonlight-ForceGM.wgt` from the latest release and install it using the [Apps2Samsung](https://github.com/brightcraft/moonlight-tizen/wiki/Installation-Guide#installation-using-apps2samsung) installation method. This build package already includes the required Game Mode metadata, allowing the Tizen platform to attempt enabling Game Mode and prioritize low-latency optimization for Moonlight. Once installed, keep **Game Mode disabled** in Moonlight’s settings to utilize **Low Latency**. This combination allows Game Mode to activate properly (depending on the TV model) and avoids streaming issues that occur when using **Ultra Low Latency**.

##### Option 1B: Manual Game Mode Metadata Injection (Intended for Developers)

To manually force Game Mode on the application widget, apply the **Game Mode metadata** as described in [Samsung’s documentation](https://developer.samsung.com/smarttv/develop/guides/cloud_gaming/cg_implement_webapp.html#Prerequisites). Inject the metadata after importing the Moonlight widget into **Tizen Studio**, open the `config.xml` file, switch to the **Source** tab, and add the following line inside the `<widget>` element (preferably alongside other metadata):
```xml
<tizen:metadata key="http://samsung.com/tv/metadata/use.game.mode" value="true"/>
```
> Save the changes, install the application using the [Tizen Studio](https://github.com/brightcraft/moonlight-tizen/wiki/Installation-Guide#installation-using-tizen-studio) installation method, and keep **Game Mode disabled** in Moonlight’s settings to use **Low Latency**.

> [!WARNING]
> Be aware that Game Mode metadata is considered experimental. Its behavior varies significantly depending on TV model and firmware version. While some users report success, others may still experience known issues such as unstable performance, black screens, resolution corruption above 1080p, screen artifacts/flickering/glitches, forced HDR activation, and other unknown issues.

#### Option 2: Low Latency Mode Only (No Game Mode)

If the Game Mode metadata causes instability, install the standard `Moonlight.wgt` from the latest release, and keep **Game Mode disabled** in Moonlight’s settings to use **Low Latency**. While this results in slightly higher latency compared to **Ultra Low Latency** or **Game Mode Metadata**, it still avoids several streaming issues that occur specifically when **Game Mode** is enabled.

> [!TIP]
> To further reduce latency in this mode, it’s highly recommended to open your TV’s **Picture Settings** menu and disable any post-processing features such as **Picture Clarity**, **Contrast Enhancer**, and other similar video enhancements.

---