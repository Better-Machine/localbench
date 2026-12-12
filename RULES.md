# localbench rules, version 1

Committed 2026-12-12, before any task set exists, before any pack is tuned, and
before any result has been produced. Every published result names the rules version
it was produced under. These rules change only through a new version with a dated
changelog entry; a change never applies to results that were produced earlier.

## 1. What localbench claims, and what it doesn't

localbench measures how often an agent finishes checkable work on a given local
deployment, and how much a skill pack changes that rate. It does not rank models in
general, measure raw speed (LocalScore does that well), or claim that a result on one
deployment carries over to another.

## 2. Terms

- **Tuple**: everything that defines a deployment. That covers the weights (with a file
  hash), quant, runtime and its version, chat template, context length, sampling settings,
  hardware, and harness version. Every result is tied to one tuple.
- **Condition**: what the agent is given for a task. There are three:
  - `none`: no skill.
  - `original`: the upstream skill, pinned to a commit.
  - `tuned`: the localbench version of that skill.
- **Cell**: one task × tuple × condition.
- **Tune split / holdout**: the two disjoint parts of a task set (see section 4).
- **Tier**: a hardware class.

| Tier | Typical rig |
| --- | --- |
| T1 | 16 GB laptop or 8 GB GPU |
| T2 | 32 GB CPU or integrated GPU |
| T3 | 24–32 GB discrete NVIDIA GPU |
| T4 | 64–128 GB unified memory |
| T5 | 192 GB+ unified memory |

## 3. Scoring

1. **The primary score is task success**: pass or fail, decided by a deterministic
   verifier, such as hidden tests, an expected file state, or a planted defect named by
   file and line. No model grades a primary score.
2. **No cloud model takes part in scoring** at any point.
3. **Secondary measures are always labeled secondary.** They cover reliability (aborted
   runs, malformed tool calls, timeouts, loops), cost (wall-clock time and tokens per task,
   plus energy where a meter exists) and any model-judged metric. A judged metric must also
   be reproducible with a local judge.

## 4. Splits and the holdout

1. Every task set is divided into a tune split and a holdout before any tuning against it.
2. The holdout stays private. When it is sealed, the SHA-256 hash of its manifest is
   committed to this repository (`holdout/<set>-<version>.sha256`). That commit must come
   before any tuning commit for that set.
3. After each release, the holdout used for that release is published, so its hash can be
   checked, and a new holdout is sealed for the next release.
4. Tasks are frozen once sealed. Fixing a broken task creates a new task-set version;
   results from different versions are never compared.

## 5. Tuning

1. Packs are tuned only against the tune split. The holdout is never run during tuning.
2. Every tuning change is committed with a one-line reason. Each change is also measured
   on its own on the tune split, so the release shows which changes earned their place.
3. Upstream skills are pinned to a commit, and the `original` condition always uses that
   pinned version.

## 6. Repetitions and statistics

1. Every cell runs at least 3 times. Any number used in a headline claim comes from at least
   5 repetitions.
2. Comparisons between conditions are paired: the same tasks on the same tuple.
3. Uncertainty is a 95% interval from a paired bootstrap over tasks (10,000 resamples).
   A difference is reported as a difference only when the interval of the paired difference
   excludes zero. Otherwise it is reported as "no measurable difference".
4. All repetitions are kept. Re-running a cell to replace an unwanted result is not allowed;
   reruns are added and reported alongside the original runs.

## 7. Publication

1. Every holdout run is published, including null and negative results.
2. Each result is published with its tuple, raw traces, configs, harness version and rules
   version.
3. No result is published before the harness has passed its reproducibility check: two
   runs of the same tuple on different machines must agree within the interval in 6.3.

## 8. Outside submissions

Anyone may submit runs. A submission counts as verified once it reproduces from its
recorded tuple on a second machine. Until then it is shown as unverified.

## 9. Conflict of interest

Better Machine writes both the tuned packs and the benchmark that scores them. That is a
home-field risk. Sections 4 through 8 exist to contain it, and outside submissions and
audits are welcome.

## 10. Stop rules

These are fixed now, so sunk cost doesn't decide later:

1. If runs of the same tuple disagree by more than the effects we hope to measure, no
   results are published until the harness is fixed.
2. If tuning shows no measurable lift on the holdout at any tier, that finding is published
   and work on further pack ports stops. The harness is still released.
3. If no outside submission or issue arrives within about 60 days of v0.1, public work
   stops and localbench remains an internal tool.

## Changelog

- v1 (2026-12-12): first version.
