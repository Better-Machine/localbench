# localbench

An open benchmark and tuned skill packs for people who run models locally.

localbench answers one question with a number and an interval: on my hardware, with my
model, quant and runtime, does this setup finish the work, and is a change worth making?
It scores finished agent work, not tokens per second. It records the full deployment
(weights, quant, runtime, chat template, context, sampling, hardware), so every result can
be reproduced.

## Status

Pre-registration only. There is no harness, no task set and no result yet.
[RULES.md](RULES.md) was committed first, before anything was built or tuned, so that
results can be checked against rules that were fixed in advance.

## Plan

1. Seal the task sets and publish the holdout hashes.
2. Build the harness, with Ollama and llama.cpp support first.
3. Run baselines: no skill vs. the original skills.
4. Tune the first pack on the tune split, then score it on the holdout.
5. Release v0.1 with every result, nulls included, and open outside submissions.

The first pack is a local-tuned version of [mattpocock/skills](https://github.com/mattpocock/skills).
Four of its skills have checkable outcomes and are scored: tdd, diagnosing-bugs,
code-review and implement. A local version of Karpathy's
[llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) may follow,
but only if v0.1 proves useful.

## Prior work

This project builds on others' methods rather than replacing them:

- [SkillsBench](https://www.alphaxiv.org/abs/2602.12670): paired with/without-skill evaluation.
- [skill-eval-harness](https://github.com/adewale/skill-eval-harness): tune and holdout discipline.
- [LocalScore](https://github.com/cjpais/LocalScore): speed on home hardware.

What localbench adds is skill lift measured on local deployments, broken down by quant,
runtime and hardware tier.

Upstream skills keep their own authors and licenses. Every pack credits its source and
pins the exact commit it was tuned from.

## License

MIT. See [LICENSE](LICENSE).
