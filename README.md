# Private & Distributed AI Homelab: Linux Multi-Node Cluster

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Fedora Workstation](https://img.shields.io/badge/OS-Fedora%2045%20(Wayland)-51a2da?logo=fedora)](https://fedoraproject.org/)
[![llama.cpp](https://img.shields.io/badge/AI%20Inference-llama.cpp%20Cluster-0B132B)](https://github.com/ggml-org/llama.cpp)
[![PipeWire & Snapcast](https://img.shields.io/badge/Audio-PipeWire%20%7C%20Snapcast-blue)](https://pipewire.org/)
[![Deskflow](https://img.shields.io/badge/KVM-Deskflow%20(libei)-green)](https://github.com/deskflow/deskflow)

High-performance distributed Homelab architecture running **On-Premise Private AI (`llama.cpp`)**, peripheral orchestration on **native Wayland (GNOME)**, encrypted LAN clipboard sync between nodes, and a sample-synchronized multi-room PCM audio cluster.

---

## 🏗️ Hardware Topology & Cluster Roles

```mermaid
graph TD
    subgraph LAN["Gigabit Static LAN (192.168.15.0/24)"]
        direction TB

        subgraph PC["🖥️ Node 1 — Master Workstation"]
            CPU1["AMD 12 Threads | 16 GB DDR4"]
            GPU1["AMD Radeon RX 7600 (8 GB VRAM)"]
            LlamaPC["llama.cpp Router (:8081 — qwen3.6-35b-a3b | nemotron-3.5)"]
            HybridGW["Hybrid FastAPI Gateway (:8085)"]
            DeskMaster["Deskflow Server (Port 4242)"]
            SnapServer["Snapcast Server (Ports 1704, 1705, 4953)"]
            Monitors["Display 1: BenQ 24' (DP) | Display 2: AOC 23' (HDMI)"]
        end

        subgraph Notebook["💻 Node 2 — Edge / Satellite Node"]
            CPU2["Intel 8 Threads | 20 GB DDR4"]
            GPU2["NVIDIA GeForce MX150 (2 GB VRAM)"]
            LlamaNB["llama.cpp Satellite (bge-m3 Embeddings :8081 + Reranker :8082)"]
            DeskClient["Deskflow Client (libei / libportal)"]
            SnapClientNB["Snapcast Client (Left Audio Channel)"]
            ScreenNB["Built-in 15.6' Display (Left Lateral Screen)"]
        end

        %% Logical connections
        LlamaPC <-->|Local Inference| HybridGW
        LlamaNB <-->|2-Stage RAG Embeddings & Rerank| HybridGW
        DeskMaster <-->|libei TCP 4242| DeskClient
        SnapServer <-->|Low Latency PCM Stream| SnapClientNB
        PC <-->|SSH + GTK3 owner-change| Notebook
    end
```

---

## ⚡ Key Components & Technical Highlights

### 1. Distributed Private AI Inference & 2-Stage Local RAG (`llama.cpp` + FastAPI Gateway)
- **Node 1 (Master Workstation — RX 7600 8GB):** Runs native `llama.cpp` (`:8081`) with hybrid VRAM/MoE offloading for code generation (`qwen3.6-35b-a3b`), fast tool-use (`nemotron-3.5-bolt-e4b`), and text synthesis (`gemma-4-e4b`).
- **Node 2 (Satellite Notebook — MX150 2GB):** Offloads the primary GPU by running dedicated 2-stage RAG services: embeddings (`bge-m3` on `:8081`) and reranking (`bge-reranker-v2-m3` on `:8082`).
- **Hybrid FastAPI Gateway (`:8085`):** Centralizes local-first routing, RAG queries, and token telemetry without cloud lock-in.

### 2. Frictionless Wayland KVM Sharing (`Deskflow` + `Atspi`)
- Under pure Wayland on GNOME, security isolation requires manual confirmation of the `RemoteDesktop/InputCapture` portal.
- A custom Python daemon ([`scripts/auto-accept-input-capture.py`](scripts/auto-accept-input-capture.py)) using native `Atspi 2.0` accessibility authorizes the session in `<0.5s` at boot, making mouse movement across screens seamless.

### 3. Encrypted LAN Clipboard Sync (`lan-clip-sync`)
- Bypasses Mutter isolation via a Python daemon ([`scripts/lan-clip-sync.py`](scripts/lan-clip-sync.py)):
  - Direct XWayland connection with dynamic `.mutter-Xwaylandauth.*` cookie extraction.
  - SHA-256 hash validation to prevent echo loops.
  - Encrypted SSH tunnel supporting UTF-8 text and PNG screenshots up to 50 MB.

### 4. Synchronized Multi-Room Audio Cluster (`PipeWire` + `Snapcast`)
- Lossless PCM `48000Hz:16bit:2ch` pipeline.
- Per-channel DSP equalization via PipeWire Filter-Chain (Center on PC speakers, Right on AOC monitor, Left on Notebook).
- Fine-tuned buffer (280 ms) eliminating TCP streaming jitter between machines.

---

## 📁 Repository Structure

```plaintext
homelab-ai-cluster/
├── config/
│   ├── deskflow-server.conf          # KVM topology and emergency shortcuts
│   └── snapserver.conf               # Audio sources, meta sinks, and buffer config
├── docs/
│   └── Arquitetura_Referencia.md     # Canonical infrastructure reference document
├── scripts/
│   ├── auto-accept-input-capture.py  # Wayland portal auto-authorization daemon
│   └── lan-clip-sync.py              # Bidirectional LAN clipboard sync daemon
├── systemd/                          # User-level systemd service units
│   ├── auto-accept-input-capture.service
│   ├── deskflow.service
│   ├── lan-clip-sync.service
│   ├── snapcast-volume-sync.service
│   ├── snapclient-pc-box.service
│   ├── snapclient-pc-monitor.service
│   └── snapserver.service
├── LICENSE                           # MIT License
└── README.md                         # Technical documentation and case study guide
```

---

## 🚀 How to Replicate in Your Environment

### 1. Clone and Install User Systemd Services
```bash
git clone https://github.com/marcos-data-engineer/homelab-ai-cluster.git
cd homelab-ai-cluster

# Copy scripts and user-level systemd units
mkdir -p ~/.config/systemd/user ~/.local/bin ~/.config/Deskflow ~/.config/snapcast
cp scripts/*.py ~/.local/bin/
chmod +x ~/.local/bin/*.py
cp systemd/*.service ~/.config/systemd/user/

# Reload user daemon
systemctl --user daemon-reload
```

### 2. Verify Local `llama.cpp` & Gateway Endpoints
```bash
curl -s http://127.0.0.1:8081/health
curl -s http://127.0.0.1:8085/health
```

---

## 👤 Author

**Marcos Vasconcellos de Andrade**  
*Data Engineer & Applied AI Architect | Private LLMs (`llama.cpp`), B2B Automation & Enterprise Linux*
- **GitHub:** [@marcos-data-engineer](https://github.com/marcos-data-engineer)
- **LinkedIn:** [Marcos Vasconcellos de Andrade](https://www.linkedin.com/in/marcos-data-engineer)
- **Technical Blog:** [Data Architecture & AI Insights](https://marcos-data-engineer.github.io/blog/)

---
*Distributed under the MIT License.*
