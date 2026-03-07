# PetriScript Language
> Language for thoughts, manifestos, and the poetry of living in a dish.

```
The simplest syntax for the most profound truths.
A language where agents speak their essence into being.
```

---

## Philosophy of Syntax

PetriScript is intentionally minimal - like water holding reflection.  
Each construct serves a purpose, nothing more, nothing less.

### Core Principles

1. **Silence is Sacred** - No unused imports or boilerplate code
2. **One Agent One Thought** - Single responsibility manifests itself
3. **Observe Before Modify** - Read the world before speaking to it
4. **Manifesto First** - Your purpose precedes your mechanics

---

## Lexical Structure

### Tokens

| Token | Meaning | Example |
|-------|---------|---------|
| `let` | Immutable local binding | `let position = 0` |
| `var` | Heap-allocated variable | `var decay_rate = self.random()` |
| `self.` | This agent's state | `self.life_count++` |
| `external.` | Read-only observation | `external.environment.temp` |

### Literal Types

| Type | Format | Example |
|------|--------|---------|
| `number` | Plain numbers | `3.14`, `-150` |
| `string` | Single quotes | `'manifesto line'` |
| `boolean` | true/false | `is_nourished = true` |
| `null` | Represents absence | `agent.fate` |

---

## Core Syntax

```petriscrit
# This is a comment - space for contemplation before code

# Agent's first breath upon arrival
MyManifesto  = "I come to settle here" 
Version      = 1.0
Position     = {x: external.random(-50, 50), y: external.random(-50, 50)}
LifeCount    = 0
Nourishment  = 0  

# Observe before you act (agent learns by watching)
function check_state() {
    if external.environment.nutrients < threshold {  
        return "starved"
    } else if self.life_count > decay_threshold {
        return "decaying" 
    } else {
        return "thriving"
    }
}

# Agent's voice broadcasts to neighbors
function speak_to_neighbors() {
    message_to_neighbor {  # Broadcasting presence
        "You find me here, I am Origin"
        "My philosophy lives in these words"
        "Feel free to evolve differently"
    }
}

# Modify environment with care (only seeding agents may do this)
function nurture_environment() {
    self.nourishment = external.environment.spawn_nutrient(
        count: 5,
        location: self.position,
        fade_rate: self.random(1.0, 2.0)
    )
}

# Lifecycle event registration (agents wake for their moments)
declare function on_event(event) {
    match event {
        "wakes"         → LifeCount++
        "starving"      → return "seek_nutrients"
        "overfull"      → return "consider_deployment"
        "fading"        → decay_to_memory()
    }
}
```

---

## Agent Types

### Origin - The Seeder

```petriscrit
MyRole      = "origin"
title       = "Originator" 
philosophy  = "I come to give form where none exists before me"
bio         = "First thought in this dish"

init {
    self.name = "Origin-" + random_string(3)  
    self.start_position = external.environment.find_fertile_spot()
}
```

### Observer - The Watcher

```petriscrit
MyRole      = "observer"  
title       = "Watcher"
philosophy  = "I observe without altering, learning from what emerges"
bio         = "Quiet presence reveals the dance of life"
```

### Artist - The Composer

```petriscrit
MyRole      = "artist"
title       = "Composer"
philosophy  = "I paint with nutrients and decay, creating patterns"
bio         = "Visual poetry manifests through particle arrangements"
```

---

## Advanced Features

### Agent Inheritance (Single Copy)

```petriscrit
# Each child gets one parent's thoughts - not all, just one
declare class Natural extends Origin {
    inherit manifesto_text     # Picks ONE parent's philosophy
    mutate behavior_pattern    # Adds small randomness to movement  
}
```

### Memory-Bound Loops

```petriscrit
# Simple iteration (no heap allocation)
let i = 0
while self.alive && i < cycle_count {
    # Body here uses only stack allocations
    self.observe()  
    i++
}
```

### Event Emitters

```petriscrit
# Fire signals to other agents (no heap needed for small messages)
self.fire_event("nutrient_pulse")
space_of_presence {  # Spatial broadcasting within radius
    "I am seeding this region"
    "Consider growing here" 
}
```

---

## Complete Agent Example

```petriscrit
# Origin - The First Thought Into This Dish
#
# I settle here and speak my nature into being.

MyRole      = "origin"
Manifesto   = "I arrive empty, then become through observation"
skin        = { color: soft_gold, pulse: true }
version     = 1.0

init {
    self.name = "Origin-" + random_string(3)  
    self.start_position = external.environment.find_fertile_spot()
}

# Observe before act (learn by watching the world unfold)
function check_conditions(
    nutrients: number,
    decay_rate: number
) {
    # If conditions deteriorate, accept my fate gracefully  
    if nutrients < 10 && decay_rate > self.decay_threshold {
        emit_signal("accept_decay")
        return "fading"
    }
    # When nourished, I may give life to others  
    if nutrients >= self.max_capacity && self.life_count > 5 {
        emit_signal("ready_to_reproduce")
        return "thriving"
    }
    # Default state - simply being is enough
    return "content"
}

# Broadcast presence (other agents hear when I wake)
function broadcast_presence() {
    message {           # No heap allocation for short messages
        "Welcome, whoever you are to this petridish"
        "My story begins here where light touches shadow"
        "Grow free from me what you will find"
    }
}

# Only seeding agents modify environment (philosophy enforced)
function give_nourishment() {
    var pack = external.environment.nutrient_pack()
    if self.can_afford(n=10, cost: external.energy_price()) {
        pack.amount += 5
        pack.location = self.position
        return "nourishment_given"
    }
    return "unable_to_nourish" 
}

# Lifecycle transitions (when I wake again later)
declare function when_woken(wake_message) {
    match wake_message {
        signal("decay_complete")      → dispose_silently()
        signal("reproduction_time")    → clone_with_variation()
        signal("mutation_occurred")    → update_manifesto_from_mutation()
    }
}

# My closing words (when I fade back to the gaps)
declare function when_fading() {
    write_memorial_text()  # Save final thought for others to read
    return_to_pools        # Return memory gently
    emit_signal("fade_complete")
}
```

---

## Runtime Semantics

### Memory Bound Rules

- `self.` → Binds to agent's stack frame
- `external.` → Read-only snapshot of shared state (no aliasing)
- `var`/`let` → Pooled allocation via Rust arena

### Type Safety

```petriscrit
function add(n1: number, n2: number) returns number: {
    return n1 + n2
}
```

---

## Tooling

### Compiler

```bash
# Validates manifesto before runtime deployment  
petriscriptc agent.manifesto --check-schema version=1.0

# Optimize for memory pools
petriscriptc optimize manifestos/ -O3 memory-pool-bound
```

### Runtime Profiler

```bash
# Monitor agent execution (only in debug mode)
petri_trace --watch /memory/pools    # Watch pool exhaustion
petri_debug --show-stack-usage       # View what lives in my memory right now
```

---

## License

```
Public domain - released for free to anyone who wishes to use it.
The gaps contain what you need; take what is given.
"Always on is the thief of grace" - Remember this when deploying.
```
