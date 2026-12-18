# Experiment and handoff template

Copy this template for a new run. Replace unknowns; mark unverified claims clearly. Keep sensitive details and large artifacts outside this public repository.

## Identity

- Experiment ID / date / operator:
- Question and hypothesis:
- Status: proposed / running / blocked / complete
- Repo commit; game edition/build; track and version:
- Machine and relevant software versions:
- Framework and model/checkpoint source, version, license:
- Observation inputs, controls, reward and training assistance:
- Modified track, resets, checkpoints, tools and limitations:

## Protocol

- Training maps and held-out evaluation maps:
- Human benchmark protocol and attempt budget:
- AI training budget: wall-clock / game time / attempts / updates, as available:
- AI evaluation checkpoint frozen: yes / no
- Evaluation attempts, timeout, failure definition and seed/perturbation set:
- Stopping rule; changes made during run:

## Results

- Human: attempts / finishes / best / median / spread:
- AI: attempts / finishes / best / median / spread:
- Distribution and failures, including unfinished runs:
- Observations, uncertainty and confounders:
- What failed or did not improve:

## Evidence and handoff

- Config and code commit/hash:
- Model hash and checkpoint location:
- Logs and metrics location:
- Replays/screenshots/video location and access method:
- Changed files, drivers or services; rollback:
- Commands/steps needed to reproduce (redact secrets):
- Next action and owner:
