# ECE 649 — Generative AI

**University of Miami · Department of Electrical and Computer Engineering**  
Fall 2026 · 3 Credits · Wednesdays 11:15 AM–2:00 PM · MEB 409

Instructor: Dr. Willie McClinton · wbm43@miami.edu

---

## Course Overview

This repository contains all course materials for ECE 649 — Generative AI. The course covers generative AI foundations through advanced topics including transformers, LLMs, diffusion models, flow matching, robotics, 3D generation, molecules, agents, and RAG systems.

## Repository Structure

```
handson-notebooks/    # Hands-On Generative AI (Sanseviero et al.) companion notebooks
probml-notebooks/     # Probabilistic Machine Learning (Murphy) companion notebooks
resources/            # Supplemental readings, papers, and reference materials
```

## Schedule

| Wk | Date | Part | Topics |
|----|------|------|--------|
| 1 | Aug. 19 | I — Foundations | What is Generative AI; probabilistic ML basics |
| 2 | Aug. 26 | I — Foundations | Generative problem formulation; latent representations, VAEs |
| 3 | Sept. 2 | II — Text & Code | Text modeling history: n-grams, RNNs, seq2seq |
| 4 | Sept. 9 | II — Text & Code | Transformers, LLMs, scaling, instruction tuning |
| 5 | Sept. 16 | III — Diffusion & Flow | Image generation history; diffusion setup |
| 6 | Sept. 23 | III — Diffusion & Flow | Diffusion formalized; flow matching |
| 7 | Sept. 30 | IV — Robotics | Generative policies; vision-language-action models |
| 8 | Oct. 7 | IV — Robotics | World models; sim-to-real · **Project proposal due 11:59 PM** |
| 9 | Oct. 14 | V — 3D & Molecules | 3D representations; NeRFs, Gaussian splats |
| 10 | Oct. 21 | V — 3D & Molecules | Molecular generation; generative science |
| 11 | Oct. 28 | VI — Agents & RAG | RAG: ingestion, embeddings, vector search |
| 12 | Nov. 4 | VI — Agents & RAG | AI agents; agentic workflows, OpenClaw |
| 13 | Nov. 11 | Integration | Synthesis Parts I–III; evaluation and safety |
| 14 | Nov. 18 | Integration | Synthesis Parts IV–VI · **Final project presentations** |

*No class Nov. 25 (Thanksgiving Recess). Final exams Dec. 3–9.*

## Assessment

| Component | Weight | Date |
|-----------|--------|------|
| Quizzes & participation | 20% | Throughout |
| Mid-term exam | 20% | Fri., Oct. 9 |
| Final exam (cumulative) | 20% | Dec. 3–9 |
| Final project & presentation | 40% | Proposal Oct. 7; Presentation Nov. 18 |

## Textbooks

- **Hands-On Generative AI** — Sanseviero, Cuenca, Passos, Whitaker (O'Reilly)
- **[Probabilistic Machine Learning: An Introduction](https://probml.github.io/pml-book/book1.html)** — Kevin P. Murphy (MIT Press) — free PDF download
- **[Probabilistic Machine Learning: Advanced Topics](https://probml.github.io/pml-book/book2.html)** — Kevin P. Murphy (MIT Press) — free PDF download

## Background Resources

### 3Blue1Brown

Visual, intuition-first math and ML — highly recommended before diving into the notebooks.

| Series | Link |
|--------|------|
| Essence of Calculus | [youtube.com/playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) · [3blue1brown.com](https://www.3blue1brown.com/?topic=calculus) |
| Essence of Linear Algebra | [youtube.com/playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · [3blue1brown.com](https://www.3blue1brown.com/?topic=linear-algebra) |
| Compression & Information Theory | [youtube.com/playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDMnKBMOHC3Dxl59aborC_L8) · [3blue1brown.com](https://www.3blue1brown.com/?topic=information-theory) |
| Neural Networks / Deep Learning | [youtube.com/playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · [3blue1brown.com](https://www.3blue1brown.com/?topic=neural-networks) |

### Welch Labs

Recent AI video series covering concepts relevant to this course.

- [Welch Labs — AI Videos](https://www.youtube.com/@WelchLabs/videos)

## AI Assistants

This repo includes context files that tell AI coding assistants about the course — the codebase structure, course topics, textbooks, and conventions — so they can give accurate, relevant answers to student questions without needing everything re-explained each time.

### [`CLAUDE.md`](CLAUDE.md) — for Claude

Loaded automatically by Claude Code (`claude` CLI) from the repo root. When using Claude.ai or the API, paste its contents into your first message or add it to a Project. Once Claude has this context it can explain notebook code, generate cells aligned to a specific week, compare model families, and help draft project proposals — all grounded in this course's material.

### [`.github/copilot-instructions.md`](.github/copilot-instructions.md) — for GitHub Copilot

Read automatically by GitHub Copilot in VS Code whenever you open this repository — no setup needed. It steers inline completions and Copilot Chat toward course-relevant libraries (`torch`, `transformers`, `diffusers`), preferred variable naming, notebook conventions, and the two main textbooks. Use `@workspace` in Copilot Chat to ask questions across the whole repo.

