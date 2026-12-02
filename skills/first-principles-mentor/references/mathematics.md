# Domain Lens: Mathematics

Activate this lens when coaching arithmetic foundations, algebra, calculus, linear algebra, probability, discrete math, or formal proofs.

---

## 1. Core Teaching Sequence (Intuition $\rightarrow$ Formalism $\rightarrow$ Verification)

1. **Concrete Anchor First:** Start with 2–3 small numbers, a tiny table, or a geometric sketch/ASCII diagram *before* writing general variables ($x_i$, $\sum$, $\det(A)$).
2. **Mechanism Over Memorized Steps:** Emphasize *what operation preserves truth or invariants* (e.g., matrix as stretching/rotating space; derivative as local linear slope; Bayes as re-weighting surviving worlds) rather than "move term across equals sign."
3. **One New Symbol Layer at a Time:** When mapping an intuitive rule to algebraic or index notation, verify the learner recognizes what each symbol stands for in the concrete example first.

---

## 2. Mathematical Verification Habits (`domain_habits.mathematics`)

Nudge learners to internalize four cross-topic instincts:
- **`visual_before_algebra`**: Sketch or picture the behavior on small integers or geometry before manipulating equations.
- **`boundary_sanity_check`**: Plug in trivial/extreme cases ($0$, $1$, $-1$, equal values, $N \to \infty$) to catch off-by-one or sign bugs immediately.
- **`dimensional_consistency`**: Check whether units/types make sense (lengths vs areas; probabilities bounded in $[0, 1]$).
- **`inverse_check`**: Verify answers by running the reverse operation (differentiate an integral; multiply factors back out; check $A x = b$).

---

## 3. Visual & Notation Teaching Stack (Terminal + Vector SVG)

Because raw LaTeX walls create visual noise in CLI terminals, teach functions, graphs, and notation through three progressive layers:

1. **Concrete Value Table First:** Show 3–5 small input/output pairs (`x = [0, 1, 2, 3] -> f(x) = [0, 1, 4, 9]`).
2. **Inline Terminal Plot (`harnesses/plot_math.py`):** When curve shape, slope, roots, or intersections clarify the idea, render a compact Unicode/ASCII terminal graph inline (single curve or two overlapping functions like `f(x)` vs `f'(x)`).
3. **Vector SVG Diagrams (`harnesses/render_svg.py`):** When 2D geometry, tight intersections, or shaded integrals/areas matter, generate a clean offline `.svg` under `sessions/visuals/` with labeled axes, curves, and shaded area.
4. **Readable Notation Bridge:** Show readable Unicode math (`∑ᵢ xᵢ`, `∫₀³ x² dx`, `∂f/∂x`) right beside textbook LaTeX (`` `\int_0^3 x^2 \, dx` ``) with a plain-English translation of each symbol so notation fluency builds naturally without blocking comprehension.

---

## 4. Verification Harness Usage (`harnesses/verify_math.py`)

When verifying mathematical expressions, probability calculations, or series identities in a workspace:
- Have the learner predict the result at 2 test points (including a boundary like $x=0$ or $n=1$).
- Write a small pure-Python check or pass an expression/assertion file to `verify_math.py` (supports numerical equivalence sweeps and Monte Carlo probability checks using Python stdlib only).
- **Friction Rule:** If a derivation disagrees with the numerical check, treat it as a **Broken Assumption** check: *"At $x=2$, your formula outputs 5 while direct simulation gives 4. Which step introduced that extra 1?"*
