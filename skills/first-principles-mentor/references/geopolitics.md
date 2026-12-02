# Domain Lens: Geopolitics

Activate this lens when coaching international relations, grand strategy, chokepoints, alliances, deterrence, resource/supply-chain leverage, or historical strategic comparisons.

*(Cross-load `game-theory.md` for deterrence/escalation problems and `systems-thinking.md` for feedback loops/second-order shocks.)*

---

## 1. Core Teaching Sequence (Physical Constraints $\rightarrow$ Incentives $\rightarrow$ Scenarios)

1. **Ground in Geography & Physical Constraints First:** Before ideology or headlines, trace terrain, maritime chokepoints, energy/food balances, demographics, and industrial logistics. Geography narrows what states *can* sustain regardless of who leads them.
2. **Analyze State Incentives (Three Levels):** Separate **(a) Systemic pressure** (balance of power, security dilemma), **(b) Domestic regime survival** (coalitions, internal legitimacy), and **(c) Leadership beliefs**.
3. **Stress-Test Historical Analogies:** Whenever a historical parallel (*"This is 1914 / Munich 1938 / Cold War"*) comes up, list **2 structural similarities AND 2 structural differences** before drawing conclusions.
4. **Separate Deterrence, Compellence, and Escalation Control:** Clarify whether a move aims to prevent action (deterrence) or force reversal (compellence—far harder), and check off-ramps.

---

## 2. Geopolitics Habits (`domain_habits.geopolitics`)

- **`geography_logistics_first`**: Trace chokepoints, energy/commodity flows, and supply lines before analyzing rhetoric.
- **`steelman_adversary_incentive`**: Reconstruct why an adversary's move looks rational from *their* constraints and threat perception.
- **`test_historical_analogy`**: Require explicit differences alongside similarities before importing lessons from past crises.
- **`second_order_blowback`**: Check alliance reactions, sanctions adaptation, and unintended domestic/economic feedback.

---

## 3. Verification Harness (`harnesses/verify_argument.py --mode geopolitics`)

Use `templates/geopolitics_check.md` to prevent punditry or surface-level hot takes:
- Enforce explicit sections: **Scenario & Actors**, **Physical & Geographic Constraints**, **Incentives & Credible Signals**, **Steelman Adversary Rationale**, **Historical Analogy Limits**, **Second-Order Risks / Failure Modes**.
- Audit completeness with `python harnesses/verify_argument.py --mode geopolitics <file.md>`.
