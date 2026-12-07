# Agent-Driven Apps

A framework-agnostic agent skill for building products that supervise themselves:
a deterministic product, a human UI and an agent action layer over the same
operations, and a periodic agent loop that tunes and repairs the product on
anomaly — without a platform, a broker, or a feature backlog.

It encodes:

- the split between deterministic product work, agent supervision, and invariants
  that stay in code;
- two surfaces over one action layer (human UI and agent API, same validation and
  permissions);
- UI law for agent-driven apps (object-centric screens, visible charter, journaled
  changes, approvals, no dead controls);
- a charter template (goal, may change, must ask, must never, report);
- a two-tier automation recipe: model-free probe, escalation only on anomaly;
- stop conditions and graduation criteria for a resource broker;
- prior art (CraftOS Agent-App, BuilderIO Agent-Native, Paperclip) and what to
  borrow versus not adopt.

## Install

```sh
git clone https://github.com/NguyenPhan2810/agent-driven-apps.git \
  ~/.config/opencode/skills/agent-driven-apps
```

Skills are discovered from `~/.config/opencode/skills/<id>/SKILL.md`.

## Use

Load the skill when turning a product into an agent-supervised app, or when
deciding whether a new platform layer is actually needed yet. The skill is
guidance; the project's code still enforces its own invariants.

## License

MIT
