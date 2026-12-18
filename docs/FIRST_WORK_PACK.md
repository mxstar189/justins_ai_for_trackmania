# First work pack: make the AI drive

**ID:** TRACK-AI-001  
**Status:** proposed, not started  
**Target:** myNewComputer, Windows, RTX 5070 Ti 16 GB; verify actual state before changes.  
**Goal:** get a reproducible local baseline and one existing AI-controlled attempt, then recommend the shortest route to training.

## Scope

1. Inspect the machine, existing game installations, GPU/driver, available storage and Windows versions without printing credentials or private environment values. Avoid disrupting other AI workloads.
2. Review current project docs for TMNF, Linesight, TMInterface and any pretrained model. Determine exact compatible game/tool/Python/PyTorch versions, licensing, where downloads come from, how observations/actions are passed, whether accelerated simulation works, and whether inference or training is actually supported. Check project activity and install hazards.
3. Write a small decision table with verified facts, uncertainties, expected storage, any costs, system-wide changes and fallback. Compare Trackmania 2020 + TMRL if the first route is blocked.
4. Install the minimum in an isolated project environment after inspecting third-party installers. Do not change NVIDIA or system drivers without identifying the need and obtaining Justin's decision. Keep data outside source control. If access or installation is blocked, provide exact recovery steps rather than inventing completion.
5. Start the game and record one human run. Run the pretrained AI or smallest supported baseline on one local track. Save evidence: game and framework versions, configuration, screenshots/video if possible, time and finish/failure.
6. Propose a short training test with clear success criteria, expected resource and time limits, stop method and evaluation plan. Execute only if the setup supports it and the first test is bounded and safe for the host.
7. Return a summary with completed versus proposed, issue list, evidence manifest, paths, version/commit hashes, any changes to the machine and the next work pack.

## Definition of done

A human run and an AI-controlled attempt can be repeated from written steps, or the report identifies the verified blocker and concrete next action. A research report alone does not count as an AI demonstration. Do not claim that the chosen agent equals Yosh's proprietary/undisclosed implementation.

## Acceptance evidence

- OS, hardware, game edition/build, selected map, dependencies and repository commit.
- Human baseline and AI attempts, tools used, results and failure/timeout definitions.
- Machine setup and removal/rollback notes, including any system-wide effects.
- Evidence manifest with accessible local locations; no credentials or private files in this public repo.
- Training recommendation including whether runs use real-time, accelerated or unknown timing.

## Execution notes

This task authorizes research, compatibility checks, and a bounded local proof when carried out on the intended host; it is not evidence those actions have occurred. Treat machine-specific locations as unverified until checked. Avoid online rankings and official competitions. Do not copy third-party code or copyrighted video transcripts into the repo without checking rights. Protect existing projects and running services.
