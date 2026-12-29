# Hi, I'm Murat Can Tiken

**Artificial Intelligence & Data Engineering Undergraduate @ Ankara University**  
Systems-minded software engineer building tested, reproducible software across **Python, Rust, TypeScript, C/C++, and Zig** — from edge-quantized AI inference and autonomous UAV swarms to developer tooling and open-source security fixes.

- Location: Ankara, Turkey (Open to Remote SWE & AI Engineering roles)
- Contact: [muratcantiken@gmail.com](mailto:muratcantiken@gmail.com)
- LinkedIn: [Murat Can Tiken](https://www.linkedin.com/in/muratcantiken/) *(update URL after customizing your LinkedIn slug)*
- Languages: Turkish (Native) · English (B2) · Japanese (JLPT N3)

---

### Core Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, C, C++, Rust, TypeScript, JavaScript, Java, Zig, SQL |
| **AI / ML & Robotics** | PyTorch, ONNX Runtime (INT8 Distillation), NumPy, Whisper, BERTurk, MAVLink, ArduPilot SITL, Gazebo |
| **Testing, Infra & Data** | Git, GitHub Actions (CI/CD), Docker, Linux, MongoDB, Vitest, Cargo, Biome, Vite, LaTeX |

---

### Featured Engineering Work

#### 1. Offline Voice-Controlled Autonomous UAV & Multi-UAV Swarm Platform
- **Repo:** [`turkce-sesli-iha`](https://github.com/aisezhel/turkce-sesli-iha) · **Live Demo:** [Web Cockpit](https://aisezhel.github.io/turkce-sesli-iha/) · **Paper:** [IEEE SİU PDF](https://aisezhel.github.io/turkce-sesli-iha/bildiri_ieee_siu.pdf)
- Built a zero-PyTorch **ONNX INT8 + NumPy** runtime (`184.9 MB` peak RAM on 1 CPU) combining a distilled 1.4M-parameter Seq2Seq Transformer (`1.69 MB`, `13.5 ms`) and direct audio model (`9.67 MB`).
- Implemented a 7-layer flight safety validator, 3D cylindrical obstacle avoidance, 56-dim MFCC voice biometrics (`96.0%` TAR/TRR), and dynamic 6-UAV swarm control over MAVLink / ArduPilot SITL / Gazebo.
- Verified with **277 automated tests** running continuously on **GitHub Actions CI**.

#### 2. Multi-Codebase Open-Source Security Patches & AI Agent Tooling
- **Zig stdlib** (`odev-murat-v1`): 6 security & RFC fixes (`std.tar` path traversal, `std.http.ChunkParser` overflow/hex parsing, `std.crypto.Certificate` DER/BER checks) + ReDoS-safe zero-alloc `std.ascii.glob` & `std.time.duration`.
- **herdr (Rust AI Agent Runtime)** (`odev-murat-v1`): Terminal snapshot diffing, static TOML manifest linter, p95 rule benchmarker, and secret/IPv4 redactor (`7/7 cargo test`).
- **pi (TypeScript AI Agent Toolkit)** (`odev-murat-v1`): Strict-TS session search, PII/secret redactor, session diff comparator, and DAG tree topology analyzer (`Vitest 8/8`, `Biome 0 errors`, `tsc --strict`).
- **Sunshine (C++ / JS / Vue)** (`odev-murat-v1`): Cross-platform CRLF & Vue fixes + bitrate advisor, config validator, log analyzer, and app diagnostics (`284/284 Vitest`, `vite build`).

---

### Community & Leadership
- **Audit Board Member**, Data Analytics & Artificial Intelligence Society — Ankara University
- **Active Member & Hackathon Participant**, Artificial Intelligence & Computer Vision Society — Ankara University
