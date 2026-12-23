---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---
A short selection. Code and the full list are on [GitHub](https://github.com/mntalha).

**Physical AI and on-device ML**
* [edge-vlm-robot](https://github.com/mntalha/edge-vlm-robot) — a small vision-language model for a fetch robot, designed for NVIDIA Jetson. A 2.35M-parameter VLM built from scratch (ViT encoder, pixel-shuffle projector, Llama-style decoder with RoPE, GQA, SwiGLU and a KV cache) is the robot's skill planner (navigate, pick, hand over), trained by behaviour cloning from a privileged expert with DART noise; a LoRA path fine-tunes SmolVLM-256M. Deployment path: INT8/INT4 weight-only quantization and ONNX export checked against ONNX Runtime in CI, plus TensorRT engine-build and runtime scripts and memory/latency budgets from Orin Nano to Thor (on-device run in progress). *In progress:* SmolVLA on LIBERO with LeRobot, RL post-training of the planner (PPO/GRPO), and a ROS 2 node driving Nav2 with SLAM in Gazebo.
* softwire (private, available on request) — a reconfigurable AI inference chip: architecture specification plus an analytical performance, energy and cost simulator calibrated against published GPU and dataflow-chip measurements.

**AI agents**
* [Sidelight](https://github.com/mntalha/Sidelight) — a desktop AI agent for Windows that sees your screen, points at the right control and carries out tasks step by step, asking before risky actions.
* [StudyMap](https://github.com/mntalha/StudyMap) — a desktop study board for ML models: blocks with live tensor-shape checks, nested notes with math, photos and HTML figures, and an AI assistant (GitHub Copilot SDK) that edits the board through its own tools, with undo.

**Models from scratch**
* [Transformer, step by step](https://mntalha.github.io/transformer-step-by-step/transformer_steps.html) and [Vision Transformer, step by step](https://mntalha.github.io/vision-transformer-step-by-step/vit_steps.html) — a GPT-style transformer and a ViT built from scratch in NumPy, with interactive forward, backward and KV-cache walkthroughs.

**AI for materials science**
* [LLM_Atom_Gen](https://github.com/mntalha/LLM_Atom_Gen) — open LLMs fine-tuned with 4-bit QLoRA to write crystal structures; ~100,000 candidates narrowed to 6 new semiconductors validated by DFT.
* [SemiconCLIP](https://github.com/mntalha/SemiconCLIP) — a CLIP-style model aligning simulated STEM images of crystals with formula and band-gap text.
* [Atom_Generation](https://github.com/mntalha/Atom_Generation) — CDVAE crystal generation with a plain-PyTorch data pipeline.

**Earlier work**
* [CXR_Detecter](https://github.com/mntalha/CXR_Detecter) — MS thesis: divergence-based CNN for chest X-ray classification.
* [Efficient-Weight-Initializer](https://github.com/mntalha/Efficient-Weight-Initializer) — data-aware weight initialization (Sup-Walsh).