# Known limitations

[← Back to README](../README.md)

OnuVuti is archived as it was at the end of the hackathon. These issues were found while documenting the code in December 2026 and have been left unfixed on purpose.

## No longer available

- **GIF search returns nothing.** Google shut down the Tenor API on 30 June 2026. The GIF panel opens but stays empty.

## Messages and display

- **Icons from the `Emoji` component are invisible.** The Twemoji images load, but their wrapper collapses to zero width. This affects quick reactions, emoji-type messages in the feed, the composer buttons and the camera mood icon. The buttons still work. (`src/components/Emoji.tsx`)
- **The Speech button shows a broken character.** The emoji was saved with the wrong encoding. (`src/features/SensoryHub.tsx`)
- **Some readouts are fixed text.** "Latency: 24ms", "Gesture Sync: Detected" and "Tactile Braille Engine: Synchronized" never change.

## Accessibility

- **Braille vibration is interrupted.** An incoming text starts the pattern, then the standard 200 ms notification pulse replaces it at once. The patterns are also simplified placeholders: only a to j have their own, and they are not real Braille cells. (`useSensors.ts`, `UniversalCommWindow.tsx`)
- **Pointer descriptions cover almost nothing.** The blind profile speaks labels under the pointer, but in that profile only the hub background has one. Buttons are not described. (`src/hooks/useHapticSight.ts`)
- **The waveform does not show sound.** It reacts to messages and nudges, not to audio.
- **"Chromatic correction" does the opposite.** The filters simulate colour blindness. With protanopia selected, the green and orange of the interface become almost the same colour. (`src/index.css`)
- **Profile tiles have no text label,** only an emoji, and the custom cursor hides the system one.
- **Speech is on for everyone,** including the deaf profile, and recognition is set to US English only.

## Connection and sessions

- **Everyone shares one room.** The room name is fixed, so a third person joins the same conversation and sees every message.
- **Leaving is not announced.** If the other person disconnects, your session still shows as live.
- **The other person's profile is always empty.** The connection handler reads the profile from before it was chosen. Nothing visible depends on it today, because each browser adapts to its own user. (`src/context/CommunicationContext.tsx`)
- **Mixed content on a network address.** The page uses HTTPS but the relay uses HTTP. Chromium logs a warning for this, and other browsers may refuse the connection.
- **No authentication or rate limiting.** Do not expose the relay to the internet.

## Sensing

- **Detected moods and gestures are not sent to the other person.**
- **The mediator can nudge too often.** It counts every camera detection as a signal from you, so a changing expression can trigger the imbalance prompt without any message being sent.

## Code

- There are no automated tests.
- `npm run lint` reports 27 errors and 5 warnings, most of them uses of `any`.
- `server.js` in the root is an earlier prototype with different events. The app needs `server/index.js`.
- `gsap`, `lenis` and `canvas-confetti` are installed but never imported.

## What was checked

Run on Windows 11 with Node.js 24 and Chromium, in December 2026:

| Check | Result |
| :-- | :-- |
| `npm ci` and `npm run build` | Pass |
| Two browsers link and exchange text and emoji both ways | Works |
| Messages are spoken, and captioned for the deaf profile | Works |
| Expression and gesture models load and detect from still test images | Works |
| Mediator silence nudge | Works |
| GIF search | Fails, service closed |

Speech output and vibration were checked by recording the calls the app makes, not on a physical device. Speech recognition, phones and browsers other than Chromium were not tested.
