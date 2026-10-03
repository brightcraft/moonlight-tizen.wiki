## Quick Checklist

Before reporting a problem, some quick checks may help determine where the issue is coming from.

- Is it a crash, or is Moonlight unable to start streaming?
  - If Moonlight crashes or cannot start streaming, consider reporting the issue with the necessary logs.
- Does the problem occur on an older version of Moonlight Tizen?
  - If an older version works correctly, the problem may have been introduced by a recent change. Consider reporting the issue and include the affected and working versions.
- Did Moonlight Tizen work correctly on this TV before?
  - If it worked correctly before, something may have changed on the TV, host PC, network, or Sunshine configuration.
- Did the problem start after changing a setting?
  - If so, revert recently changed Moonlight, Sunshine, TV, or network settings and test again.
- Does Moonlight work with other clients, especially official Moonlight clients?
  - If the same problem occurs with other clients when connecting to the same host, there may be an issue with the host PC, Sunshine, network, or game rather than Moonlight Tizen.
- Does the problem occur with other games or applications?
  - If the problem only occurs with one game or application, it may be specific to that game, application, or its configuration.
- Have you tried restarting the TV and host PC?
  - Temporary issues with the TV, Sunshine, network connection, or host encoder can sometimes be resolved by restarting the devices.
- Have you tried lowering the resolution, frame rate, or bitrate?
  - If the problem disappears after lowering these settings, the original configuration may be exceeding the capabilities of the host encoder, network, or TV.
- Have you tried both Ethernet and 5 GHz Wi-Fi?
  - If the problem occurs only over one connection type, this can help determine whether it is related to the network connection.
- Have you checked the on-screen statistics?
  - Network latency, frame drops, decoding latency, and other available statistics can help identify whether the problem is related to the network, host, or TV.
- Have you checked the [Known Issues & Limitations](https://github.com/brightcraft/moonlight-tizen/wiki/Known-Issues-%26-Limitations) page?
  - Some problems are related to specific Tizen versions, TV hardware, network configurations, or known platform limitations.

### Black Screen or Video Does Not Start

If a streaming session connects but the screen remains black or video does not start:

- Try a lower video **resolution**, **frame rate**, and **bitrate**.
- Try a different supported **video codec**.
- If possible, test the same host using another Moonlight client.
- Check whether the problem occurs only with a specific resolution, frame rate, or codec combination.

> [!IMPORTANT]
> If a black screen or unstable connection error occurs over **wired Ethernet**, but streaming works normally over **Wi-Fi**, you may be experiencing a network speed-mismatch issue, not a Moonlight bug. See [Common Streaming Issues over Wired Ethernet Connection](https://github.com/brightcraft/moonlight-tizen/wiki/Known-Issues-%26-Limitations#common-streaming-issues-over-wired-ethernet-connection) for the cause and available solutions.

### High Frame Drops Over Wi-Fi Connection

When streaming over Wi-Fi, use a reliable **5 GHz connection** whenever possible. If frame drops occur:

- Check the Wi-Fi signal strength between the TV and access point.
- Move the TV or access point if the signal is weak.
- Try a less congested Wi-Fi channel. Some Samsung TV models may have compatibility issues with **DFS channels**, so try a non-DFS channel if possible.
- Temporarily reduce the Moonlight bitrate to determine whether the issue is related to available wireless throughput.
- If possible, test using wired Ethernet to determine whether the issue is specific to Wi-Fi.

### Unstable Connection or Streaming Interruption

If the stream becomes unstable, freezes, or shows frequent frame drops, check whether the issue occurs at different **resolutions**, **frame rates**, **bitrates**, and other related settings. Temporarily lower these settings and test again. If the stream becomes stable, gradually increase the settings to determine which setting triggers the problem.

Also check the encoder selected in Sunshine. Make sure Sunshine is configured to use the **hardware encoder** rather than software encoding. Software encoding can place significantly more load on the host CPU and may negatively affect streaming performance.

Additionally, check whether the issue occurs over both **Ethernet and 5 GHz Wi-Fi**. If it only occurs over wired Ethernet, the TV’s Ethernet connection or the network path may be responsible. See [Common Streaming Issues over Wired Ethernet Connection](https://github.com/brightcraft/moonlight-tizen/wiki/Known-Issues-%26-Limitations#common-streaming-issues-over-wired-ethernet-connection) for issues specifically involving TVs connected via Ethernet cable.

### Common Audio Issues While Streaming

If audio is distorted, delayed, crackling, or frequently stuttering:

- If using the **EMSS** audio backend, try switching to **Web Audio**.
   - Web Audio is generally the preferred audio backend and may resolve audio issues related to the EMSS implementation.
- If using the **Web Audio** backend, adjust the audio jitter buffer:
   - Increase the **audio jitter buffer** to help keep audio smooth over an unstable network.
   - Decrease the **audio jitter buffer** to reduce audio delay.
- Test with the audio configuration set to **Stereo** instead of a **Surround Sound** options.
- Ensure you’re using **Steam Streaming Speakers** with the audio format set to **16 bit, 48000 Hz**.
- Try adjusting the **Steam Streaming Speakers** volume on the host PC to **80%** instead of maximum.
- Temporarily lower the streaming bitrate and check whether the audio problem changes.
- If applicable, test with an external audio device instead of the TV speakers.
- Restart the TV and streaming session.

### Streaming Issues After Changing Sunshine Settings

If streaming issues begin after changing Sunshine settings, revert the relevant **encoder**, **codec**, **resolution**, **frame rate**, or **quality** settings and test again. If the problem disappears, reapply the changes one at a time to identify which setting is causing the issue.

High-resolution and high-frame-rate streams can place significant load on the host GPU’s hardware encoder. A configuration that works correctly at **4K@60** may not have enough encoder headroom for **4K@120**, potentially resulting in streaming issues.

If the problem occurs only after changing Sunshine settings, compare the current configuration with the previous one and revert any changes that may have increased the host’s encoding workload.

### Poor Image Quality at High Streaming Settings

If the image becomes **heavily compressed, blocky, or bitrate-starved** despite using a high bitrate, check the host GPU’s **video encoder utilization** before increasing the bitrate further.

A saturated hardware encoder may be unable to produce encoded video data at the configured bitrate. This can make the resulting image look like a bitrate or network limitation even when the network connection itself is working correctly. The point at which this occurs depends on the **host GPU**, streaming **resolution**, **frame rate**, **codec**, and other encoder settings.

For example, testing with an **NVIDIA GPU** showed that reducing the NVENC workload reduced encoder utilization from approximately **92% to 52%** and increased the measured video data reaching the TV from approximately **12 Mbps to 63 Mbps**, using the same client, bitrate, and network connection.

If encoder utilization is very high:

- Reduce or disable demanding Sunshine encoder options such as **two-pass encoding** or **spatial AQ**.
- Try a less demanding encoder preset, such as **P1 (Fastest)** when using NVIDIA NVENC.
- Reduce the streaming **resolution** or **frame rate**.
- Check whether image quality improves after reducing the encoder workload.