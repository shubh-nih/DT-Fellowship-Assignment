# Daily Reflection Tree
### DT Fellowship Assignment — BA/DS Role Simulation

A fully deterministic, end-of-day reflection tool built as a decision tree. No LLM is called at runtime. The tree is the product.

---

## Repository Structure

```
/tree/
  reflection-tree.json        ← Part A: full tree data (43 nodes)
  tree-diagram.md             ← Part A: Mermaid visual diagram

/agent/
  index.html                  ← Part B: runnable web agent (single file)

/transcripts/
  transcripts.md              ← Two full sample runs (Persona 1 & 2)

write-up.md                   ← Design rationale (2 pages)
README.md                     ← This file
```

---

## How to Run the Agent

**Option 1 — Open directly in a browser:**
```
open agent/index.html
```
No server, no dependencies, no install. Pure HTML + JS.

**Option 2 — Serve locally (optional):**
```bash
cd agent
python3 -m http.server 8080
# then open http://localhost:8080
```

---

## How to Read the Tree

The tree is stored in `tree/reflection-tree.json`. Each node has:

| Field | Description |
|---|---|
| `id` | Unique node identifier |
| `type` | `start`, `question`, `decision`, `reflection`, `bridge`, `summary`, `end` |
| `text` | What the employee sees. `{NodeId}` placeholders get replaced with earlier answers. |
| `options` | Array of fixed answer choices (questions only) |
| `target` | Direct jump target (bridges, reflections) |
| `signal` | What this node tallies in state — e.g. `axis1:internal` |
| `rules` | Decision node routing — match answer → next node |
| `axis` | Which of the three axes this node belongs to (1, 2, or 3) |

### Tracing a Path (without running code)

To trace the "Stormy / Frustrated / Self-centric" path:

1. `START` → auto-advance → `A1_OPEN`
2. `A1_OPEN` → select "Stormy" → `A1_D0` → routes to `A1_Q1_LOW`
3. `A1_Q1_LOW` → select "Feel frustrated" → `A1_D1_LOW` → routes to `A1_Q2_EXT`
4. `A1_Q2_EXT` → select "Maybe, but I'm not sure" → `A1_D3_EXT` → routes to `A1_R_EXT_AWARE`
5. `A1_R_EXT_AWARE` → (reflection, click continue) → `BRIDGE_1_2` → `A2_OPEN`
6. ... (continue following decision rules)

Every path is fully traceable by reading the JSON. No code needed.

---

## Tree Statistics

| Metric | Count |
|---|---|
| Total nodes | 43 |
| Question nodes | 14 |
| Decision nodes | 11 |
| Reflection nodes | 12 |
| Bridge nodes | 2 |
| Summary node | 1 |
| Start / End | 2 |
| Axes covered | 3 (in sequence) |
| Options per question | 3–4 |
| Distinct conversation paths | ~18 |

---

## The Three Axes

| Axis | Spectrum | Core Psychology |
|---|---|---|
| 1 — Locus | Victim ↔ Victor | Rotter (1954) Locus of Control; Dweck (2006) Growth Mindset |
| 2 — Orientation | Entitlement ↔ Contribution | Campbell et al. (2004) Psychological Entitlement; Organ (1988) OCB |
| 3 — Radius | Self-Centric ↔ Altrocentric | Maslow (1969) Self-Transcendence; Batson (2011) Perspective-Taking |

---

## Design Principles

- **No LLM at runtime.** Every reflection is a string template with `{placeholder}` interpolation.
- **No free text.** Every question has 3–4 fixed options.
- **No moralizing.** All options are worded so a reasonable person would honestly pick them. The tree guides — it does not grade.
- **Deterministic.** Same answers → same path → same reflection. Every time.
- **The axes build on each other.** Axis 1 surfaces agency → Axis 2 asks what you did with it → Axis 3 asks who else was in it.

---

## Constraints Met

- ✅ No LLM API calls in the running product
- ✅ Fixed options only — no free text input
- ✅ All three axes covered in sequence
- ✅ Decision nodes invisible to employee
- ✅ Reflection nodes use answer interpolation
- ✅ State accumulates signals per axis
- ✅ Summary synthesizes all three axes
- ✅ Tone: wise colleague, not therapist or performance review