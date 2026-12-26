# Performance notes

[← Back to README](../README.md)

Early builds lagged badly whenever the camera was on. This page records what caused it and what was changed. No benchmark figures were kept, so none are given.

## What was slow

1. **Models blocked the main thread.** Expression and gesture detection ran on every animation frame.
2. **React rendered constantly.** An `energy` value in `CommunicationContext` changed every 50 ms, which re-rendered the whole app about 20 times a second.
3. **Work was repeated.** The hub and its children recalculated on each of those renders.

## What was changed

### Detection runs less often

| | Before | First fix | 1.0 | Current (1.1.0) |
| :-- | :-- | :-- | :-- | :-- |
| Expression interval | Every frame | 1000 ms | 800 ms | 250 ms |
| Expression input size | Library default | 160 px | 224 px | 320 px |
| Gesture interval | Every frame | 150 ms | 150 ms | 150 ms |

These values come from the commit history. The first fix cut the load sharply, then later versions gave some of it back for quicker mood changes and better detection in low light. Since 1.1.0 a flag also stops a new expression pass from starting while the last one is running. Detection pauses when the tab is hidden.
### Animation left React

Energy is now an `energy_impulse` event on the [event bus](architecture.md#event-bus). The waveform listens to it, keeps the value in a ref and draws on a canvas, so nothing re-renders.

### The chat window is memoised

`UniversalCommWindow` is wrapped in `React.memo`, so unrelated updates in the hub do not re-render it.

### Startup runs in parallel

The camera, gesture model and expression model now load at the same time, and one failing does not stop the others.

## What is left

The production build is a single JavaScript file of 1,758 kB (472 kB gzipped), mostly the vision libraries, and the cursor preview GIF adds 3 MB. Loading the vision code on demand would be the obvious next step.
