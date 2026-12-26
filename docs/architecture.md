# Architecture

[← Back to README](../README.md)

OnuVuti is a single-page React app plus a small Node.js relay. All sensing and all adaptation to a user's profile happen in the browser.

## Project layout

```text
├── server/index.js                         Relay server used by the app
├── server.js                               Earlier server prototype, not used by the app
├── index.html                              Page shell and web fonts
├── src/
│   ├── main.tsx, App.tsx                   Providers, then profile selection or hub
│   ├── index.css                           Theme styles, animations, colour filters
│   ├── context/
│   │   ├── AccessibilityContext.tsx        Profiles, speech and colour settings
│   │   └── CommunicationContext.tsx        Socket connection, peer and messages
│   ├── features/
│   │   ├── SensoryHub.tsx                  Main screen, starts and stops the services
│   │   ├── EventBus.ts                     Typed event bus (mitt)
│   │   ├── CameraManager.ts                One shared webcam stream
│   │   ├── ExpressionService.ts            Facial expressions (face-api)
│   │   ├── GestureService.ts               Hand gestures (MediaPipe)
│   │   ├── DecisionLayer.ts                Turns detections into announced emoji
│   │   └── MediatorAgent.ts                Conversation nudges
│   ├── hooks/
│   │   ├── useSensors.ts                   Speech, sound, vibration, Braille patterns
│   │   └── useHapticSight.ts               Speaks labelled areas under the pointer
│   └── components/                         Chat window, composer, camera, waveform, settings
└── docs/
```

## Life of a message

```mermaid
sequenceDiagram
    participant A as Sender
    participant S as Relay server
    participant B as Receiver
    A->>S: join_resonance (room, profile)
    B->>S: join_resonance (room, profile)
    S-->>A: peer_joined
    S-->>B: peer_joined
    A->>S: send_signal (type, payload)
    S-->>B: receive_signal
    B->>B: Add to feed and pulse the waveform
    B->>B: Speak, caption or vibrate, by own profile
```

What happens on receipt, from `UniversalCommWindow.tsx` and `SensoryHub.tsx`:

| Receiver's profile | Effect of an incoming message |
| :-- | :-- |
| Any | Shown in the feed and read aloud |
| Not blind | A short ping |
| Deaf | Caption bar, coloured border pulse, vibration. Text also starts a Braille-style pattern |
| Blind and deaf | A distinct triple-pulse vibration in place of the single one |

## Vision pipeline

Both models share one webcam stream from `CameraManager`, which asks for 640 × 480 and falls back to any available camera.

| | Expressions | Gestures |
| :-- | :-- | :-- |
| Library | `@vladmandic/face-api` (TinyFaceDetector + FaceExpressionNet) | MediaPipe Gesture Recognizer |
| Runs on | WebGL, or CPU if that fails | CPU |
| Interval | 250 ms, never overlapping | At least 150 ms apart |
| Reported when | Top score is 0.2 or higher, and the result changed | Score above 0.5 |
| Announced when | Score above 0.8, at most every 3 s | A supported sign, at most every 1.5 s |

The supported signs are thumbs up, thumbs down, victory, open palm and "I love you". The camera panel also labels a pointing finger and a closed fist.

Detections go to the event bus. `DecisionLayer` turns strong ones into an emoji that is announced with speech, sound and vibration. This is local feedback only: nothing from the camera is sent to the server or the other person.

## Mediator

`MediatorAgent` is described in the code as an agent, but it is a set of fixed rules with no language model. It runs only while linked.

| Rule | Trigger | Prompt shown |
| :-- | :-- | :-- |
| Silence | 10 seconds with no signal | "Resonance Fading... Send Pulse?" |
| Imbalance | 3 signals from you with no reply | "Equilibrium Shift. Share Energy." |
| Turbulence | 3 different moods in a row | "Emotional Turbulence. Center Yourself." |

Each nudge also gives the waveform a small burst of energy.

## Event bus

| Event | Emitted by | Used by |
| :-- | :-- | :-- |
| `camera_ready` | CameraManager | Camera panel |
| `expression_detected` | ExpressionService | Hub, camera panel, DecisionLayer, Mediator |
| `gesture_detected` | GestureService | Camera panel, DecisionLayer, Mediator |
| `interaction_triggered` | Communication context, Mediator | Hub, Mediator |
| `energy_impulse` | Communication context, Mediator | Waveform |
| `speech_triggered` | Speech hook | Captions for the deaf profile |

## Interface style

The look is neobrutalist: hard black borders, offset shadows, flat saturated colours and heavy italic type. Colours and fonts are defined in `tailwind.config.js`.

<img src="images/settings.webp" alt="Settings dialog with colour vision filters and speech speed and pitch sliders" width="100%">
