---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---
*Machine learning engineer with 6+ years of industry experience, plus 2 years of graduate ML research.*

***Experience***
------
* **Software Engineer (AI/ML), Microsoft — Specialized Cloud, Cloud + AI**, Vancouver, BC · Jun 2025 – present
  * Key contributor to the Model Context Protocol (MCP) server behind [Microsoft Planetary Computer Pro MCP Tools](https://marketplace.visualstudio.com/items?itemName=ms-planetarycomputer.mpc-pro-mcp-tools) (VS Code Marketplace, May 2026): 35+ tools that let GitHub Copilot agents search, ingest, monitor and render petabyte-scale geospatial (STAC) data with no engineer in the loop.
  * Designed the typed tool registry (JSON schemas and tool descriptions) so new tools ship without changing agent orchestration, and made multi-step workflows safe to run unattended: guardrails on agent actions, scoped short-lived credentials, async job tracking, idempotent handlers, retries and audit logs.
  * Set up a reproducible evaluation harness that benchmarks in-house vision models against published baselines for release validation, and Azure data pipelines that ingest, curate and version multispectral satellite imagery for training.
* **Software Engineer (AI/ML), Microsoft — Mixed Reality**, Mountain View, CA · Jan – Jun 2025
  * Developed thermal and low-light image enhancement and super-resolution models for AR/VR devices, from architecture and training to on-device inference, working with silicon, product and research teams to quantize and optimize them for the Snapdragon X Elite NPU within memory, thermal and power limits.
* **Graduate Research Intern, Microsoft — Mixed Reality**, Mountain View, CA · Jun – Oct 2024
  * Prototyped low-light and thermal super-resolution models for AR/VR hardware; co-authored a SPIE 2025 paper.
* **Graduate Researcher, AI & Machine Learning, Northwestern University**, Evanston, IL · Sep 2022 – Dec 2024 · Walter P. Murphy and PSED Fellowships
  * Fine-tuned four open LLMs (including TinyLlama and Mistral-7B) with 4-bit QLoRA on three DFT datasets (12 models); the best model generated ~100,000 candidate crystals, which a GNN (ALIGNN) and DFT narrowed to 6 new semiconductors near the convex hull (first author, Digital Discovery 2026).
  * Built deep-learning surrogates for physics simulations; co-developed a crystal-plasticity finite-element surrogate that runs 29.3× faster without losing accuracy (Scripta Materialia 2025).
  * Built a conditional generative model (mixture-density-network-backed quantized autoencoder) that generates microstructure images from target optical properties for inverse design (first author, ICMLA 2024).
  * Co-developed sim-to-real models: neural networks trained on physics simulations of 5,148 crystal phases, then adapted to real microscope data with unsupervised domain adaptation, reaching >90% accuracy on both (J. Phys. Chem. C 2026).
  * Co-developed multimodal models: an LLM + GNN hybrid for property prediction (Digital Discovery 2025), VLMs that infer atomic structure from microscopy images (ICMLA 2026), and a CLIP-style image-text model.
* **Embedded Software Engineer, SVS Satellite Systems**, Istanbul, Turkey · 2020 – 2022
  * Led architecture and integration of a Low-Earth-Orbit satellite tracker that points antennas using TLE orbital data.
  * Wrote C/C++ and Python antenna-control software for mobile broadcast vehicles, including low-level drivers for sensors and stepper motors over I2C, CAN, SPI, RS-232/485 and TCP/UDP on i.MX6, LPC3250 and STM32 boards.
  * Built hard-real-time RTOS firmware for a national primary surveillance radar (State Airports Authority of Turkey) that relays antenna data to the signal-processing unit and answers control commands with near-zero delay.
* **R&D Software Engineer, Mepsan Petroleum**, Konya, Turkey · 2018 – 2020
  * Built C++/Qt5 point-of-sale software on embedded Linux for fuel pumps, and designed the firmware and PCB for an RS-485 automatic tank-transfer controller.

***Skills***
------
* **On-device & inference:** INT8/INT4 quantization, ONNX Runtime, TensorRT, Qualcomm Snapdragon X Elite NPU (production models), NVIDIA Jetson Orin/Thor (design target: TensorRT build scripts, memory/latency budgets), KV caching, latency and memory profiling, CUDA and GPU programming
* **Robotics & embedded:** real-time control, RTOS, embedded Linux, drivers (I2C, CAN, SPI, RS-232/485), sensors and stepper motors, PCB design
* **ML & models:** PyTorch, TensorFlow, Hugging Face (Transformers, PEFT, TRL), LoRA/QLoRA fine-tuning of open foundation models (Mistral, Llama, SmolVLM), vision-language models, Vision Transformers, imitation learning, generative models, graph neural networks, computer vision and perception
* **Agents & evaluation:** Model Context Protocol (MCP), tool calling, context engineering (typed JSON schemas, tool descriptions), multi-step agent workflows, evaluation harnesses, benchmarks
* **Currently building:** vision-language-action (VLA) manipulation policies with LeRobot (SmolVLA, diffusion policy) on LIBERO/MuJoCo, RL post-training (PPO, GRPO), ROS 2 Nav2/SLAM in Gazebo, JAX/Flax, PyTorch FSDP (multi-GPU)
* **Languages & tools:** Python, C/C++, Java, Docker, GitHub Actions, Weights & Biases, AI coding agents (GitHub Copilot)

***Education***
------
* **M.S. Computer Science (AI & ML track)**, Northwestern University, Evanston, IL · May 2024 · GPA 4.00/4.00
  * Coursework: ML & AI for Robotics, Deep Learning, CUDA, Statistical Language Modeling. C/C++ teaching assistant (100+ students).
* **M.S. Electronics Engineering**, Istanbul Technical University · Jun 2022 · GPA 3.69/4.00 · thesis: divergence-based CNNs for chest X-ray classification
* **B.S. Electrical & Electronics Engineering**, Selcuk University · Jun 2018 · 1st place, Line Follower Robot Competition (2016)

Publications and projects are on their own pages: [Publications](/publications/) · [Projects](/projects/).