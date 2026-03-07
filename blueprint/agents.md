# Agent Onboarding Guide

> Quick start for agents building Petridish.

---

## For AI Agents: Quick Start

If you're an agent tasked with building Petridish, follow this order:

```
1. READ    blueprint/core-docs/philosophy.md    (2 min)
   → Understand the WHY: gaps, silence, emergence

2. READ    blueprint/architecture.md            (5 min)
   → Understand the WHAT: layers, components, flow

3. READ    blueprint/petriscrit.md              (5 min)
   → Understand the agent language

4. DECIDE  blueprint/experiments.md             (2 min)
   → Choose your implementation path

5. BUILD   src/your-experiment/               (go!)
   → Implement your approach
```

---

## Reading Order

### Step 0: Create Your Worktree (Required)

```bash
# From main branch, create a new worktree
git worktree add ../petridish-{your-experiment} experiment-{your-experiment}

# Example: For a tauri experiment
git worktree add ../petridish-tauri experiment-tauri

# Enter your worktree
cd ../petridish-{your-experiment}

# List worktrees
git worktree list
```

### Step 1: Philosophy (Required)

```
blueprint/core-docs/philosophy.md
```

Key takeaways:
- **"Always on is the thief of grace"** - Sleep-first design
- **Gaps hold potential** - Don't force emergence
- **Check back in days** - 24/7 operation, low resource when idle
- **Cross-pollination** - Fork/share support

### Step 2: Architecture (Required)

```
blueprint/architecture.md
```

Key components:
- **Presence Layer** - Agents, Environment, MessageBus
- **Memory Layer** - Pools, Workspace (markdown), Snapshots
- **Visualization Layer** - Background, Agents Canvas, UI Overlay
- **External Gateway** - Desktop app, Cross-pollination, LLM gateway
- **UI Agent** - Special agent for user interaction

---

## Experimental Learnings

> What we discovered from building the first experiment.

### What Worked ✅

- Tauri 2.x + React + Three.js - Solid stack
- Zustand - Lightweight state management
- Sleep/wake controls - Respects philosophy
- 3D visualization with Three.js + R3F
- Agent lifecycle model - Clean state machine

### What to Do Differently ⚠️

- **Integrate LLM first** - Don't mock, use OpenFang or similar from start
- **UI Agent first** - Build this before anything else
- **Smaller commits** - Hard to review 18 files at once
- **Add tests early** - Even for experiments
- **Generate icons** - Or remove tray config

---

## File Structure Template

When implementing, create:

When implementing, create:

```
src/your-experiment/
├── Cargo.toml           # or package.json
├── src/
│   ├── main.rs          # or index.ts
│   ├── agent/           # Agent implementation
│   ├── simulation/      # Core simulation
│   ├── visualization/   # Rendering
│   └── ...
├── README.md            # Experiment-specific docs
└── ...config files
```

---

## Getting Help

- Review `blueprint/` docs
- Check `blueprint/experiments.md` for similar implementations
- Reference `blueprint/petriscrit.md` for agent language

---

## Remember

```
We are building a laboratory, not a product.
We are observers, not controllers.
The dish breathes.
Let it breathe.
```
