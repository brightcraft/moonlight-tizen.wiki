## Streaming Issues When Game Mode Is Enabled (Tizen 9.0)

Tizen 9.0 introduced changes to the **Game Mode pipeline** that make **Ultra Low Latency** unstable for internal apps. As a result, the TV may **not actually enter Game Mode automatically**, even when **Game Mode (Ultra Low Latency)** is enabled from Moonlight’s settings. **Common symptoms** you may experience include video freezing on the first rendered frame, black screen, corrupted output at higher resolutions, instability at higher frame rates or bitrates, video codecs not working properly, choppy audio, and other unknown issues.

### Workarounds

1. **Disable Game Mode to use Low Latency**

- In Moonlight’s settings, turn off **Game Mode** to switch from **Ultra Low Latency** to **Low Latency**, which allows streaming on Tizen 9.0, though with slightly higher latency. **Low Latency** does not prioritize minimal latency for games like **Ultra Low Latency**, as it’s more suitable for movies, sports, or other video content that benefits from post-processing enhancements.
> [!TIP]
> Recommended to disable any post-processing features, such as **Picture Clarity**, **Contrast Enhancer**, and other enhancements in the TV menu when streaming in **Low Latency** to minimize added latency.

2. **Use the [Tizen Metadata](https://developer.samsung.com/smarttv/develop/guides/cloud_gaming/cg_implement_webapp.html#Prerequisites) to Force Game Mode**

- Open the `config.xml` file in **Tizen Studio** after importing the widget, switch to the **Source** tab, and add the following line inside the `<widget>` element (preferably next to other metadata):
  ```
  <tizen:metadata key="http://samsung.com/tv/metadata/use.game.mode" value="true"/>
  ```
- After that, **save the changes** you made and continue installing the application on your TV by following the installation guide.
> [!WARNING]
> This attempts to force Game Mode, but results are **not guaranteed**. Some TVs may still experience common symptoms as mentioned above; use this only if you want to experiment, as it is an **experimental**, last-resort workaround. Otherwise, stick with the first method.

---