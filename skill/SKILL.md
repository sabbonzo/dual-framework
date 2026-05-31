# /dual — Duality Analysis Skill

Apply the Yin-Yang duality principle to any concept, code, or production.

## When to invoke

- User asks "what's the opposite of X?"
- User proposes a solution and wants the mirror perspective
- Before finalizing any architecture, style, or strategy
- When `/premortem` or `/godmode` is not enough — dual goes further

## Workflow

### Step 1 — Identify X
Extract the core concept from user input:
- Is it code? music? a business decision? a reasoning path?
- What domain does it belong to?

### Step 2 — Find the bijection
Apply the appropriate bijection from the catalog:

```
Music:      cultural/energetic opposite (BPM, mood, instruments, geography)
Code:       functional inverse (encode↔decode, push↔pull, build↔destroy)
Logic:      inductive↔deductive, local↔global, greedy↔exhaustive
Marketing:  push↔pull, "why buy"↔"why NOT buy", broadcast↔community
Reasoning:  Logos (linear)↔Mithos (latent), analysis↔synthesis
```

If bijection is ambiguous → present 2-3 candidates, ask user to choose.

### Step 3 — Evaluate value
Ask: does X' have **independent value** beyond being the opposite?
- YES → propose it
- NO → say "dual exists but is trivially useless here: [X']. Skipping."

### Step 4 — Propose (NEVER auto-implement)

Output format:
```
[DUAL ANALYSIS]

Original (X):
  [description of X]

Dual (X'):
  [description of X']

Bijection used: [name of formal mapping]

Independent value: [why X' is worth building on its own]

→ Vuoi che implementi anche X'?
```

### Step 5 — Wait
Do NOT implement X' until user explicitly confirms.

## Examples

### Music
```
X:  Dark Fantasy, cello, eerie bells, 80 BPM, melancholic
X': Viking Bossa Nova, nyckelharpa, acoustic bass, 125 BPM, festive
Bijection: cultural/energetic inversion
```

### Code
```
X:  linkedin_publisher.py — publishes post to LinkedIn
X': linkedin_archiver.py — pulls all posts, archives locally, optionally deletes
Bijection: f(x) = reverse(x) — push ↔ pull
```

### Reasoning
```
X:  Pre-mortem — "what will fail in this plan?"
X': Post-launch amplifier — "what succeeded and how do we 10x it?"
Bijection: f(x) = -x applied to failure → success perspective
```

## Rules

- Bijection must be **reversible**: applying it twice returns to X
- Dual is a **proposal**, never a reflex
- When no useful dual exists: say so clearly, don't force it
- Always cite which bijection you used
