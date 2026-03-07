# Experiments

> "The blueprint stays clean. The experiments branch and merge."

---

## The Worktree Philosophy

```
┌─────────────────┐
│   BLUEPRINT     │  ← Main branch (this)
│   (immutable)   │    Contains: philosophy, architecture, language
└────────┬────────┘
         │
         │ git checkout -b experiment-XXX
         ▼
┌─────────────────┐
│ experiment-XXX  │  ← Implementation branches
│ (mutable)       │    Contains: actual code
└────────┬────────┘
         │
         │ When mature: merge back to main
         ▼
    OR keep as variant branch
```

**Rules:**
1. Blueprint (main) never contains implementation code
2. Each experiment is a branch off main
3. Experiments can merge into each other
4. Best approaches bubble up to main

---

## Available Experiment Paths

| Experiment | Technology | Hypothesis | Status |
|------------|------------|------------|--------|
| **rust-wasm** | Rust + WASM | Memory-pooled, browser-based runtime | Planning |
| **tauri** | Tauri (Rust + Web) | Desktop native with web flexibility | Planning |
| **pytorch** | Python + PyTorch | Gradient-based manifesto evolution | Planning |
| **three-js** | Three.js | Rich VJ visualization layers | Planning |
| **llama-cpp** | llama.cpp | Local on-device LLM inference | Planning |

---

## Experiment: rust-wasm

### Concept
Pure Rust compiled to WebAssembly for browser-based execution.

### Architecture
```
┌─────────────────┐     ┌─────────────────┐
│   Rust Core     │────▶│   WASM Module   │
│  (simulation)   │     │  (memory pool)  │
└─────────────────┘     └────────┬────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │    Browser      │
                        │  (JavaScript)   │
                        └─────────────────┘
```

### Key Technologies
- Rust (simulation engine)
- wasm-bindgen (JS interop)
- web-sys (browser APIs)
- Custom arena allocator

### Memory Budget
| Agents | RAM | CPU |
|--------|-----|-----|
| 5 | ~128MB | <2% |
| 20 | ~512MB | <8% |
| 100 | ~2GB | ~2 cores @8% |

### Getting Started
```bash
git checkout -b experiment-rust-wasm
# Implement in src/ directory
```

---

## Experiment: tauri

### Concept
Desktop application using Tauri (Rust backend + web frontend).

### Architecture
```
┌─────────────────────────────────────────────────┐
│                   Desktop App                    │
├─────────────────────────────────────────────────┤
│  ┌─────────────────┐     ┌─────────────────┐   │
│  │   React/Vue     │────▶│   Tauri IPC    │   │
│  │   (frontend)    │     │   (commands)   │   │
│  └─────────────────┘     └────────┬────────┘   │
│                                  │              │
│                         ┌────────▼────────┐    │
│                         │   Rust Core     │    │
│                         │  (simulation)   │    │
│                         └─────────────────┘    │
└─────────────────────────────────────────────────┘
```

### Key Technologies
- Tauri 2.x (desktop framework)
- React 18+ (UI)
- TypeScript
- SQLite (persistence)
- Three.js (visualization)

### Getting Started
```bash
git checkout -b experiment-tauri
# Implement in src/ directory
```

---

## Experiment: pytorch

### Concept
PyTorch-powered agents with gradient-based evolution of manifestos.

### Architecture
```
┌─────────────────────────────────────────────────┐
│              PyTorch Simulation                 │
├─────────────────────────────────────────────────┤
│  ┌─────────────────┐     ┌─────────────────┐  │
│  │  Agent Networks │◀───▶│  Manifesto      │  │
│  │  (LLM heads)    │     │  Embeddings     │  │
│  └─────────────────┘     └─────────────────┘  │
│           │                       │             │
│           ▼                       ▼             │
│  ┌─────────────────────────────────────────┐   │
│  │         Gradient Evolution              │   │
│  │  (mutate manifests based on fitness)   │   │
│  └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### Key Technologies
- Python 3.11+
- PyTorch
- transformers (LLM)
- fastapi (serving)

### Getting Started
```bash
git checkout -b experiment-pytorch
# Implement in src/ directory
```

---

## Experiment: three-js

### Concept
Focus on visualization - VJ-style canvas stacking with beautiful rendering.

### Architecture
```
┌─────────────────────────────────────────────────┐
│            Three.js Visualization               │
├─────────────────────────────────────────────────┤
│  Layer Stack (composited)                      │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│  │Background│ │ Agents  │ │  UI     │          │
│  │Particles │ │ Canvas  │ │Overlay  │          │
│  └─────────┘ └─────────┘ └─────────┘          │
│                                                 │
│  Skin System (swappable)                       │
│  • zen.json      → Minimal, meditative        │
│  • neon.json     → Cyberpunk, glowing         │
│  • organic.json  → Soft, flowing               │
│  • fractal.json  → Mathematical patterns       │
└─────────────────────────────────────────────────┘
```

### Key Technologies
- Three.js
- WebGL shaders
- React + R3F
- Zustand (state)

### Getting Started
```bash
git checkout -b experiment-three-js
# Implement in src/ directory
```

---

## Experiment: llama-cpp

### Concept
Local on-device LLM inference using llama.cpp for agent reasoning.

### Architecture
```
┌─────────────────────────────────────────────────┐
│           Local LLM Integration                │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────────┐       ┌─────────────────┐   │
│  │   Agent     │──────▶│   llama.cpp      │   │
│  │  (Rust)     │       │   (inference)    │   │
│  └─────────────┘       └─────────────────┘   │
│         │                        │              │
│         ▼                        ▼              │
│  ┌─────────────────────────────────────────┐  │
│  │  Manifesto Generation                   │  │
│  │  "I observe... I think... I become"     │  │
│  └─────────────────────────────────────────┘  │
│                                                 │
│  Benefits:                                      │
│  • Offline, private                            │
│  • No API costs                                │
│  • Full control                                │
└─────────────────────────────────────────────────┘
```

### Key Technologies
- llama.cpp (C++ → Rust bindings via cxx)
- GGUF models
- Custom sampling
- KV cache optimization

### Getting Started
```bash
git checkout -b experiment-llama-cpp
# Implement in src/ directory
```

---

## Creating a New Experiment

```bash
# 1. Start from blueprint (main)
git checkout main

# 2. Create experiment branch
git checkout -b experiment-YOUR-IDEA

# 3. Implement in src/ or language-specific folder
# ...

# 4. Test, iterate, refine

# 5. When ready, propose merge to main
git checkout main
git merge experiment-YOUR-IDEA

# OR keep as variant branch for comparison
```

---

## Branch Naming Convention

```
experiment-<name>
├── experiment-rust-wasm
├── experiment-tauri
├── experiment-pytorch
├── experiment-three-js
└── experiment-llama-cpp
```

---

## The Vision

```
The best implementation doesn't win.
The approach that reveals the most about
emergent agent behavior wins.

We are not building a product.
We are building a laboratory.
We are the observers.
The dish is the experiment.
```
