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

## GPU Access and Recommended Student Setup

Many course notebooks require a GPU (diffusion models, large transformers, VLAs). When a student needs GPU access, use the following tiered guidance.

### Why VS Code is the Recommended Setup

Students should install **Visual Studio Code** as their primary IDE for this course. Here is why:

- **AI coding assistants**: VS Code gives access to both **GitHub Copilot** and **Claude Code** (via the Claude extension) directly inside their editor — autocomplete, inline explanations, and chat over their actual notebook files.
- **Colab GPU backend**: The official **Google Colab extension for VS Code** lets students run their local `.ipynb` files on Colab's free cloud GPUs (T4) without leaving VS Code or uploading files manually.
- **One environment for everything**: They write, debug, get AI help, and run on GPU — all without switching tools.

### Tiered Guidance by Situation

| Student Situation | Recommended Path |
|-------------------|-----------------|
| Doesn't have VS Code yet | Install VS Code first (see below) — it unlocks everything else |
| Has VS Code | VS Code + Google Colab Extension (primary path) |
| Quick one-off run, no VS Code | Browser upload to colab.research.google.com |
| Has a local GPU and prefers Colab UI | Colab local runtime (see Method 3 below) |
| Needs longer runs or more VRAM than Colab free tier | Kaggle Kernels (free P100), UM HPC, or cloud VM |

### Method 1 (Primary): VS Code + Google Colab Extension

This is the setup every student should complete once at the start of the course.

1. Download and install **Visual Studio Code** from https://code.visualstudio.com
2. Inside VS Code, install these extensions from the Extensions panel (`Cmd+Shift+X` / `Ctrl+Shift+X`):
   - **Jupyter** (Microsoft)
   - **Google Colab** (Google)
   - **GitHub Copilot** (GitHub) — requires a free GitHub Education account or paid plan
   - **Claude for VS Code** (Anthropic) — for Claude Code access
3. Open any `.ipynb` notebook from this repo in VS Code.
4. Click **Select Kernel** (top right of the notebook) → choose **Colab** → sign in with your Google account → select **T4 GPU**.
5. Run cells normally — execution happens on Colab's GPU, results stream back into VS Code.

### Method 2 (Fallback): Browser Upload to Colab

Use this for a quick one-off run without VS Code setup.

1. Go to https://colab.research.google.com
2. **File → Upload notebook** → select the `.ipynb` file
3. **Runtime → Change runtime type → Hardware accelerator → T4 GPU → Save**
4. **Runtime → Run all**

### Method 3 (Local GPU Only): Colab Interface on Local Hardware

Only recommended for students who already have a capable local GPU and prefer the Colab browser UI.

1. Install the WebSocket bridge: `pip install jupyter_http_over_ws && jupyter serverextension enable --py jupyter_http_over_ws`
2. Start Jupyter: `jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' --port=8888 --NotebookApp.port_retries=0`
3. Copy the `http://localhost:8888/?token=...` URL from your terminal.
4. In Colab browser: **Connect dropdown → Connect to a local runtime** → paste the URL → Connect.

### Notebook GPU Conventions

- All notebooks must include a device-detection cell immediately after imports:
  ```python
  import torch
  device = "cuda" if torch.cuda.is_available() else "cpu"
  print(f"Using device: {device}")
  ```
- Always call `.to(device)` on models and tensors — never hardcode `"cuda"` or `"cpu"`.
- This ensures notebooks run correctly on Colab, local GPU, and CPU-only machines without modification.

## Conventions — Always Follow

- All notebooks must run top-to-bottom without manual intervention.
- Import all dependencies in the first cell of every notebook.
- Add a markdown cell before each code block explaining what it demonstrates.
- Never hardcode API keys or tokens; use `os.environ` or `python-dotenv`.
- Use HuggingFace `AutoModel` / `pipeline` as the default for model loading.
- Prefer readable variable names matching course terminology: `noise_schedule`, `latent_vector`, `token_ids`.
- Keep notebook cells short and focused — one concept per cell.
- When generating code or explanations, frame them within the course part the topic belongs to.
