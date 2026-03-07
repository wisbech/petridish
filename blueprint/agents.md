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

### Step 3: Agent Language (Required for Agent Implementation)

```
blueprint/petriscrit.md
```

Key concepts:
- `self.` → Agent's own state
- `external.` → Read-only observation
- `manifesto` → Agent's declared purpose
- Lifecycle: Created → Incubating → Thriving → Active → Decaying/Fading

---

## Implementation Paths

Choose your path in `blueprint/experiments.md`:

| Path | Best For |
|-------|----------|
| **rust-wasm** | Memory-efficient browser simulation |
| **tauri** | Desktop app with Rust + web frontend |
| **pytorch** | Gradient-based agent evolution |
| **three-js** | Rich VJ-style visualization |
| **llama-cpp** | Local on-device LLM inference |

---

## Key Constraints

Remember while building:

1. **Sleep-first** - Default to low-power, wake on interaction
2. **Memory pools** - No GC pauses, fixed arena allocation
3. **Markdown manifests** - Agents declare purpose in MD
4. **Lock-free comms** - No blocking message passing
5. **Fork support** - Petridishes can be shared/exchanged
6. **VJ skins** - Swappable visualization layers

---

## Questions to Ask

If unclear on implementation:

1. Does this respect the sleep-first philosophy?
2. Is memory usage bounded and predictable?
3. Can agents declare and evolve their manifestos?
4. Does it support forking/sharing Petridishes?
5. Can visualization layers be swapped (skins)?

---

## Code Quality Standards

- **Simplicity** - Beauty in simple things
- **Memory consciousness** - Know your limits
- **Emergence over control** - Let patterns form naturally
- **Graceful degradation** - Fade when overtaken

---

## File Structure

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
