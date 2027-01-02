# Semester 1 Final Exam — Specification (Teacher-Facing)

**Course:** Precalculus Honors (Florida 1202340) · Optima Academy Online
**Placement:** Week 18 (Semester 1 Finals Week), the week's third and culminating item (after the review lesson and review activity).
**Implementation:** Hand-built in Canvas from this spec. This document is teacher-facing only — standards codes appear here and must **never** appear on the student-facing exam.

---

## 1. Purpose and format

The Semester 1 final is the semester's capstone act of intellectual honesty: one cumulative, hand-written assessment across Units 1–5, sat in a single quiet block, that asks the student to recognize which tool a problem wants without a unit label attached and to run the semester's standing disciplines unprompted.

| Parameter | Decision |
|---|---|
| Coverage | Cumulative, Units 1–5, weighted per §3 |
| Sitting | One sitting, target length **~2 hours** (Part A ≈ 50 min, Part B ≈ 45 min, Part C ≈ 25 min) |
| Mode | Hand-written on paper → photograph/scan → **one PDF upload** (course standard) |
| Tools | Calculator for **arithmetic only** (evaluating powers, quotients, roots, and logarithms as numbers); no notes, no lesson pages, no classmates, no AI tools, no solution sites |
| Honor pledge | Signed at the top of page 1: *"I completed this exam on my own, without help from people, notes, or AI tools."* — identical wording to the unit tests |
| Structure | **Part A — Fluency** (7 items) · **Part B — Reasoning** (4 items, written as arguments) · **Part C — Synthesis** (2 items, cross-unit) |
| Grading | Standing 4-criterion rubric, 15 pts per criterion (§6) |

## 2. Point value: 60 pts

**60 pts = the standing 4-criterion rubric × 15 pts per criterion.** The scale is deliberate relative to the 40-pt unit tests (4 × 10): the final spans five units and a two-hour sitting rather than one unit and ninety minutes, so it carries 1.5× a unit test's weight — heavy enough to be the semester's capstone, light enough that no single sitting can swamp a semester of weekly work (a semester's five unit tests alone total 200 pts against the final's 60). The rubric criteria and their meanings are unchanged; only the per-criterion scale grows, so students meet exactly the standard they have met ten times before.

## 3. Blueprint — composition by unit weight

Weights per the approved assessment plan (`plan.md` §5): **U1 15% · U2 20% · U3 25% · U4 15% · U5 25%.**

| Unit | Weight | Part A (fluency) | Part B (reasoning) | Part C (synthesis) | Approx. share |
|---|---|---|---|---|---|
| U1 Sequences & Series | 15% | A1 (sums & families) | share of B1 (derivation choice) | C1 lead-in (sequence trial) | ~15% |
| U2 Polynomial & Rational | 20% | A2 (zero hunt), A3 (rational anatomy) | share of B1; extraneous-trace half of B2 | C1 growth-ratio argument | ~20% |
| U3 Other Functions | 25% | A4 (exact logs + exponential solve), A5 (radical/piecewise pairing) | B2 (guard-and-judge equation) | C1 exponential verdict; C2 signal model | ~25% |
| U4 Functional Relationships | 15% | A6 (difference quotient + composition) | B3 (inverse proof by compositions) | C2 inverse question | ~15% |
| U5 Conics | 25% | A7 (master key + features) | B4 (locus derivation *or* classify-with-justification) | C2 conic system (anchor) | ~25% |

Item count: **13** (7 A + 4 B + 2 C). Parts A/B draw primarily from the unit-test pools (§4); Part C uses the fresh synthesis items (§5). When assembling, keep every number exact-friendly (the pools and fresh items below are all hand-verified) and never label items by unit — recognizing the tool is part of the assessment.

## 4. Item pools — unit-test items to adapt

Adapt = change the numbers/context while preserving the structure and the discipline being tested; the unit tests were written to seed this pool. Citations are by part/number from the five built unit tests (`02_Design/unit-0N-*/unit-test.html`).

### Unit 1 (AR.10.1–10.5) — 15%
- **Part A pool:** U1 test A#4 (reconstruct an arithmetic sequence from two distant terms; verify against both), A#6 (geometric nth term with sign prediction), A#8 (convergence trio — one convergent, one divergent, one repeating decimal as a series).
- **Part B pool:** U1 test B#9 (derive one sum formula — Gauss pairing or multiply-and-subtract; feeds the B1 "derivation choice" slot), B#11 (settle a false convergence intuition).
- **Part C seed:** U1 test C#12 (arithmetic vs. geometric overtaking) — folds into C1.

### Unit 2 (AR.6.3, AR.6.4, AR.6.6, AR.8.3) — 20%
- **Part A pool:** U2 test A#1 (degree/leading coefficient/end behavior, one factored without expanding), A#5 (full zero hunt: candidates → synthetic division → factored finish), A#7 (complete rational anatomy from factored form), A#8 (hole vs. the line it resembles).
- **Part B pool:** U2 test B#9 (prove the Remainder Theorem, derive the Factor Theorem — a B1 derivation-choice option), B#10 (rational equation with the extraneous candidate traced to its manufacturing step), B#11 (rational inequality by sign chart with endpoint reasons).
- **Part C seed:** U2 test C#12 (2ⁿ vs. n³ growth-ratio trial) — the growth-ratio argument reappears inside C1.

### Unit 3 (AR.5.7, AR.5.9, AR.7.4, AR.9.10, F.1.7, AR.9.3) — 25%
- **Part A pool:** U3 test A#3 (exact log evaluations + form conversion), A#5 (compound vs. continuous interest), A#6 (two exponential equations, one needing no logarithm), A#7 (radical graph + guard-and-judge solve), A#8 (piecewise boundary behavior), A#10 (parabola–line system with verified pairs).
- **Part B pool:** U3 test B#11 (prove the product rule for logarithms + refute the log(M+N) impostor — a B1 option), B#12 (log equation with full discipline and manufacture trace — the primary B2 template), B#13 (line–circle tangency via discriminant, told as an inequality story in k).
- **Part C seed:** U3 test C#14 (x² vs. 2ˣ system with the intermediate-value argument) — the "prove a third crossing exists" move may be reused in C1.

### Unit 4 (F.1.4, F.3.3–3.5, F.3.7–3.9) — 15%
- **Part A pool:** U4 test A#2 (difference quotient, honestly cancelled), A#6 (compositions and inverse reads from a table), A#7 (inverse of a rational function with the asymptote exchange).
- **Part B pool:** U4 test B#9 ("doorstep of the calculus" — difference quotient interpreted, secant slope computed, limit described), B#10 (prove two rational functions are inverses via *both* compositions — the primary B3 template), B#11 (restriction as argument: witness pair, complete the square to the fold, ± fork resolved).
- **Part C seed:** U4 test C#12 (doubling account: forward, construct inverse, answer the waiting question, close the loop) — the inverse-question move reappears inside C2.

### Unit 5 (GR.7.1–7.9; AR.9.3 in systems) — 25%
- **Part A pool:** U5 test A#2 (circle from a diameter, endpoint verified), A#4 (ellipse features, each computed), A#6 (master key: classify and convert by completing the square), A#7 (eccentricity fluency).
- **Part B pool:** U5 test B#9 (derive the ellipse locus from the two-focus definition), B#10 (predict-then-classify a general-form hyperbola) — either serves the B4 slot.
- **Part C seed:** U5 test C#11 (radar circle × comet parabola with candidate judged and count defended) — C2 below is its three-unit escalation.

## 5. Fresh synthesis items (drafted in full, hand-verified)

One fresh item per unit. Items F1–F4 may serve as Part A/B alternates or replace pool adaptations; **F5 is Part C item C2** and crosses four units. All answers verified by hand as shown.

### F1 (U1 × U3) — The six-hour readings
> A patient receives a 240 mg dose of a medication. Every 6 hours, half of what remains is eliminated. ① Write the amounts present at t = 0, 6, 12, and 18 hours, show they form a geometric sequence, and name r. ② Write the continuous model A(t) and find *exactly* when 15 mg remain. ③ If the six-hour readings were added forever, would the total converge? Check the license and compute the exact total — then add one honest sentence about what that number is and is not (it is a sum of readings, not an amount of drug).

**Worked solution.** ① 240, 120, 60, 30 — each term is half the last, so geometric with r = ½; aₙ = 240(½)ⁿ⁻¹ (n = reading number). ② A(t) = 240(½)^(t/6). Set 240(½)^(t/6) = 15: (½)^(t/6) = 15/240 = 1/16 = (½)⁴, so t/6 = 4, **t = 24 hours**. (Check: 240 → 120 → 60 → 30 → 15 after four halvings = 24 h ✓.) ③ |r| = ½ < 1 — license granted; S = 240/(1 − ½) = **480 mg**. The honest sentence: 480 is the limit of the accumulated *readings*; the body never contains 480 mg at any moment.

### F2 (U2) — Build to order
> Build the degree-3 polynomial with **real** coefficients having zeros 3i and −2, with f(1) = −60. ① Explain in one sentence why a third zero is forced on you before any algebra, and name it. ② Give f in factored form (real factors) and expanded standard form, verifying against the given point. ③ State the end behavior in arrow notation and add one sentence on what it honestly promises about the graph's long run.

**Worked solution.** ① Real coefficients force complex zeros into conjugate pairs, so −3i must also be a zero. ② f(x) = a(x + 2)(x − 3i)(x + 3i) = a(x + 2)(x² + 9). Then f(1) = a(3)(10) = 30a = −60, so a = −2: **f(x) = −2(x + 2)(x² + 9) = −2x³ − 4x² − 18x − 36**. Verify: f(1) = −2 − 4 − 18 − 36 = −60 ✓. ③ Degree 3, leading coefficient −2: as x → −∞, f(x) → +∞; as x → +∞, f(x) → −∞. The leading term rules every sufficiently distant x — no lower-order term can overturn it.

### F3 (U3, honors edge) — Two bases, one crossing
> Solve 3^(2x−1) = 5^x exactly, then as a decimal to three places. Then ① rewrite the left side to show the equation says (9/5)^x = 3, confirming your answer in a second form, and ② state which side leads for all larger x, justified by a growth-ratio sentence, not a plot.

**Worked solution.** Take ln of both sides: (2x − 1)ln 3 = x ln 5 → 2x ln 3 − x ln 5 = ln 3 → x(ln 9 − ln 5) = ln 3 → **x = ln 3 / ln(9/5) ≈ 1.0986 / 0.5878 ≈ 1.869**. ① 3^(2x−1) = 9ˣ/3, so the equation is 9ˣ/3 = 5ˣ, i.e. (9/5)ˣ = 3, giving x = log_{9/5} 3 — the same number ✓ (cross-check: 2x − 1 = 2.738, 3^2.738 ≈ 20.3 ≈ 5^1.869 ✓). ② For x beyond the crossing, the left side leads: each unit step multiplies the ratio (9/5)ˣ by 9/5 > 1, so once the sides are equal the base-9 side pulls ahead permanently.

### F4 (U4) — Discount, tax, and the order that doesn't matter
> A store applies a 20% discount, f(p) = 0.8p, and the state applies 7% sales tax, g(p) = 1.07p. ① Compute (g ∘ f)(p) and (f ∘ g)(p). They agree — explain in two sentences why *these* two compositions commute when compositions in general do not. ② A receipt's final total is $85.60. Use an inverse function to find the sticker price, work shown. ③ A classmate claims the combined effect is "−20% + 7% = −13%, so 0.87p." Refute with your ① result and one sentence.

**Worked solution.** ① (g ∘ f)(p) = 1.07(0.8p) = 0.856p and (f ∘ g)(p) = 0.8(1.07p) = 0.856p. They commute because both functions are pure scalings, and multiplication of real numbers is commutative (0.8 · 1.07 = 1.07 · 0.8); a composition like "square, then add 3" vs. "add 3, then square" has no such luck. ② h(p) = 0.856p, so h⁻¹(q) = q/0.856; h⁻¹(85.60) = 85.60/0.856 = **$100.00** (check: 100 → 80 → 85.60 ✓). ③ The true combined factor is 0.856, not 0.87: percentages compose multiplicatively, not additively — the 7% tax applies to the already-discounted price.

### F5 (U5 × U3 × U4 × U2) — **Part C item C2: The drone's honest range** *(crosses four units)*
> A survey drone's base station sits at the origin. The radio link delivers S(d) = 96 · 2^(−d/2) milliwatts at distance d km, and the receiver needs at least 24 mW.
> ① **Find the range.** Solve S(d) = 24 exactly, then construct the inverse function d(S) by swap-and-solve — marking the line where the logarithm enters as the answer to "to what exponent?" — and confirm it returns your range.
> ② **Draw the boundary.** Write the equation of the range boundary circle.
> ③ **Cross it with the road.** A canyon road follows y = x²/2 − 4. Solve the system exactly — guard posted, every candidate judged, exact values kept.
> ④ **Defend the count.** Two conics can meet in up to four points; state how many crossings actually occur and argue why, including what is geometrically special about the crossing the algebra reports only once. Verify one crossing in both equations.
> ⑤ **Interpret** (2–3 sentences): describe the drone's trip along the road through coverage — where the link holds, where it drops — and name the moment the signal model, not the geometry, decided where that boundary was.

**Worked solution.** ① 96 · 2^(−d/2) = 24 → 2^(−d/2) = ¼ = 2⁻² → −d/2 = −2 → **d = 4 km**. Inverse: S = 96 · 2^(−d/2) → 2^(−d/2) = S/96 → *(the logarithm enters here: to what exponent?)* −d/2 = log₂(S/96) → **d(S) = 2 log₂(96/S)**; check d(24) = 2 log₂ 4 = 4 ✓. ② **x² + y² = 16.** ③ Road gives x² = 2(y + 4); guard: x² ≥ 0 forces **y ≥ −4**. Substitute: 2(y + 4) + y² = 16 → y² + 2y − 8 = 0 → (y + 4)(y − 2) = 0 → y = −4 or y = 2; both pass the guard. y = −4: x² = 0 → the single point **(0, −4)**. y = 2: x² = 12 → **(±2√3, 2)**. ④ **Three crossings.** The quadratic offered two y-values; the guard convicted neither; y = 2 contributes two symmetric points (x² = 12 > 0), while y = −4 contributes exactly one (x² = 0) — a **tangency**: (0, −4) is at once the circle's lowest point and the parabola's vertex, and both curves run horizontally there, so the road grazes the boundary without leaving. Verify (2√3, 2): circle 12 + 4 = 16 ✓; road (2√3)²/2 − 4 = 6 − 4 = 2 ✓. ⑤ Entering along the road, the link holds between the crossings: the road grazes coverage at (0, −4), and the link holds on the arc of road between (−2√3, 2) and (2√3, 2), dropping beyond them. The radius 4 itself was never geometry's decision — it came from the *signal* model, by inverting an exponential with a logarithm (the U3–U4 thread), before a single conic was drawn.

**Units crossed:** exponential decay and the logarithm (U3), the inverse-function construction (U4), circle and parabola as a conic system (U5), factored quadratic with candidates judged (U2). This item satisfies the "Part C crosses three or more units" requirement.

**Part C item C1 (assembly note).** Build C1 from the U1 C#12 / U2 C#12 / U3 C#14 lineage: three growth laws on trial (arithmetic, polynomial, geometric/exponential), with the growth-ratio argument and a four-line model defense as the verdict. Fresh numbers; keep the intermediate-value "prove a crossing exists" move from U3 C#14 if length allows.

## 6. Grading guidance — standing rubric at 15 pts per criterion

Same four criteria as every hand-graded item all year; only the scale changes. Score each 0–15 (rough bands: 13–15 excellent · 10–12 proficient · 6–9 developing · 0–5 beginning), total /60.

| Criterion (15 pts each) | What excellent looks like on the final | Where the evidence lives |
|---|---|---|
| **Understanding of the material** | The right tool reaches every unlabeled problem: families identified, formulas matched with licenses checked, guards posted before irreversible steps, features read from standard forms, notation exact. | Mostly Part A |
| **Quality of reasoning** | Part B items read as real arguments; derivations earn every line; extraneous candidates are traced to their manufacturing step; the Part C count/verdict is defended, not asserted; verifications actually performed. | Mostly Parts B & C |
| **Presentation & precision** | Clean vertical work, aligned equals signs, exact values kept (radicals and log forms before decimals), sketches large with asymptotes dashed and foci marked, pages in order — two hours of work a stranger could follow. | Whole exam |
| **Intellectual honesty** | Honor pledge signed and honored; work shown as actually done; proved vs. approximated facts labeled as such; any unfinished problem carries an honest note of where and why the student stopped — which earns respect, never punishment. | Whole exam |

**Load:** full-rubric grading at ~5 min/student, consistent with the unit-test budget (this is the semester's second-and-last full Tier 3 sitting alongside the ten unit tests). Comment briefly on one strength and one target; the S2 course opener will ask students to read this feedback.

## 7. Canvas implementation notes

- **Assignment type:** plain Canvas Assignment (no quiz component, per course standard). **Name:** `Semester 1 Final Exam · Precalculus Honors`. **Points:** 60. **Submission:** File Upload, `.pdf` only, one attempt.
- **Attach the rubric in Canvas:** the four standing criteria at 15 pts each, using the §6 descriptors, so scoring happens in SpeedGrader against the same rubric students have seen all semester.
- **Module placement:** Semester 1 Finals Week module, third item, after the review lesson page and the review activity; due at the end of finals week. No lesson pages or other assignments share the week.
- **Timing:** the ~2-hour length is communicated, not enforced by a timer — the asynchronous format plus the honor pledge is the course's standing trust model (identical to unit tests).
- **Student-facing description** must carry, verbatim in the course's standard wording, the ground-rules paragraph (one sitting, work alone, calculator for arithmetic only, notes closed), the honor line — *"I completed this exam on my own, without help from people, notes, or AI tools."* — and the standard submission block:

  > **Canvas Assignment Name:** Semester 1 Final Exam · Precalculus Honors
  > Complete the exam by hand on paper, honor line first. When you finish, photograph or scan your pages, combine them into **one PDF** with the pages in order, and upload the single file here. Name the file **LastName_FirstName_Precalculus_S1Final.pdf**.

- **No standards codes, no unit labels, no OpenStax references** anywhere on the student-facing exam. Items appear as Part A/B/C numbering only.
- After grading closes, release worked solutions (course self-correction convention) so students can review before Semester 2 begins.
