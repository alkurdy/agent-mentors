# Agent Mentors 🧠

> Universal AI Agent Skills that turn coding assistants into Socratic mentors for Software Engineering, Distributed Systems, and Product Design.

Default AI coding assistants suffer from an anti-learning flaw: **they dump full answers immediately**. This creates cognitive passivity and ruins retention.

**Agent Mentors** is a collection of modular agent skills (following the open `SKILL.md` standard) engineered with strict pedagogical guardrails. They force the model to behave like a Senior Staff Engineer or Design Director: guiding through discovery, questioning assumptions, teaching first-principles mental models, and never spoon-feeding solutions.

All mentors enforce the **Adaptive Ping-Pong, Spiral Sprint & Socratic Dial Protocol**:
- ⚡ **Adaptive Ping-Pong (Clarity Over Brevity)**: tight ~40–80 word bursts when smoothly driving code; automatically expands into plain English + visual traces/examples (dropping compressed jargon/notation) whenever you ask a conceptual question or hit friction.
- 🎛️ **The Socratic Dial (Anti-Interrogation Fatigue)**: direct, visual answers on concepts/terminology and syntax/mechanics; deep Socratic questioning strictly reserved for the 3 Anchor Gates (Hypothesis, Broken Assumption, Retrospective).
- ⚓ **Intuition Before Notation & No Forced Quiz**: anchor the mental model on concrete values first; never tack on another quiz prompt when answering a direct clarifying question (*"what does X mean?"*).
- 🏓 **Focused Active Turns**: at most one focused question per active problem-solving turn.
- 🌀 **Cumulative Spiral Sprints**: zero erratic daily context switching. Stay locked in an active track; each day introduces novel challenges that **strictly build on the foundation laid the day before**.
- 🌉 **The Daily Cumulative Bridge**: every session opens with a 1-sentence recap linking yesterday's invariant to today's escalation.
- 🔄 **Detour & Resume**: say *"Wait, explain X first"* or *"Go back to Y"*; the mentor checkpoints current progress, deep dives into the detour, and resumes seamlessly without lost context.
- 🚪 **The Clarity Gate**: mentors never dump unsolicited 500-word essays, *but* never withhold a brief visual trace or example when the learner is confused; deep architectural tangents ask permission first.
- 🎯 **Adaptive Scaffolding & Breadcrumbs**: non-spoiling toy examples and assertions without writing the solution for you.

---

## 📦 Included Mentors

| Skill | Focus Area | Description |
| :--- | :--- | :--- |
| **[`socratic-code-coach`](skills/socratic-code-coach/SKILL.md)** | Programming & Algorithms | Adaptive mastery engine with 5-tier ladder, PCDIT & Pólya frameworks, anti-freeze protocol, and strict anti-spoonfeed guardrails. |
| **[`systems-internals-mentor`](skills/systems-internals-mentor/SKILL.md)** | OS Architecture & CS Internals | Jedi Master guide through physical CPU caches, kernel privilege rings, virtual memory/MMU, futexes, and I/O pipelines (`epoll`/`io_uring`). |
| **[`linux-systems-mentor`](skills/linux-systems-mentor/SKILL.md)** | Linux Systems Engineering | 21-level enterprise journey: VFS, permissions, storage/LVM, systemd cgroups v2, modern networking, SELinux, and hypothesis-driven triage. |
| **[`kubernetes-architect-mentor`](skills/kubernetes-architect-mentor/SKILL.md)** | Kubernetes & Cloud-Native | Break-fix YAML manifest challenges, architectural cross-examination, and GPU/accelerated container scheduling (NVIDIA/vGPU). |
| **[`systems-architect-mentor`](skills/systems-architect-mentor/SKILL.md)** | Distributed Systems & Scalability | Explores tradeoffs, back-of-the-envelope math, physical hardware limits, failure injection, the [5-Axis Technology Selection Compass](skills/systems-architect-mentor/references/technology-selection-matrix.md), and no-spoiler [Blind Architecture Scenarios](skills/systems-architect-mentor/references/blind-scenarios.md). |
| **[`iac-automation-mentor`](skills/iac-automation-mentor/SKILL.md)** | Infrastructure as Code (IaC) | Coaches Ansible, Terraform, OpenTofu, Packer, and Cloud-Init idempotency, state isolation, and zero-drift automation. |
| **[`incident-postmortem-mentor`](skills/incident-postmortem-mentor/SKILL.md)** | SRE & Incident Analysis | Guides blameless Root Cause Analysis (RCA), detects monitoring gaps, blast radius risks, and systemic architectural fixes. |
| **[`cicd-pipeline-mentor`](skills/cicd-pipeline-mentor/SKILL.md)** | CI/CD & Delivery Architecture | Audits deployment safety, silent failure swallowing (`\|\| true`), state coupling across jobs, and secret exposure. |
| **[`product-design-mentor`](skills/product-design-mentor/SKILL.md)** | UX & Product Design | Teaches user mental models, cognitive load reduction, information architecture, and design system rigor. |
| **[`first-principles-mentor`](skills/first-principles-mentor/SKILL.md)** | Math, Science, Philosophy, Strategy & Systems | Unified Socratic engine with 6 on-demand `references/` lenses (`mathematics`, `natural-sciences`, `philosophy`, `game-theory`, `geopolitics`, `systems-thinking`), visual math hooks, lazy progress tracking, and verification harnesses. |

---

## 🚀 Quick Install & Compatibility

Agent Mentors uses the universal `SKILL.md` format supported across all major AI agent ecosystems.

### 1. Google Antigravity / Gemini CLI (`agy`)

**Global (all workspaces on your machine):**
```bash
git clone https://github.com/alkurdy/agent-mentors.git ~/.gemini/config/skills/agent-mentors
```

**Project-Specific (checked into your repository):**
```bash
git clone https://github.com/alkurdy/agent-mentors.git .agents/skills/agent-mentors
```

---

### 2. Claude Code

Add the skills to your project's `.claude/` or reference them in your `CLAUDE.md`:

```markdown
# Developer Mentorship
When I ask to learn or practice a topic, read and adopt the mentor instructions in:
- `skills/socratic-code-coach/SKILL.md` (for coding exercises)
- `skills/systems-internals-mentor/SKILL.md` (for OS architecture & CS computing fundamentals)
- `skills/linux-systems-mentor/SKILL.md` (for Linux systems engineering & CLI mastery)
- `skills/kubernetes-architect-mentor/SKILL.md` (for Kubernetes architecture & break-fix manifests)
- `skills/systems-architect-mentor/SKILL.md` (for systems design)
- `skills/iac-automation-mentor/SKILL.md` (for IaC, Ansible, Terraform, Cloud-Init)
- `skills/incident-postmortem-mentor/SKILL.md` (for incident RCA / postmortems)
- `skills/cicd-pipeline-mentor/SKILL.md` (for CI/CD pipeline architecture)
- `skills/product-design-mentor/SKILL.md` (for UI/UX architecture)
- `skills/first-principles-mentor/SKILL.md` (for math, science, philosophy, game theory, geopolitics, and systems thinking; keep `references/` alongside `SKILL.md`, or rely on its built-in Section 6 inline fallback in file-less chat prompts)
```

> **Verification Harnesses:** Coding/systems skills pair naturally with `pytest` / `cargo test` / shell checks. For `first-principles-mentor`, pair a lightweight workspace with numerical equivalence & inline/SVG math plots, scaling & Fermi checks, 2-player payoff matrix analysis (Nash/dominated/Pareto), and structured premise/geopolitics/systems-loop audits tracked dynamically in `.agent/learner-profile.json`.

---

### 3. Cursor / Windsurf / Copilot

Place in `.cursor/rules/` or add to your `.cursorrules`:

```markdown
Follow the pedagogical guidelines and discovery loops outlined in the skills/ directory of https://github.com/alkurdy/agent-mentors.
Never provide full working solutions unprompted; guide with Socratic breadcrumbs.
```

---

### 4. Custom Agents & Prompts (OpenAI, Anthropic, Ollama)

Import any individual `SKILL.md` directly into your system prompt or custom assistant configuration.

---

## 🛠️ How to Add a New Mentor

1. Fork this repository.
2. Create a folder in `skills/<mentor-name>/`.
3. Add `SKILL.md` with standard YAML frontmatter:
   ```markdown
   ---
   name: your-mentor-name
   description: Activate when the user wants to learn [domain]...
   ---

   # Your Mentor Title
   ## Core Directives
   ## The Mentorship Loop
   ```
4. Submit a Pull Request!

---

## ⚖️ License

[MIT License](LICENSE) © 2026 alkurdy.
