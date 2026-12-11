<div align="center">

# Hi, I'm Adeeb Ali 👋

### FPGA & AI Hardware Engineer · Edge AI · Neural Network Quantization · Hardware–Software Co-Design

**I take neural networks that normally need a big GPU and make them run on small, low-power FPGA chips,<br/>
with the same answer as the software, bit for bit.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/adeebali521)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?logo=gmail&logoColor=white)](mailto:aliadee2003@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?logo=github&logoColor=white)](https://github.com/Adeeb-ali)
![Profile views](https://komarev.com/ghpvc/?username=Adeeb-ali&color=blue&style=flat)

</div>

---

## 🧭 What I do, in one picture

```mermaid
flowchart LR
    A["🧠 Trained model<br/>FP32, PyTorch"] --> B["🔢 Quantize<br/>FP32 → INT8 / 4 / 2<br/>PTQ + QAT"]
    B --> C["🧮 Golden model<br/>integer-only<br/>Python + C"]
    C --> D["⚙️ Accelerator<br/>C++ → Vitis HLS<br/>→ RTL IP"]
    D --> E["🔌 System<br/>Vivado: Zynq ARM<br/>+ AXI + IP"]
    E --> F["✅ On the board<br/>PYNQ, measured<br/>bit-exact vs golden"]
```

**In plain words:**
1. **Quantize.** A neural network normally uses 32-bit decimal numbers. I convert it to small integers (8, 4 or even 2 bits), so it needs up to 12x less memory and only cheap integer hardware.
2. **Golden model.** I write an integer-only software version of the network that computes exactly what the chip will compute. It is the reference.
3. **Accelerator.** I design the hardware in C++ with Vitis HLS: parallel multipliers, on-chip memory and streaming from DDR.
4. **System.** In Vivado I connect the accelerator to the ARM processor inside the Zynq chip.
5. **Proof.** On the real board, every output is compared with the golden model. My designs match it **bit for bit**, so the FPGA accuracy *is* the model accuracy.

---

## 🔬 Current Work

### Research Intern, Yuan Ze University 🇹🇼 · `2026 – Present`
Research on **AI acceleration, FPGA computing and hardware–software co-design**: efficient architectures for neural network inference, memory efficiency and parallel processing on FPGAs.

---

## 🚀 Featured Projects

> Every number below was **measured on real hardware** and is backed by logs and reports in each repo.

### 🤖 [TinyChat-Z2](https://github.com/Adeeb-ali/LLm_on_fpga): a language model (LLM) chatbot on a $100-class FPGA

**In one line:** a real chatbot, SmolLM2-135M, answering live on a tiny PYNQ-Z2 board, with the whole token computation in my own hardware. ▶️ [Demo video](https://youtube.com/shorts/73FlTFSkn0U)

| | |
|---|---|
| Model | SmolLM2-135M-Instruct, **all-INT8** (W8A8 + INT8 KV cache), WikiText-2 perplexity only **+0.26 %** vs FP32 |
| Hardware | the full token step in custom HLS hardware (`tinychat_core`) at **142.86 MHz** |
| Speed | **12.5 tokens/s** (ARM CPU alone: 1.4 tok/s, so **~9x faster**) |
| Correctness | **bit-exact** on the board; KV cache identical over 200 positions in all 30 layers |
| Resources | 35.8k LUT (67 %), 202 DSP (92 %), 75.5 BRAM36 · 3.18 W |

`PyTorch` `INT8 quantization` `Vitis HLS` `Vivado` `PYNQ-Z2` `KV cache` `GEMV engine` `LLM inference`

---

### ⚡ [BitWidth CNN Accelerator](https://github.com/Adeeb-ali/-BitWidth_CNN_Accelerator): mixed 2/4/8-bit ResNet-18 on FPGA

**In one line:** each layer of ResNet-18 gets only as many bits as it really needs (2, 4 or 8), which makes the network 11.8x smaller. It runs on a custom accelerator with almost no accuracy loss.

| | |
|---|---|
| Accuracy on FPGA | **93.89 %** on CIFAR-10 (FP32: 94.98 %, only 1.09 pp lost) |
| Correctness | **bit-exact on all 10,000 test images** (100,000 / 100,000 outputs) |
| Compression | weights **42.6 MB → 3.6 MB (11.8x)** via per-layer mixed precision + QAT (LSQ + distillation) |
| Speed | **62.8 FPS** (15.9 ms / image) at 100 MHz on a Zynq-7020 |
| Architecture | two parallel engines: **E4** (4b×4b LUT multipliers, 8-bit layers as 4 nibble passes) + **E8** (2 MACs packed per DSP48) |
| Resources | LUT 78 %, BRAM 76 %, DSP 85 % · timing met · 2.03 W |

`PyTorch` `PTQ` `QAT` `mixed precision` `Vitis HLS` `Vivado` `AXI` `PYNQ-Z2` `Docker`

---

### 🛠️ [Fulcrum](https://github.com/Adeeb-ali/fulcrum-rtl): multi-engine accelerator · [AI Cleaner + Night Vision apps](https://github.com/Adeeb-ali/FULCRUM)

**In one line:** one FPGA chip with five of my own compute engines. Apps built on it clean noisy photos, videos and voice recordings, and let the board "see in the dark" and describe what it sees.

| Engine | What it computes |
|---|---|
| **TME** | INT8 / INT4 matrix multiply (8×8 array) for neural network layers |
| **BFU** | FFT/IFFT 4–512 points, post-quantum crypto NTT (ML-KEM, ML-DSA) |
| **SFU** | exp, log, 1/x, 1/√x, sin, cos, sigmoid, tanh, GELU in Q16.16 |
| **TMU** | packed INT4/8/16 dot products, requantize, modular & complex multiply |
| **Keccak** | SHA3-256/512, SHAKE128/256, one round per cycle |

- **Full system:** 44.4k LUT (83.5 %), 100 MHz, all timing met. Every job is checked **bit for bit** against a software reference.
- **Night Vision pipeline on the board:** dark photo → brighten (Zero-DCE++) → clean → detect objects (YOLOX-nano) → **swap the FPGA design to TinyChat-Z2 in < 0.5 s** → the LLM describes the scene → the PC speaks it.
- **Brightening helps detection in the dark:** on the ExDark dataset, mAP@0.5 rises from **39.3 → 43.1**.
- **Photo denoising on the FPGA:** **22.2 dB → 31.5 dB** PSNR.

`Vitis HLS` `Vivado` `INT8 CNN` `FFT` `post-quantum crypto` `SHA-3` `YOLOX` `Zero-DCE++` `PYNQ`

---

### 🌅 [FPGA-Accelerated Image Enhancement](https://github.com/Adeeb-ali/FPGA-Accelerated-Image-Enhancement-using-Quantization-Aware-Residual-CNN): QAT Residual CNN on ZCU104

**In one line:** a small residual CNN that fixes dark, noisy and blurry images, deployed on a Xilinx ZCU104 with **8–10x faster inference**.

- End-to-end flow: **NAS → QAT → INT8 → Vitis AI 3.0 → DPUCZDX8G**.
- **+9.71 dB PSNR, 0.90 SSIM** on the FPGA, compared with +10.94 dB in software.
- Automated PSNR, SSIM, latency and throughput benchmarking, with a Python + C++ deployment pipeline.

`PyTorch` `Vitis AI` `DPU` `ZCU104` `NAS` `QAT` `INT8` `C++` `Docker`

---

### 🌑 [EnhancementNet](https://github.com/Adeeb-ali/Low-Light-Image-Enhancement-for-SLAM_and-FPGA): low-light enhancement for Visual SLAM · [SLAM evaluation](https://github.com/Adeeb-ali/low-light-enhancement-for-visual-slam)

**In one line:** in the dark, robots lose track of where they are. This network brightens the camera images so **ORB-SLAM3** can keep tracking.

- **54.6x** brightness improvement, **21.5x** more ORB features, **19.2x** better feature matching.
- RRDB blocks and multi-scale feature fusion, plus a hardware-aware **NAS** for embedded targets.
- Recovers SLAM tracking where it failed completely: point clouds, keyframe graphs and trajectories. Runs in Docker.

`PyTorch` `OpenCV` `ORB-SLAM3` `NAS` `Computer Vision` `Docker`

---

### 🧩 More hardware & low-level work

| Project | What it is |
|---|---|
| 🎯 [KNN on FPGA](https://github.com/Adeeb-ali/KNN_Algo_on_FPGA) | K-Nearest-Neighbors classifier in Vitis HLS on Zynq-7000: **158 cycles = 1.58 µs** per classification at 100 MHz, 90 % on Iris |
| 🔲 [Canny Edge Detector in C++](https://github.com/Adeeb-ali/edge-detector-cpp) | Full Canny pipeline from scratch with **no OpenCV**: Gaussian blur, Scharr gradient, non-max suppression, BFS/DFS hysteresis, profiling, Docker |
| 🖥️ [Nand to Tetris](https://github.com/Adeeb-ali/nand2_tetris) | A whole computer built from NAND gates up: logic, ALU, CPU, memory |

---

## 💼 Experience

| Role | Where | When |
|---|---|---|
| **Research Intern**: AI acceleration, FPGA computing, HW/SW co-design | Yuan Ze University, Taiwan 🇹🇼 | 2026 – Present |
| **RF Engineer Intern**: antenna radiation patterns, multi-configuration RF measurements, signal analysis for satellite communication | Orbital Link India, Aligarh 🇮🇳 | 2024 – Present |

---

## 🛠️ Technical Skills

**🔌 FPGA & Hardware Acceleration**<br/>
![Vitis HLS](https://img.shields.io/badge/Vitis_HLS-ED1C24?style=flat&logo=amd&logoColor=white)
![Vivado](https://img.shields.io/badge/Vivado-ED1C24?style=flat&logo=amd&logoColor=white)
![Vitis AI](https://img.shields.io/badge/Vitis_AI-ED1C24?style=flat&logo=amd&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-555555?style=flat)
![VHDL](https://img.shields.io/badge/VHDL-555555?style=flat)
![PYNQ](https://img.shields.io/badge/PYNQ--Z2-F58220?style=flat)
![ZCU104](https://img.shields.io/badge/ZCU104-F58220?style=flat)
![AXI](https://img.shields.io/badge/AXI4_/_AXI--Lite-555555?style=flat)

`HLS dataflow & pipelining` `DSP48 packing` `AXI interfaces` `Zynq PS–PL co-design` `fixed-point arithmetic` `timing closure` `bit-exact verification`

**🧠 AI / Machine Learning**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)

`PTQ / QAT` `INT8 / INT4 / INT2 / mixed precision` `LSQ` `knowledge distillation` `NAS` `CNNs` `LLM inference` `Visual SLAM (ORB-SLAM3)` `object detection` `image enhancement`

**💻 Languages**<br/>
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-555555?style=flat)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)

**🧰 Tools & Development**<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)

---

## 🎯 Research Interests

- **FPGA-based AI accelerator architecture**: compute engines, dataflow, on-chip memory
- **Neural network quantization**: low-bit and mixed precision, integer-only inference
- **LLMs on the edge**: running language models on low-cost, low-power hardware
- **Hardware–software co-design**: bit-exact golden models, verification and deployment
- **Computer vision for robotics**: low-light perception and visual SLAM

---

## 📊 GitHub Statistics

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api?username=Adeeb-ali&theme=dark&hide_border=true&include_all_commits=false&count_private=false" height="165" />
  <img src="https://streak-stats.demolab.com/?user=Adeeb-ali&theme=dark&hide_border=true" height="165" />
</p>

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=Adeeb-ali&theme=dark&hide_border=true&layout=compact" />
</p>

<div align="center">

**"If it isn't bit-exact on the board, it isn't done."** ⚡

</div>
