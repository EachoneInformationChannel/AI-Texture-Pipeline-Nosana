<img width="1349" height="819" alt="IMG_20261123_031326" src="https://github.com/user-attachments/assets/20627154-5c8a-49d4-8f5a-6e565e883158" />
<img width="1349" height="1124" alt="IMG_20261123_031414" src="https://github.com/user-attachments/assets/25324d46-ef6d-493c-9a81-0c487dfbc7f1" />

 AI-Texture-Pipeline-Nosana<img width="1366" height="643" alt="Screenshot 2026-12-02 at 00-59-03 Unsaved Workflow - ComfyUI" src="https://github.com/user-attachments/assets/682904b4-6e5e-48ba-9e98-639b714c2cf6" />
<img width="1366" height="643" alt="Screenshot 2026-12-02 at 00-58-47 Unsaved Workflow - ComfyUI" src="https://github.com/user-attachments/assets/428d5569-6913-4cf8-b165-c99773ba5e45" />

Eachone Information Channel optimized 3D game pipelines by running AI texture generation on Nosana's GPU network and storing assets on Arweave. Cut cloud compute costs by 70% with fast procedural rendering and immutable asset storage for modern game studios
 Decentralized AI Texture Pipeline for 3D Games

An end-to-end decentralized solution for generating 4K PBR textures using Nosana GPUs and storing them permanently on Arweave via Irys. Built for high-speed game environments like *Neon Rush 3D Endless Speed Challenge*.

---

 📊 Performance & Cost Benchmarks

| Metric | Traditional Cloud (AWS/GCP) | Nosana + Arweave Pipeline |
| :--- | :--- | :--- |
| Render Time (4K PBR) | ~45.0 seconds | 4.2 seconds |
| Inference Cost | ~$0.003 / render | ~$0.0009 / render (~70% savings) |
| Asset Storage | Monthly S3 Storage Fees | Pay-once, Permanent Storage |

---
⚡ **Nosana Execution Proof**
---

## 🚀 Decentralized Compute Setup (Nosana)

Our AI Texture Pipeline is deployed on **Nosana Decentralized GPU Infrastructure** using an **NVIDIA GeForce RTX 3060 / 3060 Ti GPU**.

- **Deployment Name:** `neon-rush-3d-endless-speed-challenge-texture-pipeline`
- **Deployment Strategy:** Simple (1 Hour Timeout)
- **Container Environment:** ComfyUI (`SD15-comfy` / `v1-5-pruned-emaonly.safetensors`)
- **Active Deployment Link:** https://deploy.nosana.com/deployments/2tsRNfgVzByCfUgghmdiarK8sNmbXmjn51z3emtCVc1F

### 📸 Active Deployment Proof


---

Executing GPU container via `nosana-cli deployment create`

- **Execution Status:** ACTIVE
- **Container:** ComfyUI (`SD15-comfy` / `v1-5-pruned-emaonly.safetensors`)
- **Result:** Generated Diffuse, Normal, & Roughness Maps
- **Storage:** Uploaded to Arweave via Irys

📖 **Complete Case Study**
Read our full architecture details on HackerNoon:
[https://hackernoon.com/how-we-built-an-ai-texture-pipeline-for-3d-games-with-nosana-and-arweave?hl=ur-IN](https://hackernoon.com/how-we-built-an-ai-texture-pipeline-for-3d-games-with-nosana-and-arweave?hl=ur-IN)

---
<img width="720" height="1600" alt="2093" src="https://github.com/user-attachments/assets/57cc5745-4e3b-4965-ac5e-a92c8817d96c" />
<img width="720" height="1600" alt="2083" src="https://github.com/user-attachments/assets/52b072e5-8fa0-4e0d-830e-eb813013b0a1" />
<img width="720" height="1600" alt="2094" src="https://github.com/user-attachments/assets/65550d3c-68d7-4b7c-8082-749bf9ca6b03" />

# AI Texture Pipeline for 3D Games (Nosana x Arweave)

> 🎙️ **OFFICIALLY FEATURED ON HACKERNOON TECH BRIEF PODCAST!**  
> Our architecture breakdown was featured as a full audio episode:  
> 👉 **[Listen to the Podcast Episode on Transistor.fm](https://share.transistor.fm/s/dd14ad80)**

---

### 🎬 Quick Video Demo
[![Watch Short Demo Video](https://img.shields.io/badge/🎬%20Watch%20Demo-YouTube%20Shorts-red?style=for-the-badge&logo=youtube)](https://youtube.com/shorts/KStdEWLIcEg?si=jh65nk3BOSdaOlyi)

> 📌 **Quick Demo:** Watch the short preview of the pipeline in action above!

---

### 📖 Full Case Study & Documentation
- **HackerNoon Article:** [How We Built an AI Texture Pipeline for 3D Games With Nosana and Arweave](https://hackernoon.com/how-we-built-an-ai-texture-pipeline-for-3d-games-with-nosana-and-arweave?hl=ur-IN)
- **Audio Podcast:** [Listen on Transistor.fm](https://share.transistor.fm/s/dd14ad80)

---

### ⚡ Nosana Execution Proof
**Active Deployment Link:** https://deploy.nosana.com/deployments/2tsRNfgVzByCfUgghmdiarK8sNmbXmjn51z3emtCVc1F

Executing GPU container via `nosana-cli deployment create`:

- **Execution Status:** ACTIVE
- **Container:** ComfyUI (`SD15-comfy` / `v1-5-pruned-emaonly.safetensors`)
- **Result:** Generated Diffuse, Normal, & Roughness Maps (4K PBR)
- **Storage:** Uploaded to Arweave via Irys

---

### 🔄 Pipeline Architecture

- **[Unity / 3D Asset]**
  - ⬇️
- **[Nosana GPU Node (RTX 3060 / RTX 3060 Ti)]** ──> *(Renders 4K PBR Maps)*
  - ⬇️
- **[Arweave Storage via Irys]** ──> *(Permanent Decentralized Storage)*

---

### 📊 Performance & Cost Comparison

| Metric | Traditional Cloud (AWS/GCP) | Our Decentralized Stack (Nosana + Arweave) |
| :--- | :--- | :--- |
| **GPU Rendering Cost** | ~$1.20 / hour | **~$0.32 / hour (70%+ Savings)** |
| **Storage Model** | Monthly Rent | **Pay-Once, Store Forever** |
| **Pipeline** | Manual Export | **Automated Web3 Native** |
### 💡 Why Nosana? (ROI & Key Advantages)

- **70%+ Cost Savings:** Reduced GPU rendering costs from ~$1.20/hour (AWS/GCP) to **$0.32/hour**.
- **Instant GPU Availability:** Instant access to NVIDIA GeForce RTX 3060 / RTX 3060 Ti nodes for ComfyUI texture generation.
- **Web3 Native Integration:** Direct, seamless asset pipeline with Arweave (via Irys) for permanent decentralized storage.

## ⚡ Quick Start & Reproduction

#### Option 1: Run via Nosana Deployment (Recommended)
1. Deploy the GPU container on Nosana using our official Docker image:
   ```bash
   nosana-cli deployment create --container nosana/runner-pbr-texture-gen:latest

   git clone [https://github.com/EachoneInformationChannel/AI-Texture-Pipeline-Nosana.git](https://github.com/EachoneInformationChannel/AI-Texture-Pipeline-Nosana.git)
cd AI-Texture-Pipeline-Nosana

---

## 🎨 Generated Asset Output Sample

Our pipeline generates high-fidelity PBR (Physically Based Rendering) texture maps on Nosana GPU nodes and archives them permanently to Arweave:

- **Diffuse (Base Color):** Procedurally synthesized 4K textures tailored for 3D game assets.
- **Normal Map:** Precision depth and surface detail mapping for real-time lighting engines (Unity/Unreal).
- **Roughness Map:** Optimized light reflection channels for realistic physical materials.

> 💡 **Storage Architecture:** All generated texture outputs are instantly pinned onto **Arweave** to ensure zero data loss and permanent decentralized availability.

---

## 📊 Business ROI & Key Metrics

- **Cost Efficiency:** Over **70% GPU cost reduction** ($0.32/hr on Nosana vs ~$1.20/hr on traditional cloud like AWS/GCP).
- **Instant Scaling:** Zero cold-start latency with direct ComfyUI execution on NVIDIA GeForce RTX 3060 / RTX 3060 Ti instances.
- **Web3 Native:** Fully automated pipeline connecting Decentralized Compute (Nosana) with Decentralized Storage (Arweave).

---
## 📊 Benchmarks & Hackathon Submission

- **HackerNoon Official Report:** [AI-Texture-Pipeline Scores 60.95 With an Open-Source Web3 Pipeline for 4K Game Textures](https://hackernoon.com/ai-texture-pipeline-scores-6095-with-an-open-source-web3-pipeline-for-4k-game-textures)
- **Proof of Usefulness Utility Score:** +60.95
- **Primary Stack:** Nosana GPU Compute Node Execution + Arweave Permanent Decentralized Storage
- **Target Optimization:** 4K PBR Texture Generation with ~70% Cost Efficiency over standard cloud infrastructure.

## 🚀 Round 2 Live Nosana Deployment Proof

This project has been successfully deployed and verified on the decentralized **Nosana GPU Network** using a live ComfyUI inference pipeline.

- **Nosana Job ID:** `5L2FKP8LWAJbQWEMk5HFT5XqR7yAUnQP7EiwjaQE2frU`
- **Deployment Reference:** `EDmLSUFM...L7HbeK`
- **Compute Node:** NVIDIA GeForce RTX 3060 / 3060 Ti
- **Execution Framework:** ComfyUI (`SD15-comfy` container on Nosana)
- **Blockchain Verification:** Confirmed on Solana (Solscan)

## 📜 License & Open Source

This project is open-source and available under the **MIT License**.

Designed & Developed for the **HackerNoon Proof of Usefulness Hackathon**.
