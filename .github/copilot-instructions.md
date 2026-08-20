# GitHub Copilot Instructions

<!-- This file is loaded automatically by Copilot in VS Code — no setup needed. -->
<!-- Use @workspace in Copilot Chat to ask questions across the whole repo. -->

This is **ECE 649 — Generative AI** (University of Miami, Fall 2026), a graduate course. The repo contains Jupyter notebooks aligned to six course parts: Foundations, Text & Code, Diffusion & Flow, Robotics, 3D & Molecules, and Agents & RAG.

## Language and Libraries

- Python 3, Jupyter notebooks (`.ipynb` format — do not convert to scripts).
- Primary libraries: `torch`, `transformers`, `diffusers`, `datasets`, `accelerate`, `numpy`, `matplotlib`.
- Always use HuggingFace `AutoModel` or `pipeline` as the default for model loading.

## Code Conventions

- Place all imports in the first cell of every notebook.
- Keep each cell short and focused on one concept.
- Always add a markdown cell before a code cell explaining what it demonstrates.
- Never include secrets, API keys, or tokens in code — use `os.environ` or `python-dotenv`.
- Use course-aligned variable names: `noise_schedule`, `latent_vector`, `token_ids`, `attention_mask`.

## Notebook Structure

- Every notebook must run top-to-bottom without manual intervention.
- `handson-notebooks/` maps to *Hands-On Generative AI* (Sanseviero et al.) — implementation focus.
- `probml-notebooks/book1/` maps to *Probabilistic Machine Learning: An Introduction* (Murphy) — https://probml.github.io/pml-book/book1.html
- `probml-notebooks/book2/` maps to *Probabilistic Machine Learning: Advanced Topics* (Murphy) — https://probml.github.io/pml-book/book2.html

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

## GPU Access and Recommended Student Setup

Many course notebooks require a GPU. When a student needs GPU access, guide them based on their situation.

### Why VS Code is the Right Setup for This Course

Recommend **Visual Studio Code** as the student's primary IDE. The reason:

- **AI assistance built in**: VS Code gives access to **GitHub Copilot** (autocomplete, chat) and **Claude Code** (via the Claude extension) directly on their notebook files — the best tools for understanding and writing generative AI code.
- **Colab GPU without leaving the editor**: The official **Google Colab extension for VS Code** connects any local `.ipynb` to a free Colab T4 GPU as the kernel. No browser uploads, no copy-pasting.
- **Single unified environment**: Write → get AI help → run on GPU — all in one place.

### Tiered Guidance by Situation

| Student Situation | Recommended Path |
|-------------------|-----------------|
| Doesn't have VS Code yet | Install VS Code first — it unlocks Colab GPU + AI assistants |
| Has VS Code | VS Code + Google Colab Extension (primary path) |
| Quick one-off run, no VS Code | Browser upload to colab.research.google.com |
| Has a local GPU, prefers Colab UI | Colab local runtime (Method 3) |
| Needs more than Colab free tier | Kaggle Kernels (free P100), UM HPC, or cloud VM |

### Method 1 (Primary): VS Code + Google Colab Extension

One-time setup at the start of the course:

1. Install **VS Code** from https://code.visualstudio.com
2. Install these extensions (`Cmd+Shift+X` / `Ctrl+Shift+X`):
   - **Jupyter** (Microsoft)
   - **Google Colab** (Google)
   - **GitHub Copilot** (GitHub) — free with GitHub Education
   - **Claude for VS Code** (Anthropic)
3. Open any `.ipynb` from this repo in VS Code.
4. Click **Select Kernel** (top right) → **Colab** → sign in with Google → select **T4 GPU**.
5. Run cells normally — execution is on Colab's GPU, output streams back into VS Code.

### Method 2 (Fallback): Browser Upload to Colab

For a quick run without VS Code setup:

1. Go to https://colab.research.google.com → **File → Upload notebook**
2. **Runtime → Change runtime type → T4 GPU → Save**
3. **Runtime → Run all**

### Method 3 (Local GPU Only): Colab UI on Local Hardware

Only for students with a local GPU who prefer the Colab browser interface:

1. `pip install jupyter_http_over_ws && jupyter serverextension enable --py jupyter_http_over_ws`
2. `jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' --port=8888 --NotebookApp.port_retries=0`
3. Copy the `http://localhost:8888/?token=...` URL.
4. In Colab browser: **Connect dropdown → Connect to a local runtime** → paste URL → Connect.

### Notebook GPU Conventions

- New notebooks must include a device-detection cell immediately after imports:
  ```python
  import torch
  device = "cuda" if torch.cuda.is_available() else "cpu"
  print(f"Using device: {device}")
  ```
- Always use `.to(device)` — never hardcode `"cuda"` or `"cpu"`.
- This ensures notebooks run on Colab, local GPU, and CPU-only machines without modification.

## Explanations and Framing

- When explaining concepts, frame them within the course part they belong to.
- Use *Hands-On Generative AI* framing for implementation questions.
- Use *Probabilistic Machine Learning* framing for theory and math questions.
