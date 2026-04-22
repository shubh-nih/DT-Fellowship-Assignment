# The Daily Reflection Tree — Design Write-Up

**Candidate Submission | DT Fellowship Assignment**

---

## Why These Questions

The central design challenge was not *what* to ask, but *how* to ask it without leading the employee toward a "correct" answer. Each axis required questions that felt like they were opening a conversation, not administering a test.

### Axis 1 — Locus (Victim ↔ Victor)

The entry question — "If today were a weather report, what would it be?" — is deliberately indirect. The goal is to get an honest emotional read before the employee starts performing self-awareness. Weather language is non-evaluative: nobody feels judged for saying "Stormy." This follows Rotter's insight that locus of control is revealed in *framing*, not in direct confession. Someone who says "Stormy" doesn't have an external locus — but how they describe *why* it was stormy reveals the bias.

The follow-up branches diverge based on this framing. For higher-energy days, the question pivots to attribution: did good outcomes happen *because* of you, or *to* you? For rougher days, the question goes to instinct under pressure — the most reliable window into actual locus orientation, because stress reduces self-monitoring.

The second question on this axis was the hardest to write. For the internal-locus branch, I wanted to surface *which kind* of choice the employee made — because not all internal-locus behavior is the same. Choosing to communicate something difficult is different from choosing to let something go. These distinctions matter for the reflections. For the external-locus branch, the question is a gentle confrontation: *was there a moment you could have chosen differently?* The option "No — I genuinely had no real options" is included deliberately — because sometimes that's true, and the tree should honor it with a different reflection than it gives to someone who is defending a blind spot.

**Psychological grounding:** Rotter (1954) on locus of control; Dweck (2006) on growth mindset — specifically her finding that fixed-mindset individuals attribute failure to circumstances and success to luck, while growth-mindset individuals attribute both to effort and strategy.

---

### Axis 2 — Orientation (Entitlement ↔ Contribution)

The opening question here — "Think of your most significant interaction today" — borrows an anchor from Organ's (1988) OCB framework: what matters is *discretionary* behavior, not assigned tasks. By asking about an interaction rather than a task, we push the employee toward relational context, where entitlement and contribution are most visible.

The options are calibrated so that entitlement is not obviously "wrong." "I received something — support, credit, or resources" is a normal, legitimate experience. The tree's job is not to shame the person who chooses it, but to follow up with questions that make the *orientation* behind it visible. The hardest question — "Was there a moment today where you could have contributed something and chose not to?" — is the tree's most direct confrontation, placed late enough in the axis that the employee has had time to settle into honesty.

The recognition question ("Did anyone notice?") was included after testing, because it revealed a meaningful split within contribution-oriented employees: those who needed recognition and those who didn't. This distinction changes the reflection meaningfully — "giving without needing it seen" is a qualitatively different act than "giving and hoping to be seen," and treating them the same would be dishonest.

**Psychological grounding:** Campbell et al. (2004) on psychological entitlement as a stable trait; Organ (1988) on organizational citizenship behavior as discretionary and non-compensated.

---

### Axis 3 — Radius (Self-Centric ↔ Altrocentric)

The opening question on radius was the one I tested most aggressively, because "who came to mind?" is more revealing than "how wide is your concern?" The progression of options — from "just me" to "the customer" — maps Maslow's hierarchy of transcendence. Crucially, "just me" is not coded as wrong. Sometimes focused self-attention is professionally correct. The follow-up question for that branch then gently asks: was anyone carrying something you didn't see?

The team-oriented branch has a subtle second question: *was someone within the team carrying more than others?* This is Batson's (2011) perspective-taking operationalized: not "did you think about people?" but "did you individuate someone enough to see their specific experience?" A team can be a collective abstraction. The harder move is to notice one person.

The "colleague/customer first" branch is treated as the widest radius — and the follow-up question is about action, not just awareness: *did you do anything to make it better?* Noticing without acting gets a different reflection than acting, but both are honored. The goal of Axis 3 is to expand the frame, not to guilt the employee into performative altruism.

**Psychological grounding:** Maslow (1969, *The Farther Reaches of Human Nature*) on self-transcendence as distinct from self-actualization; Batson (2011, *Altruism in Humans*) on perspective-taking as a learned, cognitive practice.

---

## How I Designed the Branching

The tree uses a **signal accumulation model** rather than a binary classification. Each question node tags one or two signals (e.g., `axis1:internal`, `axis2:entitlement`). Decision nodes route based on the *answer to the most recent question*, not a running score — which keeps the logic auditable and simple, while still allowing the summary to synthesize across all three axes.

**Key trade-offs made:**

1. **Depth vs. coverage.** I chose to go deeper on Axis 1 (three question nodes on the internal path) and slightly shallower on Axis 3. The reasoning: Axis 1 is the hardest for employees to self-assess honestly, so it needed more runway. Axis 3, by contrast, benefits from the foundation the first two axes built — by the time the employee reaches "who was in your story today?", they're already in a reflective mode.

2. **No "wrong" options.** Every option in the tree is worded to be something a reasonable person might authentically choose. This required multiple revision passes. The instinct when designing these is to make the "bad" option obvious — but that destroys honesty. The test I used: "Would I click this if it were true for me, even if I knew it wasn't the 'good' answer?" If the answer is yes, the option is honest.

3. **Interpolation over generation.** Every reflection uses `{placeholder}` references to the employee's earlier answers rather than generating new text. This means the employee hears their own words reflected back — which is psychologically much more powerful than a generic observation, and also keeps the system fully deterministic.

4. **Bridge nodes as tonal resets.** The two bridge nodes are written to accomplish two things simultaneously: close the previous axis with a transitional sentence, and reframe the axis that follows. The bridge between Axis 1 and 2 — "Agency is about responding. Contribution is about initiating" — is meant to land as insight, not as a segue slide.

---

## What I'd Improve With More Time

1. **Streak and pattern awareness.** The tree currently treats each session independently. With persistent state (stored server-side), the summary could reference patterns across multiple days: "This is the third time this week you've described the day as stormy. Let's look at that." This transforms the tool from a daily snapshot into a longitudinal mirror.

2. **Finer-grained signal resolution.** The current axis scoring is binary (internal/external, contribution/entitlement). A three-point scale per question would allow more nuanced summaries — distinguishing someone who *strongly* leans external from someone who is genuinely balanced.

3. **Tone variation by day-of-week.** Monday reflections are different from Friday reflections. The START and bridge nodes could have variants that acknowledge the position in the week — not to change the questions, but to acknowledge the human context.

4. **Micro-commitment close.** The summary currently asks three open questions. A stronger close would have the employee pick *one* commitment for tomorrow — a specific, behaviorally concrete action. That transforms reflection into intention, and intention is more likely to transfer into action (implementation intention research, Gollwitzer 1999).

5. **Qualitative trap detection.** Some employees will pattern-match and click the "virtuous" option consistently. A future version could detect statistical regularity (e.g., always choosing the first option, always clicking internal locus) and gently surface it: "You've said you adapt on the fly three days in a row. Tell me about a time recently where that wasn't true." This requires session history but keeps the system deterministic.

---

*Total nodes: 43 | Question nodes: 14 | Decision nodes: 11 | Reflection nodes: 12 | Bridge nodes: 2 | Summary: 1 | Start/End: 2 | Axes covered: 3*