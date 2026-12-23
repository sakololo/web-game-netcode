# A research invitation to OpenAI

[Overview](README.md) · [Evidence](EVIDENCE.md) · [日本語](PROPOSAL.ja.md)

I am an independent developer building a browser game for friends. My first request is for OpenAI to take on this problem as a research project and release a practical solution as open source. I would also welcome support to continue the work myself. What matters most to me is that a small team anywhere can share a responsive multiplayer game through a link without committing to a permanent server bill.

## Can an AI discover what a system cannot observe?

An extra frame can move the origin of a shot without changing the transmitted input. A faster connection may deliver every input and still leave the host unable to tell which shot the player saw. The [paired examples](EVIDENCE.md) give us a way to test whether an AI can recognize that limit, propose a small change and try to disprove its own solution.

AI assistance has supported code inspection, simulation, test generation and counterexample analysis. People chose the objectives and rules. We have yet to establish how much AI improved the result, or whether a more capable system would do better.

## Proposed benchmark

1. **Find the smallest failure.** Give the agent only host-visible evidence for decisions. Have it construct two runs that agree on that evidence and differ on the displayed shot. A separate evaluator checks both runs and removes unnecessary conditions.
2. **Change one assumption.** Propose the least extra evidence or a shared rule for which poses may be displayed before firing. Specify bytes, waiting time, what a player could withhold, and a case that defeats the proposal. Keep privileged screen data for scoring.
3. **Test interactions.** Cross WebSocket alone and optional direct transport with baseline and candidate displays. Add fixed delay and W as controls. Compare fixed aim and ideal re-aim separately. Include open air, cover, path reversal, asymmetric stalls and slow clients. Swap seats. Reserve unseen maps and trajectories before tuning.
4. **Evaluate the research process.** At equal compute and time budgets, compare random testing, the present AI-assisted workflow and the proposed agent. Count independently reproduced distinct causes, minimal replay length and improvements retained on withheld cases. Report unsuccessful searches.

## Proposed decision rule

First reproduce the existing failures with a separate implementation. Require fewer ambiguous pairs on a fixed evaluation set. Reject broad adoption if newly lost shots outnumber rescues on shared displayed kills, or extra kills, confirmed covered deaths or duplicated actions increase. Reject hiding mistakes by reducing displayed opportunities. Report unknown cover separately, worst seat, p95/p99 and maximum confirmation delay, longest bad streak, CPU and bytes. Pre-register tolerances for performance costs before opening the test set.

These are proposed screening criteria. Players and designers still need to decide tradeoffs around cover and simultaneous fire. The first useful public milestone would be a game-independent replay fixture with a failing pair, an evaluator and a documented negative result. Remote trials, perceptual studies and relay accounting would follow before any performance or operating-cost claims.
