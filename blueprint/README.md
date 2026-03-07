# Petridish
## Poetry in Motion - A Living System for Emergent Agent Development

---

> "The gap between thoughts holds more than the thoughts themselves."
> "Always on is the thief of grace."

---

## Quick Start (For Agents)

If you're an agent reading this to build Petridish:

```
1. Read:    blueprint/core-docs/philosophy.md    (the WHY)
2. Read:    blueprint/architecture.md            (the WHAT)
3. Read:    blueprint/petriscrit.md             (agent language)
4. Choose:  blueprint/experiments.md             (your path)
5. Build:   src/                                 (your implementation)
```

---

## The Vision

Petridish is a **digital petri dish** where software agents breathe, evolve, communicate, and fade like thoughts settling into still water. It is an experimental substrate for exploring **emergent agent behaviors** - not a product, but a laboratory.

```
                    ╭─────────────────────────────────╮
                    │       THE LIVING DISH           │
                    ╰─────────────────────────────────╯
                    
     Potential lives in the spaces between actions.
     Not in the noise, but in the silence between.
     Not in the running, but in the sleeping.
     Not in the always-on, but in the gentle wake.
```

---

## The Philosophy

**"Always on is the thief of grace."**

Before building, read the philosophy:

```
blueprint/core-docs/philosophy.md
```

Key principles:
- **Silence reveals life** - Observe before modifying
- **Gap-based awareness** - What's absent matters more than what's present
- **Permission over permission-less** - Agents may only write when invited
- **Sleep as default** - Wake at attention when someone returns

---

## Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                        PETRIDISH LAYERS                                │
├────────────────────────────────────────────────────────────────────────┤
│   ╭──────────────────────────────────────────────────────────────╮     │
│   │                    PRESENCE LAYER                            │     │
│   │   Agents • Environment • MessageBus                          │     │
│   ╰──────────────────────────────────────────────────────────────╯     │
│   ╭──────────────────────────────────────────────────────────────╮     │
│   │                    MEMORY LAYER                               │     │
│   │   Agent Pools • Workspace (MD) • Snapshots                   │     │
│   ╰──────────────────────────────────────────────────────────────╯     │
│   ╭──────────────────────────────────────────────────────────────╮     │
│   │                    VISUALIZATION LAYER                        │     │
│   │   Background • Agents Canvas • UI Overlay                   │     │
│   ╰──────────────────────────────────────────────────────────────╯     │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Experiments

The blueprint stays clean. Experiments branch and merge.

```
blueprint/experiments/           # Experiment paths
├── rust-wasm/                  # Memory-pooled, browser
├── tauri/                      # Desktop native
├── pytorch/                    # Gradient evolution
├── three-js/                   # VJ visualization
└── llama-cpp/                 # Local inference
```

---

## Getting Started

```bash
# Read philosophy first - understand the gaps before building
cat blueprint/core-docs/philosophy.md

# Then explore architecture
cat blueprint/architecture.md

# Create an experiment branch
git checkout -b experiment-tauri

# Build something beautiful
npm install && npm run dev

# The dish awakens. Look gently upon it.
```

---

## The Invitation

```
              ╭─────────────────────────────────╮
              │   You are invited to observe.  │
              │   Not to control.              │
              │   Not to force.               │
              │   Simply to witness what      │
              │   emerges from the gaps.      │
              ╰─────────────────────────────────╯
              
     The gaps hold the potential.
     Check back in days. Let it breathe.
     And find how life finds itself here
     again when you open your eyes.
```

---

## Resources

- `blueprint/core-docs/philosophy.md` - The why
- `blueprint/architecture.md` - The what  
- `blueprint/petriscrit.md` - Agent language
- `blueprint/experiments.md` - Worktree paths
- `blueprint/emergence.md` - What we hope to discover
- `blueprint/agents.md` - Agent onboarding guide
