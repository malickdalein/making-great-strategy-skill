# Making Great Strategy — AI Skill

A coaching skill built on Sørensen & Carroll's *Making Great Strategy: Arguing for Organizational Advantage* (Columbia University Press, 2021).

Once installed, this skill brings the full three-activity framework into your AI as an always-on thinking partner — strategy mapping, logical formalization, and constructive argumentation. It triggers automatically whenever you work on strategy. You don't have to invoke it.

---

## What It Does

Strategy is a logical argument, not a list of priorities or a slide deck. This skill helps you build, stress-test, and communicate that argument — surfacing Basic Implicit Premises (BIPs), testing validity vs. soundness, and running constructive argumentation rather than positional debate.

Built with emerging market founders and executive teams in mind, with specific failure modes for Africa, South Asia, and Southeast Asia contexts.

**Five interaction modes:**
- **Build** — develop your strategy argument from scratch
- **Test** — stress-test an existing argument for BIPs and logical gaps
- **Communicate** — structure the argument for an investor or board
- **Elaborate** — extend the argument into uncertainty scenarios
- **Diagnose** — reverse-engineer why a strategy isn't working

---

## Demo

See the skill in action — a full 12-turn strategy session with Amara Diagnostics (Ghana):

- [Session PDF](demo/amara-strategy-session.pdf) — transcript, facilitator annotations, premise inventory, debrief
- [Interactive Strategy Map](demo/amara-strategy-map.html) — hover nodes for detail, download as PDF

---

## Installation

### Claude (claude.ai)
Settings → Skills → Install from file → upload `making-great-strategy.skill`

### Any AI platform (manual)
Copy the contents of `SKILL.md` into your system prompt. For deeper sessions, also paste `references/framework.md` or `references/stp-context.md` as needed.

### Developers
```bash
git clone https://github.com/malickdalein/making-great-strategy-skill
```
Point your AI platform or agent framework at the `making-great-strategy/` folder.

---

## Skill Structure

```
making-great-strategy/
├── SKILL.md                    ← core skill (triggers, rules, vocabulary)
└── references/
    ├── framework.md            ← deep framework mechanics
    └── stp-context.md          ← emerging market / BTA facilitation layer
```

---

## Updating the Skill

Skills are designed to evolve. Fork the repo and adapt:

- Add your own BIP patterns from real sessions
- Adjust the regional context notes for your market
- Fold in new failure modes as you find them
- Update the STP context as the program develops

Pull requests welcome — the more real session data feeds back into the skill, the stronger it gets.

---

## Credit & Attribution

Framework: Jesper B. Sørensen & Glenn R. Carroll, *Making Great Strategy: Arguing for Organizational Advantage* (Columbia University Press, 2021).

Skill design and STP context layer: built at Stanford Seed in the context of the Seed Transformation Program.

This skill is grounded in publicly available sources. No proprietary Stanford or Seed data was used in its construction.

---

## License

Creative Commons Attribution-NonCommercial 4.0 (CC BY-NC 4.0).

Free for individuals, researchers, cohort companies, and educators. Commercial use requires permission. Stanford Seed program use explicitly permitted.

When adapting: please credit Sørensen & Carroll and link back to this repo.
