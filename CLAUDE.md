# CLAUDE.md

<!-- 
This file is read automatically by Claude Code from the repo root. No setup needed.
For Claude.ai / Claude.com: paste this file's content into your first message, or add it to a Project.
For API / scripts: include this file's content in your system prompt.
-->

## Project: ECE 649 — Generative AI (Fall 2026)

University of Miami course repository. 14-week graduate course on generative AI. Contains Jupyter notebooks and supplemental materials.

## Repository Layout

```
handson-notebooks/    # Notebooks for Hands-On Generative AI (Sanseviero et al., O'Reilly)
probml-notebooks/     # Notebooks for Probabilistic Machine Learning (Murphy, MIT Press)
resources/            # Papers, slides, and supplemental references
```

## Course Parts

| Part | Topic |
|------|-------|
| I | Foundations of AI and Generative Systems |
| II | Text & Code — Transformers and LLMs |
| III | Diffusion & Flow Matching — Image, Audio, Video |
| IV | Robotics and Simulators |
| V | 3D Shapes and Molecules |
| VI | Agents, RAG, and OpenClaw |

## Textbooks

- *Hands-On Generative AI* (Sanseviero et al.) — implementation focus; maps to `handson-notebooks/`
- *Probabilistic Machine Learning: An Introduction* (Murphy) — theory focus; maps to `probml-notebooks/book1/` — https://probml.github.io/pml-book/book1.html
- *Probabilistic Machine Learning: Advanced Topics* (Murphy) — theory focus; maps to `probml-notebooks/book2/` — https://probml.github.io/pml-book/book2.html

## Key Concepts by Part

**Part I — Foundations**: generative vs. discriminative models; random variables, distributions, MLE; entropy, cross-entropy, KL divergence; autoencoders, VAEs, latent spaces. *Books*: Hands-On Chs. 1 & 3; Murphy Intro Chs. 1–2, 4, 6, 20; Murphy Advanced Chs. 20–21.

**Part II — Text & Code**: n-grams, RNNs, seq2seq; tokenization, autoregressive factorization, next-token prediction; attention, Q/K/V, transformer blocks, positional encoding; pretraining, scaling laws, instruction tuning, RLHF/DPO, prompting. *Books*: Hands-On Ch. 2; Murphy Intro Ch. 15; Murphy Advanced Ch. 22.

**Part III — Diffusion & Flow**: GANs, VAEs for images; forward/reverse diffusion, noise schedules, UNets, DDPM/DDIM, score matching, classifier-free guidance; normalizing flows, flow matching, probability paths, vector fields. *Books*: Hands-On Ch. 4; Murphy Advanced Chs. 23–25.

**Part IV — Robotics**: action/trajectory generation, imitation learning, behavior cloning, diffusion policies; vision-language-action (VLA) models; world models, learned dynamics, sim-to-real transfer.

**Part V — 3D & Molecules**: meshes, point clouds, voxels, NeRF, Gaussian splatting; text-to-3D / image-to-3D; SMILES, molecular graphs, validity/novelty/property conditioning; protein structure prediction, diffusion for molecules.

**Part VI — Agents & RAG**: document ingestion, chunking, embeddings, vector databases, reranking; grounded generation, citations; tool use, ReAct/CoT planning, memory, execution loops; multi-agent workflows, OpenClaw.

## Assessment Schedule

| Component | Date |
|-----------|------|
| Project proposal due | Wed Oct 7, 2026 at 11:59 PM |
| Mid-term exam | Fri Oct 9, 2026 |
| Final project presentations | Wed Nov 18, 2026 |
| Final exam (cumulative, Parts I–VI) | Dec 3–9, 2026 |

## Conventions — Always Follow

- All notebooks must run top-to-bottom without manual intervention.
- Import all dependencies in the first cell of every notebook.
- Add a markdown cell before each code block explaining what it demonstrates.
- Never hardcode API keys or tokens; use `os.environ` or `python-dotenv`.
- Use HuggingFace `AutoModel` / `pipeline` as the default for model loading.
- Prefer readable variable names matching course terminology: `noise_schedule`, `latent_vector`, `token_ids`.
- Keep notebook cells short and focused — one concept per cell.
- When generating code or explanations, frame them within the course part the topic belongs to.
