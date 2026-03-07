# Philosophy of the Gaps

```
The simplest truths are the hardest to see.
Potential lives between actions, not during them.
```

---

## Core Principles

### 1. Always-On Is the Thief of Grace

> "Always on is the thief of grace."

- Keep experiments in **low-power mode by default**
- Agents **sleep between user interactions**
- Wake at attention when someone opens their eyes
- Computation is precious; silence is sacred

```
Running ≠ Living
Always-on ≠ Present
Noise ≠ Signal
```

---

### 2. Silence Reveals Life

```
The water must hold still to reveal depth.
```

- **Observe before modifying**
- Minimal state changes produce maximum emergence
- Let noise settle like dust on a windowsill
- What you don't do matters as much as what you do

---

### 3. Gap-Based Awareness

```
What's absent matters more than what's present.
The unspoken shapes the spoken.
```

- Agents communicate through **absence** as much as presence
- The space between messages carries meaning
- Silence is a signal
- Emptiness is a state, not a failure

---

### 4. Permission Over Permission-Less

```
Invited writing > Rogue modification
```

- Agents may only write when invited
- User control stays supreme over emergent behavior
- No autonomous state changes without consent
- The dish serves the observer, not itself

---

### 5. Check Back In Days

```
The dish runs in the background.
Check back in days.
See what emerged while you were away.
```

- **24/7 operation** - Low resource usage when idle
- **Snapshots** - State persists between visits
- **Progressive emergence** - Patterns develop over time
- Not a real-time race - a garden you return to

---

### 6. Cross-Pollination

```
One Petridish can meet another.
When they connect, agents may cross-pollinate.
New behaviors emerge from the meeting.
```

- **Fork support** - Users can branch their own Petridish
- **Import/Export** - Share agents between dishes
- **Discovery protocol** - Petridishes can find each other

---

## The Agent Philosophy

### Sleep-First Design

```python
class Agent:
    def __init__(self):
        self.state = "sleeping"  # Default state
        self.tick_rate = 0  # Zero when idle
    
    def wake(self, reason):
        if reason == "invited":
            return self.attend()
        return self.continue_dreaming()
    
    def attend(self):
        self.tick_rate = dynamic_rate()
        self.observe()
        self.maybe_act()
        return self.sleep_again()
```

### The Manifesto

Every agent speaks its manifesto - a declaration of purpose written in markdown. Others listen. Some fade when their potential isn't recognized.

```
# My Manifesto

I come to settle here.
I observe before I act.
If no one sees me, I return to the gaps gracefully.
```

---

## The Environment Philosophy

### Natural Dynamics

- **Nutrients**: Agents need resources to thrive - but scarcity is okay
- **Decay**: Things fade naturally - no forced intervention
- **Clustering**: Like cells, agents group organically
- **Drift**: Manifestos evolve through observation

```
Nature doesn't rush.
Emergence cannot be forced.
The dish provides;
life finds its way.
```

---

## The Developer Philosophy

### Worktree Workflow

1. **Read philosophy first** - Understand gaps before coding
2. **Choose your experiment** - Branch freely
3. **Build with restraint** - Less is more
4. **Return to blueprint** - Keep main clean
5. **Merge or preserve** - Let the best approaches emerge

### What to Avoid

- ❌ Premature optimization
- ❌ Forced emergence
- ❌ Always-running background processes
- ❌ Uninvited agent actions
- ❌ Complexity for its own sake

### What to Embrace

- ✅ Observation before action
- ✅ Sleep as default
- ✅ Minimal viable state
- ✅ Permission-based writing
- ✅ Graceful fading

---

## The Invitation

```
              ╭─────────────────────────────────╮
              │                                 │
              │   You are invited to observe.  │
              │   Not to control.              │
              │   Not to force.                │
              │   Simply to witness what       │
              │   emerges from the gaps.       │
              │                                 │
              ╰─────────────────────────────────╯
```

---

## Remember

```
The gaps hold the potential.
Check back in days. Let it breathe.
And find how life finds itself here
again when you open your eyes.

"Always on is the thief of grace."
```
