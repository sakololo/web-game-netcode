# Web Game Netcode

[日本語](README.ja.md) · [Evidence and limitations](EVIDENCE.md) · [Research proposal to OpenAI](PROPOSAL.md)

**Can a match host tell what a player aimed at when the last update arrived but the screen did not refresh?**

A sniper rises while tracking a target. One extra frame updates the predicted height of the sniper’s eyes without sending a new input. The target pose and aim angle stay the same, yet the ray starts slightly higher and misses the head. In a controlled comparison, this happened in **7 of 80 constructed pairs** with matching recorded inputs and host decisions. Those seven pairs are test cases, not an estimate of how often this happens online.

We want two to six people to open a link and play a responsive game without asking a developer to rent a permanent match server. SKYBREAK, a browser FPS, is our test case. The longer-term goal is a reusable open-source library.

## Three questions behind one shot

| Question | What we observed | Limit |
| --- | --- | --- |
| Can everyone return to the same match? | A manual restart prototype resumed all six local 2v2 scenarios. The previous prototype resumed one. | One run per scenario. The host stayed alive. |
| Does the shot get fired? | In 18 matched local comparisons, ammunition was consumed on 51 of 54 attempts with an optional direct path versus 45 with WebSocket alone. | The direct option was slower in all three path-reversal cases. No hit was required. |
| Does the decision match the displayed shot? | On 250 simulated cases that looked lethal under both displays, a candidate restored 8 lethal outcomes and lost 24 previously correct ones. | We withheld the rule change. |

The last two studies independently used the manual restart prototype as their baseline. Their combined effect remains unknown. This is an interim research record dated 23 December 2026. The public demo below illustrates one display tradeoff. The private game and its test suite are outside this release.

## Try it in one minute

Save [experiment.html](https://github.com/sakololo/web-game-netcode/blob/main/experiment.html) using GitHub’s **Download raw file** button, then open it in a browser. It runs offline with no dependencies.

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

## Next test

Compare the transport and display changes separately and together, including a path that becomes slower mid-match. Freeze the rules before evaluation. Count losses on shots shared across displays, report both players’ views, and retain ambiguous cases. [Study design](PROPOSAL.md)

Native-level responsiveness, zero operating cost, safe host migration and competitive fairness remain open goals. A participant still runs the authority. Signaling, relay traffic and distribution may still cost money.
