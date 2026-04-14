
# Project Avatar: A Modular, Tool-Augmented Framework for Real-Time Multi-Modal Conversational Agents

**Project Avatar** is a next-generation conversational AI framework designed to bridge the gap between static LLM responses and immersive, real-time digital human interaction. By utilizing a  **decoupled, multi-repo architecture** , Avatar ensures high-performance rendering and low-latency feedback.

---

## 🚀 Key Innovations

### 1. Decoupled Multi-Modal Architecture

The system is split into specialized modules within the backend, preventing "head-of-line blocking" and allowing parallel processing of text, audio, and video.

### 2. Waterfall Delivery Strategy

To minimize perceived latency, Avatar delivers content progressively:

* **L1 (Text):** Instantaneous rendering via the  **Web Interface** .
* **L2 (Audio):** Synchronized voice output from the **Kokoro-TTS** module.
* **L3 (Video):** Progressive video streaming powered by the **Wav2Lip** pipeline.

### 3. Sanitization & Adaptive Logic

Embedded within the core backend logic to strip internal "thought" tokens and metadata, ensuring the user interface remains clean and focused on natural language.

---

## 🛠 Tech Stack

| **Component**   | **Technology**                           |
| --------------------- | ---------------------------------------------- |
| **LLM Runtime** | Ollama (Qwen-2.5 7B/14B)                       |
| **TTS Engine**  | Kokoro-82M (ONNX Optimized)                    |
| **Lip-Sync**    | Wav2Lip / MuseTalk                             |
| **Backend**     | Python, FastAPI                                |
| **Frontend**    | Next.js (App Router), TypeScript, Tailwind CSS |
| **Inference**   | NVIDIA CUDA (RTX 3080/4090)                    |

---

## 📂 Project Structure

Based on the current implementation, the project is organized into a **Backend** (Logic/Inference) and a **Web Interface** (User Experience).

**Plaintext**

```
project-avatar/
├── project-avatar-backend/
│   ├── api/                        # FastAPI routes & Orchestration logic
│   ├── BaseOllamaAvatarModel/      # Intelligence Layer (Qwen-2.5 integration)
│   ├── kokoro-tts/                 # Acoustic Layer (Zero-shot voice cloning)
│   └── wav2lip/                    # Visual Layer (Audio-driven lip-sync)
│
└── project-avatar-web-interface/   # Next.js Multi-modal Dashboard
    ├── app/                        # Next.js App Router (Pages & Layouts)
    ├── components/                 # Reusable UI components (Avatar viewer, Chat)
    ├── hooks/                      # Custom React hooks for state/socket management
    ├── public/                     # Static assets (Models, base videos)
    └── next.config.ts              # Frontend configuration
```

---

## ⚡ Performance Benchmarks

| **Metric**                    | **Project Avatar** | **Improvement** |
| ----------------------------------- | ------------------------ | --------------------- |
| **Text Latency (TTFT)**       | **< 10ms**         | ~90% Reduction        |
| **Audio Generation**          | **2.1s**           | ~40% Faster           |
| **Lip-Sync Accuracy (LSE-C)** | **8.15**           | High Fidelity         |
| **Perceived Sync (MOS)**      | **4.35 / 5.0**     | Superior Realism      |

---

## 🔧 Getting Started

### 0. Clone Repositories Into This Project Folder

From the root project folder (`C13_Project_Thesis`), clone both repositories:

**Bash**

```
git clone https://github.com/rohithyarramala/project-avatar-web-interface
git clone https://github.com/rohithyarramala/project-avatar-backend
```

After cloning, your layout should include:

**Plaintext**

```
C13_Project_Thesis/
├── project-avatar-backend/
└── project-avatar-web-interface/
```

### 1. Backend Setup

**Bash**

```
cd project-avatar-backend
# Install dependencies
pip install -r requirements.txt
# Ensure Ollama is running
ollama run avatar
# Start the API
python main.py
```

### 2. Web Interface Setup

**Bash**

```
cd project-avatar-web-interface
npm install
npm run dev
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

* **Emotion-Aware Synthesis:** Dynamically adjusting vocal tone based on LLM sentiment.
* **Edge Deployment:** Further optimizing the `kokoro-tts` module for mobile ARM devices.
* **Advanced Orchestration:** Refining the `api/` layer for better handling of concurrent WebRTC streams.
