# Research and source notes

Updated 2026-12-17. The following is derived from the user-supplied Yosh channel transcript archive and earlier discussion. Video descriptions are creator-reported, not independently reproduced here. The archive is not included in this public repo.

## Yosh: A06

[Absurd World Record](https://www.youtube.com/watch?v=1AGVABna3xQ): Yosh reports training an RL driver on TMNF A06, then altering the training map with walls to encourage ramp cuts and flips and practicing from reference positions. After about 2,000 training hours it had not beaten the target; he then froze learning and continued attempts over a weekend, reporting a faster run. Time unit, exact implementation, eligibility and current leaderboard require verification.

**Research lesson:** a locally convenient solution can become a plateau. Curriculum, demonstration, constrained training and separate evaluation may help investigate it. A guided training environment is not proof of completely unguided discovery.

## Yosh: A12

[2,351,672 Attempts](https://www.youtube.com/watch?v=nF4FxCTq6-Y): Yosh describes using the top 100 human runs to constrain the early route, random starting positions for practice, and a small perturbation to the first action to encourage adaptation. The agent explored the later portion, then training was frozen and attempts continued; he reports a 10.36-second run after over two million attempts.

He explicitly describes the game as deterministic in the A12 video. Apparently unpredictable outcomes can reflect sensitive initial conditions and limited observations, so treat randomness claims as hypotheses until tested. Do not conflate training hours, wall-clock time, simulation time or number of attempts. Neither video proves reliable performance from a single best result.

## Other channel evidence

- [A08](https://www.youtube.com/watch?v=l-ZS12gL_uk): the described AI discovered a two-drift tactic, but a human shortcut won the comparison.
- [A09](https://www.youtube.com/watch?v=wLPDtOcS-Yc): the creator describes learned grass and air-time techniques but human shortcuts remained faster.
- [A11](https://www.youtube.com/watch?v=-rwIRV7veYM): the creator describes the agent missing a key first-turn line.
- [From Scratch](https://www.youtube.com/watch?v=SX08NT55YhA): early learning-to-drive example.
- [Pipe driving](https://www.youtube.com/watch?v=kojH8a7BW04): unusual surface/control challenge.

## Candidate tools

| Candidate | Game | Why consider | Status |
|---|---|---|---|
| [Linesight](https://github.com/Linesight-RL/linesight) | Nations Forever | RL research and tool integration | Candidate; check versions, Windows and setup |
| [TMInterface](https://donadigo.com/tminterface/) | Nations/United Forever | Tool-assisted simulation and interaction | Review installation, versions and fair-play rules |
| [TMRL](https://github.com/trackmania-rl/tmrl) | Trackmania 2020 | RL framework and pretrained-agent instructions | Alternative; verify current access/setup |
| [TrackmaniaRL](https://github.com/TrackmaniaRL/TrackmaniaRL) | Trackmania 2020 | Framework with training, demonstrations and evaluation | Alternative; inspect setup and driver effects |

No claim that any candidate is Yosh's code. Verify licenses before redistributing code, pretrained weights, maps or replays. TrackMania versions and their integrations are not interchangeable.

## Full supplied channel index

- [AI vs Trackmania - A12](https://www.youtube.com/watch?v=9PRP7dtQItw) — 20261027
- [2,351,672 Attempts to Beat One World Record](https://www.youtube.com/watch?v=nF4FxCTq6-Y) — 20261026
- [AI vs Trackmania - A11](https://www.youtube.com/watch?v=-rwIRV7veYM) — 20261021
- [AI vs Trackmania - A10](https://www.youtube.com/watch?v=1sO9iENa_x0) — 20260904
- [AI vs Trackmania - A09](https://www.youtube.com/watch?v=wLPDtOcS-Yc) — 20260807
- [AI vs Trackmania - A08](https://www.youtube.com/watch?v=l-ZS12gL_uk) — 20260724
- [AI vs Trackmania - A07](https://www.youtube.com/watch?v=aU0Owv81QiM) — 20260703
- [AI vs Trackmania - A06](https://www.youtube.com/watch?v=ALurPBvDvcY) — 20260618
- [AI vs Trackmania - A05](https://www.youtube.com/watch?v=QYGLl-FqrAo) — 20260604
- [AI vs Trackmania - A04](https://www.youtube.com/watch?v=Wrme6xBNs3M) — 20260528
- [AI vs Trackmania - A03](https://www.youtube.com/watch?v=spdqbTQ36zw) — 20260521
- [AI vs Trackmania - A02](https://www.youtube.com/watch?v=yTGngHBjCyI) — 20260514
- [AI vs Trackmania - A01](https://www.youtube.com/watch?v=h-HnMr13MHQ) — 20260508
- [I Trained an AI to Beat This Absurd World Record](https://www.youtube.com/watch?v=1AGVABna3xQ) — 20260311
- [AI just Broke Trackmania's Greatest World Record](https://www.youtube.com/watch?v=zFLQU70QstY) — 20250903
- [AI Learns to Drive on Pipes](https://www.youtube.com/watch?v=kojH8a7BW04) — 20240313
- [Training an unbeatable AI in Trackmania](https://www.youtube.com/watch?v=Dw3BZ6O_8LY) — 20230930
- [AI Learns to Drive From Scratch in Trackmania](https://www.youtube.com/watch?v=SX08NT55YhA) — 20220312
- [AI learns to drive on pipes](https://www.youtube.com/watch?v=iZIPowqm-fo) — 20210618
- [AI teaches itself to drive in Trackmania](https://www.youtube.com/watch?v=a8Bo2DHrrow) — 20201113
- [AI plays the new Trackmania game (2020)](https://www.youtube.com/watch?v=Ul20KgkW2ZM) — 20200813
- [AI plays Trackmania](https://www.youtube.com/watch?v=_oNK08LvZ-g) — 20200612
- [Trackmania² C11 by yOsh (video test)](https://www.youtube.com/watch?v=u6bz5JC0G9g) — 20181213
