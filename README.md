# design-skills

A vendored marketplace of third-party design skill libraries for **Claude** (Claude Code, claude.ai)
and **Codex**. Each library is one plugin, copied unmodified from its upstream repo at the commit shown.

| Plugin | Skills | Upstream | Contents |
|---|---|---|---|
| `mengto` | 233 | [mengto/skills](https://github.com/mengto/skills) @ [`93b6c19`](https://github.com/mengto/skills/commit/93b6c196a1c0511128a82be7d23ed25f0e7a1d6b) | Scroll storytelling, motion, UI prompting, web design, 3D, illustration, media and web-game skills. |
| `emil-kowalski` | 20 | [emilkowalski/skills](https://github.com/emilkowalski/skills) @ [`64eb3de`](https://github.com/emilkowalski/skills/commit/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c) | Design engineering, animation (animate, vocabulary, performance, review), Apple design, gestures and prototyping. |
| `elaya-ai-design` | 2 | [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) @ [`456d9e0`](https://github.com/elayadesign/ai-design-skills/commit/456d9e0d3e2d84c748bb143c6ca3d90c45e16213) | Landing-page design and Figma designer skills. |
| `elaya-redesign` | 1 | [elayadesign/redesign-skill](https://github.com/elayadesign/redesign-skill) @ [`7df13f6`](https://github.com/elayadesign/redesign-skill/commit/7df13f6a289f4a7f91c5fe3efd70f51fd584ec28) | Redesign existing projects without losing brand or content. |
| `thecsiz-tastemaker` | 1 | [Thecsiz/tastemaker](https://github.com/Thecsiz/tastemaker) @ [`e39f724`](https://github.com/Thecsiz/tastemaker/commit/e39f724b0596e73931ab2884c812d945f4bb0cbc) | Design-critique skill backed by a taste knowledge base (MIT code, CC BY 4.0 knowledge base). |
| `pro-design-critique` | 2 | [jodybrewster/pro-dev-skillset](https://github.com/jodybrewster/pro-dev-skillset) @ [`d23bfa6`](https://github.com/jodybrewster/pro-dev-skillset/commit/d23bfa691e053e801759df30584d093cdfe04bb1) | Screen critique and perception-law based design review (from the pro-design plugin). |
| `cook` | 1 | [Leonxlnx/cook](https://github.com/Leonxlnx/cook) @ [`b23cac6`](https://github.com/Leonxlnx/cook/commit/b23cac6fd9439dfddcab61b14808e7bf72549b46) | Cook skill by Leonxlnx. |
| `taste-skill` | 1 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) @ [`952435f`](https://github.com/Leonxlnx/taste-skill/commit/952435f63acece7d2fcb4b4d3c1786c1c43603e0) | design-taste-frontend: professional company websites without generic AI patterns, checked in a real browser. |
| `hallmark` | 1 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) @ [`04977e1`](https://github.com/Nutlope/hallmark/commit/04977e15f3dfd6ee4b74c887dac3eb52665d6c92) | Design skill that refuses to look AI-generated: 50 themes, sloplint checks and browser renders. |
| `solution-research` | 1 | [alo-exp/silver-bullet](https://github.com/alo-exp/silver-bullet) @ [`ad1d071`](https://github.com/alo-exp/silver-bullet/commit/ad1d071a3766c97a7b6c916e16f2e467b2a4a1d7) | Landscape research and rigorous comparison of candidate solutions: discovery ledger, evidence-quoted feature matrix, rubric scores, licence and maturity gates, best-of combinations. Candidate skill from `skills/candidates/solution-research` (not yet committed upstream; vendored from the working tree). |

## Licensing

Every skill remains the work of its upstream author. Each plugin folder carries the upstream
license file(s): MIT for all libraries, plus CC BY 4.0 for the Tastemaker knowledge base
(`plugins/thecsiz-tastemaker/skills/tastemaker/kb/`, "Tastemaker by Jason Csizmadi, licensed under CC BY 4.0").
This repository only repackages them.

## Install

**Claude Code**

```
/plugin marketplace add alo-exp/design-skills
/plugin install emil-kowalski@design-skills
```

**claude.ai**: Customize → Plugins → Add → Add marketplace → Add from a repository → `alo-exp/design-skills`.

**Codex**

```
codex plugin marketplace add alo-exp/design-skills
codex plugin add emil-kowalski@design-skills
```

## Notes

- `taste-skill` is vendored because the upstream repo has no `.claude-plugin/plugin.json`, which claude.ai
  requires. Its SKILL.md declares a Claude Code Stop hook (a browser finish gate); claude.ai ignores it.

- `mengto` includes Meng To's personal workflow skills. `workflow-ship-change` treats pushing to `main`
  as pre-authorized; review it before relying on it.
- To update a library, re-copy its skills from upstream into `plugins/<name>/skills/` and bump the
  version in both plugin manifests.
