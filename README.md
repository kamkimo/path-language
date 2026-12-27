# Path Language

**Distilling a trillion-parameter Mixture-of-Experts' routing paths as discrete thoughts**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25676666.svg)](https://doi.org/10.5281/zenodo.25676666)

Kamiran Mamu · Independent Researcher · [ORCID 0009-0006-5501-5543](https://orcid.org/0009-0006-5501-5543) · December 2026

---

## In one sentence

A small student learns to *think* in the routing paths of a 1.1-trillion-parameter Mixture-of-Experts model: it names the teacher's "path word" for each token, continues from it, and improves on unseen code, without ever running the teacher at test time.

## The idea

Knowledge distillation usually transfers **what** a teacher outputs. A Mixture-of-Experts (MoE) teacher also shows **how** it processes each token: the experts it routes the token through. In Amazon-FMR/Ergo, every token passes through 8 experts in each of 63 layers, a 504-expert path.

We turn these paths into a vocabulary of **1,024 discrete path words** (thought types). A small student learns to name the teacher's path word in the middle of its network and to continue from it. At test time it uses only its own guesses.

## Main results

All numbers are on 18,414 held-out tokens of real Python code from files never seen in training. Students have 63.5M parameters and were trained on 223,014 tokens.

**Path words carry structure.** Two tokens with the same path word share 23–24% of their 504 path experts, against 8% for two random tokens.

**The student thinks like the teacher.** Without the teacher, it guesses the teacher's path word on unseen code **14.7%** of the time, about **147× chance** (0.1%).

**The teacher's paths help, beyond the machinery.** A control with identical parameters, losses and machinery, but random path words, isolates the teacher-specific effect:

| Seed | Path language | Random words (control) | Gain from the teacher's paths |
|---|---|---|---|
| 0 | 4.914 | 4.970 | 0.056 nats |
| 1 | 4.913 | 4.968 | 0.055 nats |
| 2 | 4.922 | 4.961 | 0.039 nats |
| **Mean** | **4.916** | **4.966** | **0.050 nats** (positive in every seed) |

**Where it stands** (mean held-out loss over 3 seeds, same size, same data):

| Student | Loss |
|---|---|
| Text only | 5.262 |
| Standard top-32 distillation + expert heads | 5.011 |
| Path machinery with random words | 4.966 |
| **Path language** | **4.916** |
| Teacher (Ergo), same tokens | 0.327 |

## How it was done

- **Teacher.** Amazon-FMR/Ergo: about 1.1T parameters, 64 layers, 16,128 routed experts, run **exactly** at its original MXFP4 precision on one desktop PC (RTX 3050, 8 GB VRAM, 32 GB RAM). Every chosen expert is computed in full.
- **Lessons.** For 252,928 tokens of real Python code, we stored the teacher's top-32 next-token distribution (covering 99.0–99.3% of its probability) and its full 63-layer routing path.
- **Path words.** Each path becomes a random-projection fingerprint; K-means on training tokens gives 1,024 words.
- **Students.** Causal transformers (width 512, depth 8, context 1,024). The path-language student names a path word before block 4 and adds the word's vector to its state.

Full details are in the paper: **[doi.org/10.5281/zenodo.25676666](https://doi.org/10.5281/zenodo.25676666)**

## Limitations

- Small scale: 223k training tokens, one domain (Python), 63.5M-parameter students.
- Three seeds; one construction of path words; one teacher.
- The gap to the teacher remains large. Whether the gain grows with more data is the main open question.

## Status and roadmap

- [x] Exact forward pass of a 1.1T MoE on a desktop GPU
- [x] Lessons on 253k tokens of Python code
- [x] Path-language result, confirmed over 3 seeds
- [ ] Lessons extended to 1M tokens (in progress)
- [ ] Scaling study: does the path-language gain grow with data?
- [ ] "Thought selects the gene": path words that route to growing, specialised modules
- [ ] Code release

The code will be published in this repository. The teacher's weights are not redistributed.

## Citation

```bibtex
@misc{mamu2026pathlanguage,
  author       = {Mamu, Kamiran},
  title        = {Path Language: Distilling a Trillion-Parameter Mixture-of-Experts' Routing Paths as Discrete Thoughts},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v1},
  doi          = {10.5281/zenodo.25676666},
  url          = {https://doi.org/10.5281/zenodo.25676666}
}
```

## License

The paper and this text are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Contact

Kamiran Mamu · kam_ron_80@hotmail.com
