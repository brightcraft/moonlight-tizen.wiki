# Features Available in Moonlight Tizen

This page provides an overview of the features currently available in Moonlight Tizen. Availability and behavior may vary depending on TV hardware capabilities, Tizen version, host configuration, network environment, and connected peripherals.

## General Overview

- Compatible with all supported Tizen versions (5.5 or higher).
- Modern UI and UX with a clean interface and smooth navigation.
- Dedicated settings page organized into categories and options.
- Multi-language interface with automatic language detection.
- Built-in navigation guide and support resources to help users with common issues.
- Smart Hub Preview support for displaying and launching games.
- Customize the interface appearance by switching between light and dark themes.
- Reset all settings to their original values with a single action whenever needed.
- Check for new updates manually or automatically when the application starts.

---

## Connectivity Options

- Stream games from NVIDIA GameStream, Sunshine (including popular forks), Wolf, and Punktfunk-style hosts.
- Connect and pair with host PCs using IPv4, IPv6, or DNS hostnames with custom port support.
- Automatic local network host discovery using an HTTP subnet scanner.
- Centered host status indicator showing whether a host is online, offline, or unpaired.
- Wake-on-LAN support over IPv4 and IPv6 networks, with manual or automatic wake-up per host.
- Remove all paired host PCs at once with a single action whenever needed.

---

## Host Capabilities

- Sort application lists in ascending or descending order.
- Play audio from the host and client device simultaneously.
- Option to disable Moonlight's audio output entirely.
- AES-CBC audio decryption support for Wolf and Punktfunk-style hosts.
- Automatically adjust host PC resolution using *Optimize Game Settings*.
- Automatically close running apps or games on the host PC when streaming ends.
- Automatically toggle HDR state on the host PC to match the client's HDR setting.

---

## Input and Controller Support

- Keyboard and mouse support for browsing and navigation.
- Swap the left and right mouse buttons to suit your preference.
- Local co-op support with up to 4 connected controllers.
- Gamepad axis support for in-app navigation.
- Force feedback and mouse control through gamepad by long-pressing *Start*.
- Swap face buttons to match different controller layouts.

---

## Streaming Configuration

- Stream up to 4K 60 FPS HDR content with Stereo audio.
- Unlock frame rate options up to 120 FPS (requires a compatible TV with a high refresh rate panel).
- Increase video bitrate up to 150 Mbps (requires TV hardware with higher bitrate support).
- H.264, HEVC, and AV1 codec support (requires a supported host GPU).
- Dynamically select codec profile levels based on the configured resolution and frame rate.
- Choose between limited or full color range for more details in dark and bright areas.
- Frame pacing to delay frames that arrive too early and help balance video latency.
- Switch between Ultra Low Latency (Game Mode) and Low Latency (Video Enhancements).
- Option to optimize bitrate presets that balance stream quality, performance, and bandwidth usage.
- Choose between EMSS and Web Audio audio backends for audio playback.
- Support for 5.1 and 7.1 surround sound (requires compatible audio hardware and configuration).
- Audio synchronization to keep audio in sync with video for consistent playback.
- Audio jitter buffer to improve audio smoothness over unstable networks or compensate for audio delays.
- Display connection warnings and real-time stream information overlays.
- In-stream menu with keyboard shortcuts and session controls using the remote control.

...and many more features, improvements, and optimizations!

---

_This documentation is written by [BrightCraft](https://github.com/brightcraft/moonlight-tizen) with great effort and dedication, providing detailed guidance, tips, and support to help users use the Moonlight Tizen effectively._