# Web Game Netcode

[日本語](README.ja.md) · [Run the experiment](#try-it-in-one-minute) · [View source](experiment.html)

**How do you keep a fast-moving opponent smooth enough to track and close enough to their real position to aim at?**

Web Game Netcode explores multiplayer networking for small browser games. The goal is for two to six players to join through a link and get responsive controls and fair hit detection, without the developer paying for an always-on match server.

The first release is a standalone simulation. The longer-term goal is a networking library that works across game engines.

## Try it in one minute

Save [experiment.html](experiment.html) using GitHub’s **Download raw file** button, then open it in a browser. It runs offline with no dependencies.

1. Press **Play**. The white ring is the target's current position. The orange square jumps to each new update. The green dot interpolates between two updates already received.
2. Set **Render delay** to zero. Both methods now show the same position.
3. Restore the defaults, enable the **180 ms** pause and scrub through 2.4–2.7 seconds. Watch what happens when the receiver runs out of updates.

## What does smooth motion cost?

A single simulated jump sequence with 40 ms one-way delay and ±20 ms jitter gives these results.

| Display method | p95 distance from current position | Largest step in one frame |
| --- | ---: | ---: |
| Latest update | 0.861 m | 0.552 m |
| Interpolation, 110 ms behind | 1.137 m | 0.184 m |

The interpolated target takes smaller steps but trails the real one. Add the 180 ms pause and its largest step rises to **1.246 m**. A fixed delay cannot hide every interruption.

Both methods replay the same ordered stream at 20 updates/s. The simulation samples 360 frames at 60 Hz after a 500 ms warm-up, with a fixed random seed of 42. The target moves horizontally at 8 m/s, reverses direction and jumps. The p95 value is the 342nd smallest of 360 distances. These measurements describe a synthetic trajectory. They do not measure internet latency or hit rates.

## Research plan

1. **Motion.** Compare fixed and adaptive interpolation during jumps, landings and sudden reversals. Track both position error and frame-to-frame jumps.
2. **Hit detection.** Replay a shot from both players’ perspectives. Count shots that looked on target but missed, and hits that arrived after the other player reached cover.
3. **Connections.** Compare hosted WebSockets, direct WebRTC and relays for 1v1, 2v2 and 3v3. Measure connection success, tail latency, bandwidth, host departure and relay costs before choosing a default.
