<div align="center">

<a href="assets/logo.pdf"><img src="assets/egointent-logo-primary.png" alt="EgoIntent" width="300"></a>

<h1>EgoIntent: A Pre-Outcome Micro-Step Benchmark for Understanding What, Why, and Next</h1>

<p>
  <a href="https://github.com/YePan2/EgoIntent"><img src="https://img.shields.io/badge/PROJECT-PAGE-0D8ACC?style=for-the-badge&amp;logo=github&amp;logoColor=white&amp;labelColor=555555" alt="Project Page" height="40"></a>
  <a href="https://arxiv.org/abs/2603.12147"><img src="https://img.shields.io/badge/PAPER-ARXIV-C81D25?style=for-the-badge&amp;logo=arxiv&amp;logoColor=white&amp;labelColor=555555" alt="Paper on arXiv" height="40"></a>
  <a href="https://huggingface.co/datasets/py2279105943/EgoIntent"><img src="https://img.shields.io/badge/DATASET-HUGGINGFACE-F37032?style=for-the-badge&amp;logo=huggingface&amp;logoColor=white&amp;labelColor=555555" alt="Dataset on Hugging Face" height="40"></a>
</p>

</div>

Official repository for the paper: **EgoIntent: A Pre-Outcome Micro-Step Benchmark for Understanding What, Why, and Next.**

> Egocentric videos show what people see and do, but understanding behavior also requires inferring the intentions behind each action. We introduce **EgoIntent**, a pre-outcome micro-step benchmark with **3,014 manually annotated steps** from 32 videos across 15 daily-life scenarios. It evaluates three complementary dimensions: **Local Intent (What)**, **Procedural Intent (Why)**, and **Next-Plan (Next)**, using only visual evidence available before the current outcome appears. Experiments with 15 multimodal large language models show that strong scores often rely on static boundary cues: correct temporal order and longer history provide limited—and sometimes negative—benefits. EgoIntent therefore measures whether models genuinely understand evolving procedural intent rather than merely recognize completed actions.

<p align="center">
  <a href="assets/teaser-figure.pdf">
    <img src="assets/teaser.png" alt="EgoIntent performance comparison" width="100%">
  </a>
</p>

## 🚀 News

- **[2026-12]** Our paper, **EgoIntent**, has been accepted to **AAAI 2027**. 🎉🎉🎉
- **[2026-08]** The EgoIntent dataset and project repository are publicly available.

---

## 🌟 Highlights

- **Pre-outcome reasoning:** Every observation ends before the step's key outcome is visually revealed, preventing retrospective recognition from replacing intent inference.
- **What–Why–Next formulation:** Each micro-step is annotated with **Local Intent** (What), **Procedural Intent** (Why), and **Next-Plan** (Next).
- **Fine-grained human annotation:** EgoIntent contains **3,014 manually constructed micro-steps** from **32 egocentric videos** across **15 indoor and outdoor scenarios**.
- **Comprehensive evaluation:** We evaluate **15 MLLMs** with reference-based accuracy and complementary reference-free diagnostics.
- **Shortcut diagnostics:** Controlled studies test temporal order, motion, context length, visual evidence, and outcome/future leakage.

---

## Benchmark Overview

Given a pre-outcome egocentric video clip, a model predicts three open-ended labels:

| Dimension | Question | Definition |
|---|---|---|
| **Local Intent** | What? | The actor's immediate goal in the current micro-step. |
| **Procedural Intent** | Why? | The functional role of the current step in the broader procedure. |
| **Next-Plan** | Next? | The action most likely to occur immediately after the observation boundary. |

The model receives no activity name, scene label, narration, answer option, reference annotation, or future frame.

### Reference-Free Diagnostics

Four complementary metrics assess prediction quality without access to the reference answer:

| Metric | Full Name | Definition |
|---|---|---|
| **GF** | **Visual Grounding Faithfulness** | Whether the prediction is supported by visible evidence. |
| **HIC** | **Hierarchical Intent Consistency** | Whether Local Intent and Procedural Intent form a valid goal hierarchy. |
| **TPC** | **Temporal Progression Consistency** | Whether the current and future predictions follow a coherent temporal order. |
| **NPF** | **Next-Plan Feasibility** | Whether the proposed next action is immediately feasible from the observed state. |

<p align="center">
  <a href="assets/method-figure.pdf">
    <img src="assets/method.png" alt="EgoIntent construction and task definition" width="100%">
  </a>
</p>

## 📦 Dataset

The complete dataset is hosted on Hugging Face:

### [🤗 py2279105943/EgoIntent](https://huggingface.co/datasets/py2279105943/EgoIntent)

Download it with the Hugging Face CLI:

```bash
huggingface-cli download \
  --repo-type dataset \
  py2279105943/EgoIntent \
  --local-dir ./data/EgoIntent
```

Or with Python:

```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="py2279105943/EgoIntent",
    repo_type="dataset",
    local_dir="./data/EgoIntent",
)
```

Please consult the [Hugging Face dataset card](https://huggingface.co/datasets/py2279105943/EgoIntent) for the latest file organization, access conditions, and usage terms. The source videos originate from Ego4D; users must also comply with the applicable Ego4D licenses and terms.

## 📊 Main Results

Reference-based scores measure semantic agreement with human annotations on the complete benchmark. **Overall** is the mean of Local, Procedural, and Next. GF, HIC, TPC, and NPF are complementary reference-free diagnostics; the two groups use different Judges and are not directly comparable.

| Model | Local | Procedural | Next | Overall | GF | HIC | TPC | NPF |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Doubao-Seed-2.1-Turbo** | 57.98 | **63.62** | **43.78** | **55.13** | **74.47** | **85.19** | **78.86** | **76.75** |
| Qwen3.5-Plus | **57.99** | 57.76 | 42.38 | 52.71 | 73.30 | 81.62 | 76.97 | 75.52 |
| Gemini-3.5-Flash | 43.34 | 48.31 | 32.72 | 41.45 | 58.79 | 70.24 | 62.66 | 60.66 |
| Amazon-Nova-2-Lite-V1 | 37.98 | 42.96 | 22.84 | 34.59 | 55.05 | 63.75 | 56.77 | 54.93 |
| **Qwen3-VL-32B-Instruct** | **45.14** | **52.81** | **30.44** | **42.80** | **69.84** | **81.32** | **75.12** | **72.68** |
| Qwen3-VL-8B-Instruct | 40.86 | 45.03 | 26.59 | 37.49 | 61.18 | 71.50 | 64.75 | 62.34 |
| Qwen2.5-VL-7B-Instruct | 35.41 | 42.45 | 22.53 | 33.46 | 52.20 | 64.98 | 53.85 | 51.87 |
| Qwen2-VL-7B-Instruct | 37.42 | 39.57 | 22.53 | 33.18 | 51.26 | 60.19 | 48.67 | 46.81 |
| Molmo2-8B | 35.10 | 41.01 | 20.55 | 32.22 | 52.50 | 62.14 | 54.01 | 51.83 |
| InternVL3-8B | 34.25 | 40.16 | 18.51 | 30.97 | 47.46 | 60.94 | 49.14 | 46.58 |
| Molmo2-O-7B | 32.36 | 37.32 | 19.02 | 29.57 | 49.29 | 57.77 | 48.42 | 46.33 |
| LLaVA-Video-7B-Qwen2 | 33.14 | 33.42 | 15.65 | 27.41 | 49.51 | 54.29 | 47.49 | 45.48 |
| Kimi-VL-A3B-Thinking-2506 | 27.11 | 33.19 | 14.98 | 25.09 | 40.15 | 50.94 | 39.35 | 37.10 |
| InternVL2-8B | 21.60 | 28.25 | 12.58 | 20.81 | 33.12 | 43.32 | 34.72 | 32.55 |
| LLaVA-NeXT-Video-7B | 13.36 | 15.51 | 5.76 | 11.54 | 24.37 | 27.89 | 20.59 | 19.53 |

The best closed-source model reaches 55.13 Overall; the strongest open-weight model reaches 42.80. Next-Plan is the most difficult dimension for every evaluated model.

See [`results/leaderboard.md`](results/leaderboard.md) for detailed metric notes.

---

## Repository Structure

```text
EgoIntent/
├── assets/                  # README figures and project branding
├── paper/EgoIntent.pdf      # Anonymous paper manuscript
├── results/leaderboard.md   # Full benchmark results
└── README.md
```

## 💬 Citation

If you find EgoIntent useful, please cite the paper. The final BibTeX entry will be added after publication.

## Acknowledgements

EgoIntent is constructed from Ego4D source videos. We thank the Ego4D team and the benchmark annotators and reviewers.
