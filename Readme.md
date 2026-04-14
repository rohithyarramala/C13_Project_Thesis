# Project Avatar: A Modular, Tool-Augmented Framework for Real-Time Multi-Modal Conversational Agents

**Project Avatar** is a next-generation conversational AI framework designed to bridge the gap between static LLM responses and immersive, real-time digital human interaction. Unlike monolithic systems that suffer from high latency, Avatar uses a **decoupled, three-layer architecture** and a unique **"Waterfall Delivery Strategy"** to provide near-instantaneous multi-modal feedback.

---

## 🚀 Key Innovations

### 1. Decoupled Multi-Modal Architecture

The system is split into three independent layers managed by an  **Asynchronous Orchestrator** , preventing "head-of-line blocking":

* **Intelligence Layer:** Powered by a locally hosted **Qwen-2.5 LLM** (via Ollama) with native tool-calling capabilities.
* **Acoustic Layer:** Utilizes the **Kokoro-82M ONNX** engine for zero-shot voice cloning with sub-3s inference.
* **Visual Layer:** Leverages **MuseTalk** and **Wav2Lip** for high-fidelity, audio-driven lip synchronization.

### 2. Waterfall Delivery Strategy

To minimize perceived latency, Avatar delivers content progressively:

* **L1 (Text):** Instantaneous rendering ( **< 1ms** ) for immediate user feedback.
* **L2 (Audio):** Synchronized voice output follows within  **2–3 seconds** .
* **L3 (Video):** Progressive video streaming begins as frames are rendered, completing the immersion.

### 3. Sanitization Layer (Zero-Token Error Logic)

A specialized processing layer that strips internal "thought" tokens (**<**t**hink**>**...** tags), JSON metadata, and tool-call structures, ensuring the user only ever sees clean, professional natural language.

### 4. Adaptive Modality Switcher

An intelligent router that selects the interaction tier (L1, L2, or L3) based on query intent, response complexity, and real-time GPU availability to optimize resource consumption.

---

## 🛠 Tech Stack

| Component             | Technology                  |
| --------------------- | --------------------------- |
| **LLM Runtime** | Ollama (Qwen-2.5 7B/14B)    |
| **TTS Engine**  | Kokoro-82M (ONNX Optimized) |
| **Lip-Sync**    | MuseTalk / Wav2Lip          |
| **Backend**     | Python 3.10+, FastAPI       |
| **Frontend**    | React, Tailwind CSS, WebRTC |
| **Inference**   | NVIDIA CUDA (RTX 3080/4090) |

Export to Sheets

---

## 📂 Project Structure

**Plaintext**

```
project-avatar/
├── core/
│   ├── orchestrator.py      # Main LangGraph / Async logic
│   ├── sanitization.py      # Zero-Token Error filtering
│   └── switcher.py          # Adaptive Modality Logic
├── layers/
│   ├── intelligence/        # LLM prompt engineering & tool definitions
│   ├── acoustic/            # Kokoro ONNX inference scripts
│   └── visual/              # MuseTalk/Wav2Lip rendering pipeline
├── web/                     # React-based multi-modal dashboard
└── tools/                   # Custom Python scripts for tool-augmented reasoning
```

---

## ⚡ Performance Benchmarks

Project Avatar demonstrates significant improvements over baseline monolithic systems like UniTalker (2025).

| Metric                              | Project Avatar            | Improvement      |
| ----------------------------------- | ------------------------- | ---------------- |
| **Text Latency (TTFT)**       | **<**10**m**s | ~90% Reduction   |
| **Audio Generation**          | **2.1**s            | ~40% Faster      |
| **Lip-Sync Accuracy (LSE-C)** | **8.15**            | High Fidelity    |
| **Perceived Sync (MOS)**      | **4.35/5.0**        | Superior Realism |

Export to Sheets

---

## 👤 Persona Embodiments

The framework supports rapid persona switching with consistent identity:

* **Yamini:** Optimized for personal assistance and general scheduling.
* **Komali:** A specialized technical recruiter persona with Python-evaluation tools.
* **Divya:** A high-fidelity demonstration persona for showcasing L3 video capabilities.

---

## 🔧 Getting Started

### Prerequisites

* **GPU:** NVIDIA GPU with **≥**8**GB** VRAM (12GB+ recommended for L3).
* **Software:** Docker, Python 3.10, Ollama.

### Installation

1. **Clone the Repository:**
   **Bash**

   ```
   git clone https://github.com/your-repo/project-avatar.git
   cd project-avatar
   ```
2. **Install Dependencies:**
   **Bash**

   ```
   pip install -r requirements.txt
   ```
3. **Launch Intelligence Layer:**
   **Bash**

   ```
   ollama run qwen2.5
   ```
4. **Start the Orchestrator:**
   **Bash**

   ```
   python main.py
   ```

---

## 📜 Thesis Attribution

* **Author:** Yarramala Rohith (L23ACS615)
* **Collaborators:** P. Komali, N. Yamini, S. Divya
* **Institution:** Bapatla Engineering College (Autonomous)
* **Department:** Computer Science and Engineering
* **Guide:** Medikonda Karuna, M.Tech (Asst. Professor)

---

## 🔮 Future Roadmap

* **MCP Integration:** Implementing Model Context Protocol for standardized tool-calling.
* **Emotion-Aware Synthesis:** Dynamically adjusting vocal tone and facial micro-expressions based on sentiment analysis.
* **Edge Deployment:** Quantizing the Acoustic layer for low-power mobile ARM devices.
