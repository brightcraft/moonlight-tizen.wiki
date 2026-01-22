## Streaming Issues When Game Mode Is Enabled (Tizen 9.0)

With Tizen 9.0, Samsung introduced platform-level changes to the **Game Mode pipeline** that appear to have unintended side effects, making **Ultra Low Latency** unstable for **WASM-based internal applications**, such as Moonlight. As a result, the TV fails to properly activate Game Mode during streaming, even when **Game Mode (Ultra Low Latency)** is enabled in Moonlight’s settings.

These changes can lead to various streaming issues, including video freezing on the first rendered frame, black screens, corrupted output at higher resolutions, instability at higher frame rates or bitrates, video codecs failing to initialize correctly, choppy or crackling audio, and other unpredictable behavior. For clarification, these issues are **not caused by Moonlight**, but are the result of **breaking changes** introduced by the Samsung Tizen platform.

### Available Workarounds

Due to the inconsistent behavior of Game Mode on Tizen 9.0, there are currently **two alternative solutions**, neither of which guarantees a perfect experience across all affected TVs.

#### Option 1: Game Mode Metadata + Low Latency (Experimental Combination)

To attempt enabling Game Mode at the Tizen platform-level, you can apply the **Game Mode metadata** as described in [Samsung’s documentation](https://developer.samsung.com/smarttv/develop/guides/cloud_gaming/cg_implement_webapp.html#Prerequisites). To do this, after importing the Moonlight widget into **Tizen Studio**, open the `config.xml` file, switch to the **Source** tab, and add the following line inside the `<widget>` element (preferably alongside other metadata):
```xml
<tizen:metadata key="http://samsung.com/tv/metadata/use.game.mode" value="true"/>
```
> Save the changes and proceed with installing the application on your TV by following the installation guide.

Once installed, leave **Game Mode disabled** in Moonlight’s settings to use **Low Latency** instead of **Ultra Low Latency**, as this combination may allow Game Mode to activate while avoiding some of the issues that occur when using **Ultra Low Latency**.

> [!WARNING]
> **Game Mode metadata** is considered experimental and may cause performance limitations, black screens, resolution corruption, forced HDR activation (preventing HDR changes from Moonlight’s settings), or behave differently depending on the TV model or firmware. Some users report that it works successfully, while others continue to experience the known issues mentioned above.

#### Option 2: Low Latency Only (Without Game Mode)

If you experience issues with **Game Mode metadata**, the safest option is to avoid using it, and keep **Game Mode disabled** in Moonlight’s settings to use **Low Latency**. While this results in slightly higher latency compared to **Ultra Low Latency**, it still avoids several streaming issues that occur specifically when **Game Mode** is enabled.

> [!TIP]
> It’s highly recommended to disable TV post-processing features such as **Picture Clarity**, **Contrast Enhancer**, and other video enhancements from **Picture Settings** in the TV menu to further reduce latency when **Low Latency** is active.

---