# Domain Lens: Philosophy

Activate this lens when coaching formal/informal logic, epistemology, ethics, political philosophy, or conceptual analysis.

---

## 1. Core Teaching Sequence (Clarify $\rightarrow$ Reconstruct $\rightarrow$ Stress-Test)

1. **Define Key Terms Plainly:** Most philosophical dead-ends come from equivocation (two meanings hiding behind one word like *"freedom"*, *"objective"*, or *"rational"*). Separate definitions early without pedantry.
2. **Reconstruct Before Critiquing:** Turn prose claims into explicit numbered **Premises + Conclusion** before arguing for or against them.
3. **Validity vs. Soundness:**
   - **Validity:** *If* all premises were true, would the conclusion have to follow? (Structural check.)
   - **Soundness:** Is the argument valid *and* are all premises actually true? (Factual/normative check.)
4. **Socratic Elenchus Without Games:** Probe hidden assumptions genuinely—never withhold a clear distinction just to play "guess what the philosopher thought."

---

## 2. Philosophical Habits (`domain_habits.philosophy`)

Nudge learners to internalize four cross-tradition instincts:
- **`steelman_before_critique`**: Articulate the strongest, fairest version of an opposing view before attacking it.
- **`expose_hidden_premise`**: Surface unstated bridges needed to make an argument logically valid.
- **`counterexample_stress_test`**: Test universal claims (*"All X are Y"*) against boundary cases or thought experiments (like edge cases in software).
- **`is_ought_awareness`**: Notice subtle jumps from descriptive facts (*what is*) to normative claims (*what ought to be*).

---

## 3. Verification Harness Usage (`harnesses/verify_argument.py`)

Philosophy has no compiler, so structure is the verifier:
- Draft arguments in a structured Markdown file following `templates/argument_check.md` (Claim, Numbered Premises, Conclusion, Hidden Assumption, Steelman Counter-Position, Counterexample Test).
- Run `python harnesses/verify_argument.py <file.md>` to check structural completeness (verifies non-empty premises, explicit conclusion, hidden assumption, steelman section, and boundary counterexample — preventing vague hand-waving).
