# Known Logical Vulnerabilities

These are not implementation bugs — the framework has no code. These are **structural weaknesses** in the logic itself. Knowing them prevents misuse.

---

## Bug 1: Negation ≠ Bijection (the False Dual)

**Problem:** `f(x) = NOT x` is not always a bijection. It is only bijective in boolean space.

In richer domains, "not publish" could mean: archive, delete, pause, draft, shadow-restrict, schedule. Picking one arbitrarily and calling it the dual is wrong.

**Fix:** When applying negation, enumerate all possible inverses first. If more than one candidate exists, you have an ambiguous bijection — follow the disambiguation protocol (present 2–3, ask).

**Example:**
```
X:  publish(post)
NOT useful: "unpublish" — too vague
Correct approach: 
  Candidate 1 — archive(post)  [permanent, pull-based]
  Candidate 2 — draft(post)    [reversible, incomplete state]
  Candidate 3 — delete(post)   [destructive, one-way → NOT a bijection]
→ delete() is eliminated immediately: it has no inverse. Not a dual.
→ Ask: archive or draft?
```

---

## Bug 2: Infinite Regression (the Recursion Trap)

**Problem:** The protocol says "apply recursively to X' if needed." But `f⁻¹(f(x)) = x` — applying the protocol to X' always returns X. You get a two-node cycle, not a useful expansion.

**Fix:** Recursion applies **across domains**, not within the same bijection. If you built `encode() ↔ decode()`, don't recurse on `decode()` with the same function. Recurse by **changing the domain**: take X' (decode) and ask "what is its dual in the architecture domain?" → "pull-based lazy evaluation."

**Rule:** Never recurse with the same bijection. Change the mapping.

---

## Bug 3: The Value Evaluation Paradox (Builder's Bias)

**Problem:** Step 3 asks "Does X' have independent value?" The builder evaluates this. The builder built X, so they are structurally biased: they will undervalue X' if it challenges X, and overvalue it if it extends X.

**Fix:** Apply an external lens. Ask: "Would someone who never saw X find value in X' on its own?" If yes — propose. If uncertain — propose anyway. The confirmation step (Step 5) is the real filter, not the builder's evaluation.

---

## Bug 4: The Self-Dual Shortcut (Lazy Fixed Point)

**Problem:** When `f(x) = x` (self-dual, fixed point), the framework says "X is complete, no dual needed." This can be a cop-out — a failure to find the bijection masked as a philosophical statement.

**Fix:** Before declaring X self-dual, verify by **trying a different bijection**. A concept that appears self-dual under negation may have a meaningful dual under transposition or Fourier mapping.

```
Example: "Real-time streaming audio"
Under negation: "non-real-time audio" → trivial and useless
Under Fourier:  "batch-processed audio in frequency domain" → meaningful dual
→ Not self-dual. Wrong bijection was tried first.
```

Only declare self-dual after exhausting at least 3 different bijection primitives.

---

## Summary

| Bug | Root Cause | Mitigation |
|-----|-----------|------------|
| False Dual | Treating negation as universal bijection | Enumerate candidates, eliminate one-way transforms |
| Infinite Regression | Recursing with same bijection | Change domain or mapping on each recursion |
| Builder's Bias | Creator evaluates their own dual | Assume value uncertain, let confirmation decide |
| Lazy Fixed Point | Stopping at first failed bijection | Try minimum 3 bijections before declaring self-dual |
