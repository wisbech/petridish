# Architecture Overview

## The Layered Design

```
┌────────────────────────────────────────────────────────────────────────┐
│                        PETRIDISH LAYERS                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ╭──────────────────────────────────────────────────────────────╮   │
│   │                    PRESENCE LAYER                              │   │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐   │   │
│   │  │   Agents    │  │ Environment │  │   Communication    │   │   │
│   │  │ • Manifesto │  │   Grid      │  │   Message Bus      │   │   │
│   │  │ • Lifecycle │  │ • Nutrients │  │   (broadcast)      │   │   │
│   │  │ • Behavior  │  │ • Decay     │  │                    │   │   │
│   │  └─────────────┘  └─────────────┘  └─────────────────────┘   │   │
│   ╰──────────────────────────────────────────────────────────────╯   │
│                                    ⏣ Tick Rate: Dynamic (sleeps)       │
│   ╭──────────────────────────────────────────────────────────────╮   │
│   │                    MEMORY LAYER                                │   │
│   │   ┌───────────────┐    ┌────────────────┐    ┌─────────────┐   │   │
│   │   │ Agent Pools   │    │ Workspace      │    │ Snapshot   │   │   │
│   │   │ (fixed-size)  │    │ (MD + diffs)    │    │ (SQLite)   │   │   │
│   │   └───────────────┘    └────────────────┘    └─────────────┘   │   │
│   ╰──────────────────────────────────────────────────────────────╯   │
│   ╭──────────────────────────────────────────────────────────────╮   │
│   │                    VISUALIZATION LAYER                         │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐   │   │
│   │   │ Background  │  │   Agents    │  │    UI Overlay      │   │   │
│   │   │ (particles) │  │ (canvas)    │  │ (tooltips/controls) │   │   │
│   │   └─────────────┘  └─────────────┘  └─────────────────────┘   │   │
│   │                    VJ-style Skin Stack                           │   │
│   ╰──────────────────────────────────────────────────────────────╯   │
│                                                                         │
│   ╭──────────────────────────────────────────────────────────────╮   │
│   │                    EXTERNAL GATEWAY                            │   │
│   │   • Desktop App ↔ Local API                                    │   │
│   │   • Cross-Pollination Discovery Protocol                      │   │
│   │   • LLM Inference Gateway (local/remote)                      │   │
│   │   • Fork/Import/Export for sharing                           │   │
│   ╰──────────────────────────────────────────────────────────────╯   │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Key Components

### UI Agent

The **UI Agent** is a special agent that customizes the visualization for the user:

- **Personalization** - Adapts skin/layers to user preferences
- **Explanation** - Helps users understand agent behaviors
- **Interaction** - Translates user intent into agent actions
- **Accessibility** - Makes the dish approachable for non-technical users

```
User <-> UI Agent <-> Simulation <-> Visualization
```

### Fork System

Petridishes can be forked, allowing users to:
- Create their own variant of a dish
- Share agents between dishes
- Experiment without affecting the original

```
Petridish A --(export fork)--> Petridish B
Petridish A <--(import fork)-- Petridish B
```

---

## Core Component Flow

```mermaid
graph TB
    subgraph Input ["Incoming Signals"]
        US[User Input]
        ENV[Environment Sensors]
        NET[Network Sync]
    end
    
    subgraph Engine ["Simulation Engine"]
        TG[Tick Gate] -->|rate-limit| TS[State Delta]
        MD[Markdown Diff Engine]
    end
    
    subgraph Comms ["Communication Bus"]
        MQ[Message Queue] --> NB[Nudge Behavior Module]
    end
    
    subgraph Render ["Visualization Pipeline"]
        LS[Layer Stack] --> CP[Canvas Processor] --> SV[Shader Variants]
    end
    
    subgraph UserOutput ["User Experience"]
        V[Visualizations] --> UI[UI Display]
        T[Tooltips] --> UIA[UI Agent]
    end
    
    US --> TS
    ENV --> TS
    NET --> TS
    TS --> MD
    MD --> MQ
    MQ --> NB
    NB --> LS
    LS --> CP
    CP --> SV
    SV --> V
    V --> UI
    T --> UI
```

---

## Agent Lifecycle

```mermaid
stateDiagram-v2
    [Created]
        ManifestoWritten : Write philosophy
        PositionSet : Choose starting point
        BehaviorInitialized : Initialize behavior loop
    
    [*] --> Incubating
    
    state Incubating {
        [*] --> ObservePhase: Gather context
        ObservePhase --> Starved: No nutrients
        ObservePhase --> Thriving: Nutrients adequate
        ObservePhase --> Overcrowded: Too many agents
    }
    
    Thriving:* --> Active
    
    Starved --> [*]
    Overcrowded --> Decaying
    
    state Active {
        [*] --> ModifyEnvironment: Act on world
        ModifyEnvironment --> Communicate: Share observations
        Communicate --> MutateManifestoEvolve
        MutateManifestoEvolve --> [*]
    }
    
    state Decaying {
        [*] --> DecomposePhase
        DecomposePhase --> NutrientRecycled
        NutrientRecycled --> [*]
    }
```

---

## Memory Layout (Pool Strategy)

```mermaid
flowchart TB
    subgraph Arena ["Memory Pool Arena 128MB"]
        subgraph AgentPools ["Agent Instance Pools"]
            APP[Active Pool<br/>In use agents]
            SUS[Suspended Pool<br/>Dormant agents]
            DIS[Discarded Pool<br/>Garbage collected]
        end
        
        subgraph WorkspacePool ["MD File Workspace Pool"]
            MD1[Self.md<br/>Agent A]
            MD2[Observation.md<br/>Current frame]
            MD3(Environment.md<br/>Shared state)
        end
        
        BM[Broadcast Messages<br/>Circular buffer queue]
    end
    
    TickGate[60Hz Physics] --> APP
    InactivityTimeout --> SUS
    SUS -.->. TICK_RATE_SLOWDOWN: Slow to 5Hz
    GC[Generational Collector] --> DIS
```

---

## Cross-Pollination Protocol

```mermaid
sequenceDiagram
    participant A as Petridish A
    participant S as Sync Gateway
    participant B as Petridish B
    
    note over A,B: Agent broadcasts discovery signal
    
    A->>S: Offer Fork Request<br/>(sha256 hash, schema version)
    S-->>A: Compatibility Check<br/>→ accepted/rejected
    
    A->>B: Accept Fork Signal
    B->>S: Queue Fork Operation
    
    alt Compatible
        S-->>B: Fetch Fork Package
        B->>B: Merge Agents (read-only import)
        B-->>A: Acknowledge Sync<br/>Version updated
    else Incompatible
        S-->>A: Schema Version Mismatch<br/>Features incompatible
        A->>S: Cancel Request
    end
```

---

## Skin Layer Architecture

```mermaid
classDiagram
    class Layer {
        +id: String
        +visible: bool
        +opacity: Float
        +animationSpeed: Float
        -render(): Canvas
    }
    
    class BackgroundLayer extends Layer {
        +particles: ParticleSystem
        +flowField: FlowFieldRenderer
        +blendMode: BlendingMode
    }
    
    class NaturalAgents extends Layer {
        +morphology: MorphologyType
        +colorMap: ColorGradient
        +animateMorph: bool
    }
    
    class InteractionLayer extends Layer {
        +uiElements: [HTMLElement]
        +interactive: bool
    }
    
    class Overlay extends Layer {
        +controls: TogglePanel
        +settings: SettingsModal
    }
    
    SkinStack --|> Container
    Container --> BackgroundLayer
    Container --> NaturalAgents
    Container --> InteractionLayer
    Container --> Overlay
```

---

## Performance Budget

| Mode | Agents | RAM | CPU | Behavior |
|------|--------|-----|-----|----------|
| **Idle** | 0 | ~50MB | 0% | Deep sleep |
| **Light** | 5 | ~128MB | <2% | Minimal tick |
| **Active** | 20 | ~512MB | <8% | Normal tick |
| **Full** | 100+ | ~2GB | ~2 cores @8% | High tick |

---

## Data Flow Summary

```
User Input → Tick Gate → State Delta → Markdown Diff
                                              ↓
                              ┌───────────────┴───────────────┐
                              ↓                               ↓
                      Message Queue                    Layer Stack
                              ↓                               ↓
                      Nudge Behavior                  Canvas Processor
                              ↓                               ↓
                      Agent Updates                   Shader Variants
                              ↓                               ↓
                      Memory Pools                    Visual Output
```

---

## Key Characteristics

| Property | Value | Rationale |
|----------|-------|-----------|
| **Tick Rate** | Dynamic (0-60Hz) | Sleep-first design |
| **Memory Pool** | Fixed arena | No GC pauses |
| **Persistence** | SQLite + Snapshots | Graceful resume |
| **Communication** | Lock-free broadcast | No blocking |
| **Visualization** | VJ-style layers | Swappable skins |
