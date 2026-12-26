<div align="center">

<img src="docs/images/banner.webp" alt="OnuVuti (অনুভূতি): a chat hub where each side sends and receives in the senses they can use" width="100%">

<br><br>

**A real-time chat prototype for people who are blind, deaf or mute.**<br>
Pick a sensory profile, link up with someone else, and the interface adapts how you send and how you receive.

![React](https://img.shields.io/badge/React_19-TypeScript-0f0f0f?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_7-Tailwind_CSS-0f0f0f?style=flat-square&logo=vite&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Express_5-0f0f0f?style=flat-square&logo=socketdotio&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-hand_gestures-0047FF?style=flat-square)
![face-api](https://img.shields.io/badge/face--api-expressions-9D00FF?style=flat-square)
![Status: archived](https://img.shields.io/badge/status-archived_prototype-FF4D00?style=flat-square)

[What it does](#what-it-does) &nbsp;·&nbsp;
[How it works](#how-it-works) &nbsp;·&nbsp;
[Run it](#run-it) &nbsp;·&nbsp;
[Limitations](#known-limitations) &nbsp;·&nbsp;
[Docs](#documentation)

</div>

---

*OnuVuti* (অনুভূতি) is Bangla for "feeling". The project was built for a hackathon at UIU in January 2026 and is kept here as a finished prototype.

<img src="docs/images/live-session.webp" alt="A live session: emoji messages received from a mute user, and a typed reply from a deaf user" width="100%">

<p align="center"><sub>A real session between two browsers, seen from the deaf profile. The other side is using the mute profile and composes messages from emoji.</sub></p>

## What it does

You start by choosing one or more profiles. They can be combined.

<img src="docs/images/profile-selection.webp" alt="Profile selection screen with blind, deaf and mute tiles; deaf and mute are selected" width="100%">

| Profile | How you send | How you receive |
| :-- | :-- | :-- |
| 🙈 **Blind** | Voice, turned into text by speech recognition | Every message read aloud |
| 🙉 **Deaf** | Typing and quick reactions | On-screen captions for anything the app speaks, a visual pulse, vibration and an animated waveform |
| 🙊 **Mute** | An emoji bar and the Expression Composer, which builds a message from up to five action, object and emotion symbols | The shared message feed, also read aloud |

<table>
<tr>
<td width="50%"><img src="docs/images/deaf-panel.webp" alt="Deaf profile panel with an animated waveform"></td>
<td width="50%"><img src="docs/images/mute-panel.webp" alt="Mute profile panel with emoji bar, GIF search and voice button"></td>
</tr>
<tr>
<td align="center"><sub>Deaf: activity shown as a waveform</sub></td>
<td align="center"><sub>Mute: one-tap emoji signals</sub></td>
</tr>
</table>

**Also in every profile**

- **Expression and gesture sensing.** The webcam feed is analysed in the browser. Detected moods and hand signs are shown and announced to you locally. Video never leaves the device.
- **Mediator.** A small set of rules watches the rhythm of a conversation and nudges you after ten seconds of silence, after three signals in a row without a reply, or when detected moods change quickly.
- **Interface settings.** Speech speed and pitch, plus colour vision filters.

## How it works

```mermaid
flowchart LR
    subgraph A["Browser A"]
        direction TB
        CAM["Webcam"] --> AI["face-api + MediaPipe"]
        AI --> BUS(["Event bus"])
        IN["Voice, text, emoji"] --> COMM["Communication context"]
        COMM <--> BUS
        BUS --> MED["Mediator rules"]
        BUS --> OUT["Speech, captions,<br>vibration, waveform"]
    end
    COMM <-->|"Socket.IO signals"| S["Relay server<br>:3001"]
    S <-->|"Socket.IO signals"| B["Browser B<br>same app, own profile"]
```

The server only relays small messages of the form `{ type, payload }`. **The receiving browser decides how to present them** based on its own profile, so the sender never needs to know how the other person will experience a message. Inside the browser, an event bus connects the camera models, mediator and visualiser without re-rendering React on every frame.

More in [Architecture](docs/architecture.md) and [Server API](docs/server-api.md).

## Tech stack

| Area | Used |
| :-- | :-- |
| Interface | React 19, TypeScript, Vite 7, Tailwind CSS |
| Realtime | Node.js, Express 5, Socket.IO |
| Vision, in the browser | `@vladmandic/face-api` for expressions, MediaPipe Gesture Recognizer for hands |
| Browser APIs | Speech synthesis and recognition, Vibration, Web Audio, Canvas |

## Run it

You need Node.js 20.19 or newer, and a Chromium-based browser for speech recognition.

```bash
git clone https://github.com/Cord1ess/Onuvuti_UIU_Hackathon.git
cd Onuvuti_UIU_Hackathon
npm ci
```

Then start both parts, in two terminals:

```bash
node server/index.js     # relay server on port 3001
npm run dev              # app on https://localhost:5173
```

1. Open `https://localhost:5173` in two windows and accept the self-signed certificate warning.
2. Choose a profile in each window and press **Communicate**.
3. Press **Initiate Link** in both. They connect to the same room.

Internet access is needed on first load, because the vision models and fonts come from public CDNs. No API key or `.env` file is needed.

## Known limitations

This is a hackathon prototype, not an assistive product, and it was not tested with disabled users. The main gaps:

- **GIF search no longer works.** It relied on Google's Tenor API, which was shut down in June 2026.
- **Some emoji are invisible.** Icons drawn through the shared `Emoji` component collapse to zero width, so quick reactions and composer buttons look blank, although they still send.
- **Braille vibration is cut short.** A notification pulse replaces the pattern as soon as it starts.
- **There is one shared room.** Everyone who links joins it, so pairs are not private.
- **Detected moods and gestures stay local.** They are not sent to the other person.

The full list, with causes and file references, is in [Known limitations](docs/known-limitations.md).

## Documentation

| Document | What is in it |
| :-- | :-- |
| [Architecture](docs/architecture.md) | Project layout, signal flow, vision pipeline and mediator rules |
| [Server API](docs/server-api.md) | Socket.IO events, HTTP routes and configuration |
| [Performance notes](docs/performance.md) | How the camera models were kept from slowing the interface |
| [Known limitations](docs/known-limitations.md) | Confirmed bugs, unfinished parts and what was checked |
| [Release notes](docs/release-notes.md) | What changed in 1.0 and 1.1.0 |
