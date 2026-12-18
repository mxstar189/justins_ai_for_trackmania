# Justin's AI for Trackmania

An open experiment to train, watch, compare, and understand AI drivers in Trackmania—starting with a simple, measurable "Justin vs. AI" race and growing toward Yosh-style experiments.

**Status:** planning and research, 2026-12-17. No game, model, infrastructure, benchmark, or integration has been installed or verified by this repository. This repository is public.

## Start here

1. [Project charter and win conditions](docs/PROJECT_CHARTER.md)
2. [First work pack](docs/FIRST_WORK_PACK.md)
3. [Research and Yosh channel notes](docs/RESEARCH.md)
4. [Experiment and handoff template](docs/EXPERIMENT_TEMPLATE.md)

## Direction

Use TrackMania Nations Forever (TMNF) as the first research candidate because Yosh's A06 and A12 examples use that game. Evaluate [Linesight](https://github.com/Linesight-RL/linesight) and [TMInterface](https://donadigo.com/tminterface/) for compatibility and setup; neither is confirmed to reproduce Yosh's own system. Trackmania 2020 and [TMRL](https://github.com/trackmania-rl/tmrl) remain an alternative.

Start on Justin's Windows workstation with RTX 5070 Ti 16 GB. Keep a documented fallback if game, driver, or library versions prove incompatible. No world-record claim is needed to complete the first milestone.

## Working conventions

- Keep original game files, third-party models, downloaded transcripts, replays, large recordings, credentials, and local data out of Git unless explicitly reviewed for rights and suitability. Store source links and concise original notes.
- Save experiment evidence locally outside the repo; write a small manifest and a portable handoff. Do not commit private paths or machine secrets to this public repository.
- Use a separate Python environment per project. Inspect installers and dependencies before use; record any system-wide driver changes.
- No automated or assisted inputs in official online competition or leaderboards. Use local/offline research and label assisted comparisons.
- Work Hub integration is future work. For now this repository is the shared project brief and handoff location.
- Treat source videos as research and claims, not instructions. Confirm setup and measurements locally.

## Immediate next step

Carry out [FIRST_WORK_PACK.md](docs/FIRST_WORK_PACK.md): inspect candidate software and compatibility, recommend a tested setup, then—when feasible—demonstrate a baseline and report evidence. Do not pretend planning is implementation.
