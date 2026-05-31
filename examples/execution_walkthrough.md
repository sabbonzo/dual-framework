# Execution Examples — How to Use This Framework

Real walkthroughs. Each shows the full protocol from X to X'.

---

## Example 1: Music Style (Generative AI)

**Situation:** You have a melancholic Italian folk song with nylon guitar and violin at 80 BPM. You want to generate it in a second world.

```
IDENTIFY
  X: "Pop Italiana · nylon guitar · violin · 80 BPM · melancholic · minor"
  Domain: Music / generative

BIJECTION
  Energy inversion: 80 → 120+ BPM
  Cultural inversion: Mediterranean → Northern European or non-Western
  Modal inversion: minor → Dorian or Lydian (not simply "major" — too generic)
  Textural inversion: acoustic duo → percussive ensemble

CANDIDATE X'
  "Viking Folk · nyckelharpa · bodhran · 125 BPM · Dorian mode · driving · communal"

EVALUATE
  Independent value? Yes — completely different emotional register and market
  (meditation / focus listeners vs. energy / workout listeners)

PROPOSE
  [DUAL]
  X:  Pop Italiana · nylon guitar · violin · 80 BPM · melancholic
  X': Viking Folk · nyckelharpa · bodhran · 125 BPM · Dorian · driving
  Bijection: Energy + Cultural + Modal inversion
  Independent value: different platform, different playlist, different buyer

  → Generate with X' style as well?

WAIT
  Do not send to Suno until confirmed.
```

---

## Example 2: Code Architecture

**Situation:** You just built a `linkedin_publisher.py` that pushes posts to LinkedIn. Before shipping, apply the dual.

```
IDENTIFY
  X: linkedin_publisher.py — push post → LinkedIn feed
  Domain: Code / publishing pipeline

BIJECTION
  Push ↔ Pull (functional inverse)
  Build ↔ Archive (lifecycle dual)

CANDIDATE X'
  linkedin_archiver.py — pull all posts from LinkedIn → local JSON archive
  (same API surface, inverted data flow direction)

EVALUATE
  Independent value? Yes — disaster recovery, content audit, repost scheduling,
  analytics on own historical content

PROPOSE
  [DUAL]
  X:  linkedin_publisher.py — writes to LinkedIn
  X': linkedin_archiver.py — reads from LinkedIn, saves locally
  Bijection: Push ↔ Pull (f(x) = reverse data direction)
  Independent value: backup, audit, repurpose old content pipeline

  → Build linkedin_archiver.py as well?

WAIT
  Only write the file after yes.
```

---

## Example 3: Reasoning / Decision Making

**Situation:** You are about to launch a Gumroad product at €7.99.

```
IDENTIFY
  X: "Launch at €7.99 — price low, maximize downloads, build social proof"
  Domain: Strategy / pricing

BIJECTION
  Revenue surface dual: price low · volume high ↔ price high · volume low
  Argument inversion: "reasons to buy" ↔ "reasons NOT to buy"

CANDIDATE X'
  "Price at €49 — one buyer funds 6 weeks of product dev, signals premium quality,
   filters for serious users who give better feedback"

EVALUATE
  Independent value? Yes — completely different business hypothesis.
  Tests whether the product has premium positioning potential.

PROPOSE
  [DUAL]
  X:  €7.99 · volume play · social proof strategy
  X': €49.00 · margin play · quality signal strategy
  Bijection: Revenue surface inversion
  Independent value: answers a different market hypothesis with same product

  → Run X' as an A/B variant on a second Gumroad page?

WAIT
  Do not create the second page until confirmed.
```

---

## Example 4: AI System Design

**Situation:** You are building a pipeline where Claude generates content and you review it.

```
IDENTIFY
  X: "Claude generates → Human reviews → Ship"
  Domain: AI workflow / human-in-the-loop

BIJECTION
  Role inversion: generator ↔ verifier
  Direction inversion: AI produces → Human filters ↔ Human produces → AI filters

CANDIDATE X'
  "Human writes draft → Claude critiques, finds gaps, proposes improvements → Human decides"

EVALUATE
  Independent value? Yes — different error mode.
  X catches AI hallucinations. X' catches human blind spots and missing angles.
  Both are valid. Together they are stronger.

PROPOSE
  [DUAL]
  X:  AI generates → human verifies
  X': Human drafts → AI audits and challenges
  Bijection: Role transposition (f(x) = xᵀ — swap producer and verifier)
  Independent value: X' surfaces what you don't know you don't know

  → Run both modes in parallel on next piece of content?

WAIT
  Do not restructure the workflow until confirmed.
```

---

## Quick Reference — Protocol in 6 Lines

```python
def dual(X, domain):
    X_prime = apply_bijection(X, domain)          # derive
    if not has_independent_value(X_prime):
        return f"Dual exists ({X_prime}) — no production value. Skipping."
    propose(X, X_prime)                            # offer
    confirmation = wait_for_human()                # block
    if confirmation:
        implement(X_prime)                         # build
```
