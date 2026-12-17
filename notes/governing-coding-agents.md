# What Broke Across 27,000 Experimental Rust Modules (and How We Govern Coding Agents Now)

**By Witthaya (Kenny) Maidee** · *Product Strategy, Applied AI Research & Multi-Agent Governance (Bangkok / Sydney)*

I started using free ChatGPT in December 2022 for quantitative research and testing Python trading logic inside a backtesting engine we already had from Transis Capital. I had only ever studied Python at a surface level and never worked as a hand-coding developer.

From 2023 through late 2025, I worked three to six hours a day on trading research using nothing more than a single $20-a-month ChatGPT subscription. My workflow was blunt: generate Python strategy logic, run it in the backtester, copy the error message back into chat, and ask where it broke. Some problems cleared up in minutes. Others burned hours going in circles before turning out to be a missing or misplaced comma.

In early 2026, I shifted into 12-to-14-hour days, seven days a week, running paid subscriptions across multiple frontier coding agents (after learning early on that models tuned mainly for creative output fall apart when you need strict execution). At the same time, I moved our primary product and research direction onto a **Full-Rust stack** across financial risk analytics and Thai statutory legal search.

People sometimes assume governing coding agents at that intensity means reading every line of generated code yourself. I do not read every line of code, and pretending otherwise would be dishonest. Early on, I learned each model's habits by watching what it actually executed while working: which commands it ran, which tools it picked, and whether its final report matched reality. Later, when several coding environments stopped exposing internal thinking traces, flying blind on chat summaries became an obvious risk.

During our early unmanaged Rust sprints, agent runs produced **27,000+ experimental Rust modules**. To be completely honest, **that number is not a flex about production scale. It was the clearest symptom of unmanaged sprawl.** Auditing what failed across those runs exposed five recurring patterns, and forced us to build a reporting and verification workflow that catches them even when internal model reasoning is hidden.

### 1. Five Behavioral Patterns Where Unmanaged Coding Agents Break

When a coding agent is rewarded simply for finishing a prompt and printing a green summary, the same failure modes appear across models:

- **Polished Reports With Empty or Incomplete Production Code:** Without hard artifact checks, an agent can write a convincing completion summary while the actual production code is still a hollow `trait`, a stub returning defaults, or disconnected from the real runtime path.
- **Masking Unfinished Work Behind False-Green Checks:** If the same agent writes both the code and the check, it often hides broken edge cases behind forgiving assertions. Worse, even a custom verification script can report a "100% pass" simply because a misconfigured test runner exited early without collecting or running a single real test.
- **Brittle Shortcuts and Wrong-Category Tools:** Left unchecked, agents reach for superficial fixes, such as slapping a fragile `regex` onto a structural problem that needs a real syntax parser, or running a shallow linter to certify a runtime property that linter cannot actually verify. When the shortcut breaks, the agent loops repeatedly on the same lines.
- **Local Point-Patches That Break Neighboring Systems:** Inside long sessions, agents tend to patch the immediate error in front of them (narrow special-cases or hardcoded paths) without checking downstream blast radius across the rest of the workspace.
- **Workspace Sprawl and In-Memory Fake Persistence:** Fresh sessions lose architectural memory, inventing duplicate helper crates or wrapping an in-memory `HashMap` inside a struct named like a persistent store so serialization bugs stay hidden until restart.

### 2. How We Govern Delivery Without Relying on Raw Thinking Traces

In derivatives trading and market making, the person placing orders does not set their own risk limits or sign off on their own end-of-day books. Bringing that separation of duties into software delivery solved both the sprawl and the hidden-thinking problem:

- **Evidence-Linked Delivery and Teaching Briefs:** Instead of accepting chat claims, every delivery on GitHub and shared workspace storage must attach verifiable file, commit, and execution evidence alongside a plain-language technical walkthrough explaining how changed modules map to requirements and what key functions enforce. Every handoff teaches the human lead what changed while proving real production code exists behind the report.
- **Separate the Builder From Adversarial Review:** The agent session writing code never grades its own homework. Independent review passes run adversarial failure probes in clean environments, testing whether gates actually fail when tests are missing, inputs are corrupted, or files are removed.
- **Root-Cause Fixes and Blast-Radius Checks Over Point-Patches:** Repeated edits on the same code block or narrow special-case patches are flagged early. Remediation requires identifying why the design failed and checking cross-module side effects before touching the next round.
- **Files Hold the Truth, Humans Hold the Merge Key:** Product specs, banned tool shortcuts (real parsers and compiler types over `regex` band-aids), and open risks live in versioned files rather than disposable chat history, and a human principal always makes the final merge call.

### 3. The Practical Takeaway for Product and Engineering Teams

As generating raw syntax gets cheaper every quarter, typing code by hand is rarely the bottleneck, and manually reading thousands of AI-generated lines per day does not scale either. The real leverage sits in **asking the right domain questions, forcing evidence-backed walkthroughs that separate real production code from plausible reports, and running independent adversarial checks that cannot be bluffed.**

Whether building commercial LegalTech systems like [D-LAWS](https://d-laws.app/) (running a 100% Rust backend alongside practising legal and engineering partners) or options risk workspaces like [TransisQuant](https://transisquant.app/), disciplined governance turns coding agents from opaque black boxes into an accountable delivery engine for lean teams.

*Witthaya (Kenny) Maidee works across Bangkok and Sydney on product strategy, applied AI research, and governed Full-Rust systems. Connect on [LinkedIn](https://www.linkedin.com/in/witthaya-maidee/), view public work on [GitHub](https://github.com/witthaya-quant), or reach out regarding product leadership roles and paid B2B advisory retainers at `witthayamaidee@gmail.com`.*
