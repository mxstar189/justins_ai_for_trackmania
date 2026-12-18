# Project charter and win conditions

Updated: 2026-12-17. Status: proposed; implementation not started.

## Purpose

Build a local, observable AI racing lab that Justin can play with, learn from, and extend. Compare human and AI driving, demonstrate reinforcement learning and other approaches, and preserve evidence so experiments can be understood and repeated.

## Overall win

Justin can open a documented local setup on his Windows PC, play a selected track, run at least one AI driver, watch its behavior, and compare human and AI attempts and training progress. A new collaborator can reproduce an experiment from the repository and a documented local evidence package.

## Milestones and acceptance

### M0 — Feasibility and baseline
- Identify actual game edition, track, license/access, installation sources, hardware/software and precise third-party versions; verify dependency and license compatibility.
- Launch the game and complete one local human run; save time and available replay or screenshot.
- Run an existing pretrained agent if supported, or document a repeatable minimal alternative and the exact blocker. Do not call the milestone passed if no agent ran.
- Record evidence, host specs, commands, dependencies, costs, and any incompatibility. Confirm no production systems affected.

### M1 — Justin vs. AI: first local race
- Select one short track, fixed game build, rules, controls, and start conditions. Record at least five human attempts and at least 20 AI evaluation attempts; include all finishes and failures, not just bests. If this is too slow, report the actual sample and why.
- Capture best, median and spread of successful finish times, attempts, finishes and finish rate. Define the timeout and failure classification ahead of evaluation. Show both runs side by side where feasible; if ghost/video comparison is unavailable, provide screenshots, results table and evidence locations.
- Record whether the AI is pretrained or trained locally, observations available, actions and any tool assistance. Name human and AI categories clearly.
- Export a concise report with replay/video paths or links, configuration, seed where applicable, and known limits. User can repeat steps and observe an AI-controlled run.

### M2 — Train and evaluate
- Run a small local training session with configurable duration/stop, periodic checkpoints and a restart path; save final model and settings.
- Log training progress separately from evaluation. Evaluate a frozen checkpoint using a predeclared seed/perturbation set, no gradient updates, and a consistent attempt budget.
- Compare at least two checkpoints or a baseline vs trained model under the same evaluation conditions; report mean/median and completion rate as well as best. Document limitations and results even if training does not improve.

### M3 — Local experiment dashboard
- Local browser view shows experiment identity, active/stopped status, attempts, finishes, failures, best and typical times, progress over time, checkpoint and evidence links.
- Persist results in a user-selected local data folder separate from Git. Be usable on PC and phone/tablet; LAN exposure is an explicit configuration decision, with no Internet exposure assumed.
- Provide start/stop only when control, isolation, failure recovery, and permissions are implemented and tested. A read-only view is acceptable first.

### M4 — Research lab
- Compare at least two meaningful configurations, e.g. reward function, observations, human demonstrations, exploration or starting states; keep compute and attempt budgets visible.
- Test on at least one held-out course or modified start, with train/test separation declared in advance. Show individual seeds, failures and variability.
- Optionally investigate ramp cut, flip, shortcut, recovery, curriculum and human demonstration. Clearly mark any changed maps, checkpoint starts or game tools.
- Multi-host experience collection and Work Hub orchestration are optional later work, subject to a separate design and host impact review.

## Guardrails and measurement

Record wall-clock time, game/simulated time if available, attempts, and training updates separately; 2,000 game hours must not be assumed to equal 2,000 hours on the clock. If testing variability, identify perturbations and seeds, report the attempt budget and distributions; do not call the game stochastic based only on visually similar inputs. Use local/offline tracks; no official leaderboard submission or competition automation.

Separate optimization goals: best possible single run, reliable median/finish rate, and generalization to unseen tracks. A faster best attempt alone is not evidence of better reliability. Human-versus-AI comparison must disclose assisted tooling, track modifications, resets and attempt budgets.

## Decisions

| Decision | Default proposal | Status |
|---|---|---|
| First game | TMNF for Yosh-style research | Proposed; verify Windows/install |
| Framework | Evaluate Linesight first, not assumed compatible | Open |
| First track | Simple short local track, final selection after tool setup | Open |
| AI inputs | Document actual supported observations before comparing | Open |
| Execution | Windows workstation, isolated Python environment | Proposed |
| Data location | Local persistent folder outside Git | Path to confirm on host |
| Dashboard | Later; read-only prototype first | Proposed |
| Budget | Short, operator-visible initial runs; no 24/7 training until agreed | Proposed |
| Repository | Public GitHub collaboration now; Work Hub later | Current direction |

## Future opportunities

Human demonstration/behavior cloning, curriculum and checkpoint starts, reward shaping, ensembles, live commentary, highlight generation, custom training courses, and multiple workers. These are possibilities, not implemented commitments. Training concepts can inform research workflows for trading, but success in a deterministic game does not demonstrate market profitability.
