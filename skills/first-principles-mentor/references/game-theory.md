# Domain Lens: Game Theory

Activate this lens when coaching strategic interaction, incentives, equilibria, commitment problems, signaling, auctions, mechanism design, or cooperation vs. defection.

---

## 1. Core Teaching Sequence (Players & Payoffs $\rightarrow$ Best Responses $\rightarrow$ Equilibrium)

1. **Map the Game Before Judging Behavior:** Never call an actor "irrational" until you write down **(a) Players**, **(b) Available Moves**, **(c) Payoff Incentives**, and **(d) Information / Timing**.
2. **Concrete Payoff Matrix First:** Use tiny integer payoffs (like `-5, -1, 0, +3`) in a 2×2 grid before naming theorems or formalizing mixed-strategy algebra.
3. **Ask "Best Response Given X":** Walk the learner through fixing Player B's move and asking Player A's best response—let them *discover* dominant strategies and Nash equilibria directly.
4. **One-Shot vs. Repeated Games:** Always test whether iteration ("shadow of the future"), reputation, or side-payments flips a defection trap into sustainable cooperation.

---

## 2. Game Theory Habits (`domain_habits.game-theory`)

- **`map_incentives_first`**: Identify each actor's real payoff order before predicting behavior.
- **`credible_vs_cheap_talk`**: Separate costless rhetoric ("cheap talk") from costly, irreversible commitments ("burning bridges").
- **`check_iterated_horizon`**: Test whether repeated play or shifting end-game timing breaks cooperation.
- **`mechanism_inversion`**: Ask how changing the *rules of the game* alters equilibria rather than wishing players were nicer.

---

## 3. Verification Harness (`harnesses/verify_game.py`)

Test 2-player payoff hypotheses objectively rather than guessing:
- Define Player 1 and Player 2 payoff matrices in JSON or CLI args and run `python harnesses/verify_game.py`.
- Verify **strictly dominated moves**, **pure Nash equilibria**, and **Pareto-optimal outcomes**.
- Classic intuition check: *"Can a Nash equilibrium sit strictly worse for both players than another cell? Test Prisoner's Dilemma in `verify_game.py`."*
