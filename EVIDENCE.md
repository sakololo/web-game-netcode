# What the experiments establish

[Overview](README.md) · [日本語](EVIDENCE.ja.md) · [Aggregate counts](counts.csv)

Research snapshot, 23 December 2026. SKYBREAK 3.5 R54.1. These are project records. Public aggregates support arithmetic checks. Independent reproduction of the underlying matches requires a separate release.

## 1. Local observations

**Recovery.** A participant’s PC runs a Node host at 60 updates per second, with two physics steps per update. WebSocket carries ordered inputs. In six local 2v2 scenarios including reloads and repeated disconnects, the earlier prototype recovered the original four players once. The manual restart variant did so six times. The longest wait was 109 seconds. All seats must be ready before the owner resumes with a three-second countdown. This variant is baseline A.

**Transport.** R2-24 compared A with an optional direct WebRTC route to the same authority, keeping WebSocket available to fill gaps in input order. One PC ran the host and browsers with imposed delays. Excluding two pilots, 18 paired comparisons covered 1v1 through 3v3. Guest 1’s 95th percentile input confirmation time fell in 14 pairs and rose in four, including all three reversals of the initial route advantage. Dry-fire attempts consuming ammo rose from 45/54 to 51/54. These are repeated attempts within matches. They do not measure accuracy or population rates.

**Rendering.** In R2-25, 60 instrumented views yielded 20,795 frame callbacks and 20,681 scene draws. A callback, a draw and light reaching a player’s eyes are different observations. The last was never measured.

## 2. Controlled simulations

**Order.** Without usable history, advancing a target first can shift its pose by one physics step, about 8.33 ms. Sampling at step start cut order-dependent outcomes or body-part changes from 391 to 0 in 3,200 paired boundary tests with unchanged survivors. A separate falling-player example changed who survived. This change was excluded from the following tests.

**Observation.** In L3-02, all 80 pairs matched on recorded inputs, displayed target pose, aim angle and host verdict. One extra frame changed predicted eye height in 45 pairs and changed a displayed head hit to a miss in seven. The host missed both times. In one pair, the predicted height rose from 1.86375 to 1.880598 m over 8 ms. Counting only lost shots would suggest an improvement from 28 to 21. No shot was rescued.

**Selection.** W estimates shooter and target together. On 50 selected cases from 19 families replayed nine ways, W retained 450/450 lethal matches at fixed aim. On eight excluded cases replayed nine ways it retained 0/72. Repeats are correlated. C includes the cost of receipt reports. The head filter can only veto a C kill in retrospective analysis. It uses predicted error, not a headshot requirement.

### New locations, fixed aim

44 locations × 4 seat/link assignments × 4 recovery states. S means that a ray from the simulated displayed eye along the submitted direction would be lethal against displayed geometry at 100 HP. H means a lethal host decision after any veto. Agreement counts S and H, loss counts S without H, extra counts H without S. Head and torso both qualify. A match may still differ in body part.

| Method | S | Agreement | Loss | Extra / non-S |
| --- | ---: | ---: | ---: | ---: |
| A | 274 | 256 | 18 | 78 / 430 |
| C | 356 | 340 | 16 | 132 / 348 |
| C with head veto | 356 | 308 | 48 | 22 / 348 |

The veto removes 110 extras at the cost of 32 agreements relative to C. Comparing A to the veto changes the display. Among the 250 cases lethal on both displays, 212 agreed in both, 8 were rescued, 24 newly lost and 6 missed by both. The apparent gain of 52 total agreements includes a change in what qualified. In a separate ideal re-aim comparison, agreements fell from 398 to 334 with the veto. Target cover was unknown in 32 cases at firing and 48 before notification. Missing observations stay unknown.

## 3. A conditional limit

Let f(E) be the decision to keep a kill given receipt set E and the remaining allowed evidence held fixed. If hiding receipts cannot improve the shooter’s outcome, E₁ ⊆ E₂ requires f(E₁) ≤ f(E₂).

At 33 fps, 19 ms jitter and a configured 185 ms downlink stall, one recovery displayed a head hit with 24 receipts. Another displayed a miss with those receipts plus one. Both ended at receipt 243 and the host saw a torso hit. Matching both displays requires 1 then 0, contradicting the constraint. This rules out perfect classification for that evidence and rule. Additional observations or a different display contract could distinguish the cases.

## 4. Transfer candidates and unknowns

With 54 intentional pre-send omissions in a local WebRTC test, computing deltas after omission increased successful reconstructions from 318 to 1,209 of 1,209. This is a sender policy test. In a separate 2v2 accounting exercise across six maps and five actions, reversible event encoding reduced first-seat downstream bytes from 684,376 to 649,476 including existing compression and WebSocket framing. Movement alone saved nothing. Neither estimate predicts relay bills.

The studies assume a rule-following host. Deliberate input timing, remote connectivity, device variation, simultaneous deaths, long-term costs and perceived fairness remain unresolved. No combined deployment or AI capability comparison has been demonstrated.
