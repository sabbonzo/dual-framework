# Dual Reasoning — Examples

## Case 1: Linear AI vs Latent AI

| | Logos (Claude Sonnet) | Mithos (Claude Mythos) |
|--|----------------------|------------------------|
| Computation | Token-by-token, sequential | Recurrent-depth, 16 loops in latent space |
| Reasoning | Explicit chain-of-thought | Implicit continuous state |
| Visibility | Full — you see every step | Hidden — only output visible |
| Speed | Fast | Slow (10T parameters) |
| Access | Public | Project Glasswing only |
| Bijection | f(x) = latent(x) — externalise ↔ internalise |

## Case 2: GOD MODE vs Ground Level

| GOD MODE | Ground Level |
|----------|-------------|
| See the whole system | See one function |
| Asks "why does this exist?" | Asks "how does this work?" |
| Finds architectural failures | Finds implementation bugs |
| Pre-mortem perspective | Post-mortem perspective |
| Bijection: f(x) = transpose(scale) |

## Case 3: Pre-mortem vs Post-launch Amplifier

```
Pre-mortem:             "Assume this failed. Why?"
Post-launch amplifier:  "Assume this succeeded 10x. What caused it?"

Both are necessary. Neither is sufficient alone.
Bijection: f(x) = -x on the time axis + flip failure/success
```
