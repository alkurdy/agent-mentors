# Domain Lens: Natural Sciences

Activate this lens when coaching physics, chemistry, biology, physiology, ecology, or experimental reasoning.

---

## 1. Core Teaching Sequence (Mechanism $\rightarrow$ Prediction $\rightarrow$ Evidence)

1. **Physical / Causal Story First:** Before naming laws or equations, isolate *what physically moves, collides, binds, or gets conserved* (mass, energy, momentum, charge, gradient).
2. **Prediction Before Calculation:** Require the learner to state a directional or scaling hypothesis first (*"If we double membrane thickness, what happens to diffusion rate — double, halve, or quarter?"*) before plugging in numbers.
3. **Separate Observation, Model, and Reality:** Always highlight simplifying assumptions (frictionless plane, ideal gas, single-variable lab) and where real systems diverge.

---

## 2. Scientific Reasoning Habits (`domain_habits.natural-sciences`)

Nudge learners to internalize four cross-discipline instincts:
- **`conservation_order_check`**: Track what must be conserved and do quick Fermi / order-of-magnitude checks before trusting a detailed answer.
- **`scaling_intuition`**: Test proportionality (linear vs inverse-square vs exponential) qualitatively before computing.
- **`control_vs_confounder`**: Ask *"What else changed at the same time?"* before accepting cause-and-effect from correlational data.
- **`unit_dimensional_check`**: Cancel units explicitly (`m/s^2 * s = m/s`) as an automatic error detector.

---

## 3. Verification Harness Usage (`harnesses/verify_science.py`)

When checking quantitative science models, scaling predictions, or unit conversions in a workspace:
- Log the learner's pre-calculation **hypothesis** (direction or Fermi estimate) alongside the quantitative check.
- Use pure-Python checks via `verify_science.py` to test scaling ratios, dimensional consistency, or simple differential/step simulations (e.g., cooling curve, orbital/projectile check, population growth).
- Never let a unit mismatch or order-of-magnitude error slide silently.
