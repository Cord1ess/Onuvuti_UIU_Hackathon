# Release notes

[← Back to README](../README.md)

## 1.1.0 (10 January 2026)

Camera fixes and mobile support.

**Fixed**

- Facial expressions were looked up in the gesture map, so moods never matched. They now use their own map.
- Video was paused by mobile browsers when its element was hidden.
- Corrupted emoji in parts of the interface, and GIF search.

**Changed**

- The camera, gesture model and expression model start in parallel, and one can fail without stopping the rest.
- Expression detection runs every 250 ms at 320 px, with a score threshold of 0.2 for low light, and never overlaps itself.
- The idle timeout is effectively off, so detection no longer goes to sleep.
- A neutral mood is shown as "Active" in place of "Scanning...".

**Added**

- HTTPS in development, through `@vitejs/plugin-basic-ssl`, so phones can use the camera.
- The server address follows the page's hostname.
- Inline video playback on iOS and a fallback camera request.

## 1.0 (8 January 2026)

First complete version.

- Realtime sessions over Socket.IO.
- Blind, deaf and mute profiles with their own inputs and outputs.
- Expression Composer, GIF search and the rule-based mediator.
- First round of [performance work](performance.md).
