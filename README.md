# Path Language

**Distilling a trillion-parameter Mixture-of-Experts' routing paths as discrete thoughts**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25676666.svg)](https://doi.org/10.5281/zenodo.25676666)

Kamiran Mamu · Independent Researcher · [ORCID 0009-0006-5501-5543](https://orcid.org/0009-0006-5501-5543) · December 2026

**Version 2** (31 December 2026): scaling study on 1M teacher lessons, contamination-free evaluation, and a correction to version 1. Paper: [`paper/path-language-v2.pdf`](paper/path-language-v2.pdf) · Zenodo v2: [add v2 DOI] · Version 1: [doi.org/10.5281/zenodo.25676666](https://doi.org/10.5281/zenodo.25676666)

---

## In one sentence

A small student learns to *read* the routing paths of a 1.1-trillion-parameter Mixture-of-Experts model: it names the teacher's "path word" for each token and continues from it, without running the teacher at test time. Its reading improves steadily with data; the gain in prediction is real but modest.

## The idea

Knowledge distillation usually transfers **what** a teacher outputs. A Mixture-of-Experts (MoE) teacher also shows **how** it processes each token: the experts it routes the token through. In Amazon-FMR/Ergo, every token passes through 8 experts in each of 63 layers, a 504-expert path.

We turn these paths into a vocabulary of **1,024 discrete path words** (thought types). A small student learns to name the teacher's path word in the middle of its network and to continue from it. At test time it uses only its own guesses.

A control student is identical in every way (parameters, losses, machinery), except that its path words are random. The difference between the two is the teacher-specific effect.

## Main results (version 2)

**Lessons.** 1,001,472 tokens of real Python code, each with the teacher's top-32 next-token distribution (99.0–99.5% of its probability) and its full 63-layer routing path. The teacher was run exactly, at its original MXFP4 precision, on one desktop PC.

**Test set.** Fixed at every training size: 18,414 held-out tokens from files never seen in training. Of these, **16,328 "clean" tokens** lie in no 32-token run that appears anywhere in the 1M-token training set.

![Path-language scaling](figures/path_language_scaling.png)

*(a) Gain from the teacher's path words over random words, on clean held-out tokens; points are seeds, diamonds the mean with its 95% confidence interval (n = 3). (b) Share of held-out tokens whose path word the student guesses right (chance 0.1%).*

| Training tokens | Gain on clean tokens [95% CI] | Gain on full test (6 runs) | Path word guessed right |
|---|---|---|---|
| 223,014 | 0.021 nats [−0.037, 0.079], p = 0.26 | 0.037 nats, p = 0.006 | 15.0% |
| 446,028 | **0.105 nats** [−0.004, 0.215], p = 0.053 | **0.138 nats**, p < 0.001 | 21.2% |
| 861,366 | 0.061 nats [−0.019, 0.140], p = 0.082 | 0.064 nats, p = 0.002 | **28.2%** |

What this shows:

- **The teacher's paths help at every size.** All 18 full-test runs and all 9 clean-test runs are positive.
- **The effect is modest and does not grow with data.** It is largest at the middle size, but the differences between sizes are not established with three runs each.
- **The student reads the teacher better and better** (15% → 21% → 28%, up to about 280× chance), but does not turn that into better predictions at the same rate. Using what it reads is the next problem.
- **Contamination does not explain the pattern.** Removing repeated text changes the gain little.

**Path words carry structure.** Two tokens with the same path word share 20–24% of their 504 path experts, against 8–9% for two random tokens.

## Correction to version 1

Version 1 reported a gain of **0.050 nats** (SD 0.010, three seeds) at 223k training tokens. Re-running the same configuration with the same seed gave 0.014: GPU non-determinism moves each model's loss by 0.02–0.03 nats, so seed spread alone understated the variation. Pooling six runs gives **0.037 nats** at that size, and 0.021 on clean tokens. Version 1 remains available unchanged on Zenodo.

The earlier result on standard distillation is not affected: top-32 distillation with expert heads improves on a text-only student by **0.251 nats** (three seeds), about ten times the run-to-run variation.

## How it was done

- **Teacher.** Amazon-FMR/Ergo: about 1.1T parameters, 64 layers, 16,128 routed experts, run **exactly** at MXFP4 on one desktop PC (RTX 3050, 8 GB VRAM, 32 GB RAM). Every chosen expert is computed in full. Collection took about 40 hours per million tokens.
- **Path words.** Each path becomes a random-projection fingerprint; K-means on training tokens gives 1,024 words.
- **Students.** Causal transformers (width 512, depth 8, context 1,024; 63–78M parameters, the difference being the vocabulary). The path-language student names a path word before block 4 and adds the word's vector to its state.
- **Evaluation.** A fixed test set at every size, a clean subset free of 32-token overlaps with training, three seeds per size, and 95% confidence intervals.

## Limitations

- Small effect (0.02–0.14 nats) and few runs; wide confidence intervals.
- At most 861k training tokens, one domain (Python), small students; the gap to the teacher remains above 3 nats. No downstream task (such as code completion) is evaluated yet.
- One construction of path words, one teacher, one corpus split.

## Status and roadmap

- [x] Exact forward pass of a 1.1T MoE on a desktop GPU
- [x] Lessons on 1M tokens of Python code
- [x] Path-language effect, controlled with random words
- [x] Scaling study at three sizes, with a contamination-free test (version 2)
- [ ] "Thought selects the gene": path words that route to growing, specialised modules, so that what the student reads changes how it computes
- [ ] Evaluation on code-completion tasks
- [ ] Code release

The code will be published in this repository. The teacher's weights are not redistributed.

## Citation

```bibtex
@misc{mamu2026pathlanguage,
  author       = {Mamu, Kamiran},
  title        = {Path Language: Distilling a Trillion-Parameter Mixture-of-Experts' Routing Paths as Discrete Thoughts},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v2},
  doi          = {[add v2 DOI]},
  url          = {https://doi.org/[add v2 DOI]}
}
```

## License

The paper and this text are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Contact

Kamiran Mamu · kam_ron_80@hotmail.com
