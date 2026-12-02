# Domain Lens: General Systems Thinking

Activate this lens when analyzing complex adaptive systems across economics, ecology, organizations, public policy, biology, or human behavior (outside narrow software engineering).

---

## 1. Core Teaching Sequence (Structure $\rightarrow$ Feedback & Delays $\rightarrow$ Leverage)

1. **Draw Stocks, Flows, and Boundaries First:** Distinguish what accumulates over time (**stocks**: water in tub, trust, capital, CO₂) from rates of change (**flows**: inflow/outflow). Confusing a stock with a flow breaks intuition immediately.
2. **Trace Reinforcing vs. Balancing Loops:**
   - **Reinforcing (R):** Amplifies change (compounding, panic spirals, network effects).
   - **Balancing (B):** Resists change toward a goal or limit (thermostat, market saturation, immune response).
3. **Hunt for Information & Material Delays:** Oscillations and overcorrections almost always come from acting on stale feedback while changes are already in transit.
4. **Match Problem Domain to Approach (Cynefin Lens):** Separate clear/complicated cause-and-effect problems (analyze & optimize) from complex adaptive systems (probe carefully, expect emergence, watch unintended adaptation).

---

## 2. Systems Thinking Habits (`domain_habits.systems-thinking`)

- **`stock_flow_separation`**: Distinguish accumulations (levels) from rates before proposing interventions.
- **`loop_and_delay_trace`**: Map at least one reinforcing loop, one balancing loop, and one delay before diagnosing behavior.
- **`goodhart_second_order_check`**: Ask *"How do actors game this metric or route around this rule?"* (second-order unintended consequences).
- **`leverage_point_check`**: Compare weak parameter tweaks (adjusting a number) against high-leverage shifts (information flows, rules/incentives, feedback delays, system goals).

---

## 3. Verification Harness (`harnesses/verify_argument.py --mode systems`)

Use `templates/systems_check.md` to stress-test systems diagnoses:
- Enforce explicit sections: **System Boundary & Behavior**, **Stocks & Flows**, **Feedback Loops & Delays**, **Second-Order Effects / Gaming Risk**, **Candidate Leverage Point**, **Falsifiable Prediction**.
- Audit completeness with `python harnesses/verify_argument.py --mode systems <file.md>`.
