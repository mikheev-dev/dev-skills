# dev-skills

My everyday workflow for coding agents, as five skills for Claude Code: plan a feature, challenge the plan, build it in phases, review the design.

> Early version (0.1). The rules reflect how I like to work, and they will change with use.

## Skills

| Skill | What it does |
|---|---|
| `plan-feature` | 2-3 read-only agents research the code, you make the expensive decisions, one agent writes the plan. Phase 1 is an MVP, each later phase adds one requirement. |
| `plan-critique` | One pass by a fresh critic who asks: what would I have to guess to build this? |
| `run-phase` | A builder subagent works test-first, an independent critic reviews the result, fixes are limited to two rounds. |
| `design-review` | Read-only review of a diff: duplication, mixed responsibilities, missed reuse, over-engineering. At most 5 findings. |
| `python-design` | The Python rules that both the builder and the reviewer follow. |

## Install

```
/plugin marketplace add mikheev-dev/dev-skills
/plugin install dev-skills@dev-skills
```

To update later:

```
/plugin marketplace update dev-skills
```

Or copy the folders from `skills/` into `~/.claude/skills/`.

## Use

A large feature:

```
/dev-skills:plan-feature <what and why, must-haves, what can come later>
/dev-skills:plan-critique docs/plans/<file>.md      # for risky plans
/dev-skills:run-phase docs/plans/<file>.md 1        # then 2, 3, ...
```

A medium task without a plan:

```
/dev-skills:run-phase <task and acceptance criteria>
```

Existing code or a finished branch:

```
/dev-skills:design-review [path or commit range]
```

If you copied the folders instead of installing the plugin, drop the `dev-skills:` prefix.

## Good to know

- `run-phase` commits to your feature branch. It does not push, merge or open a PR unless you ask.
- Each phase uses at least two subagents, so it costs more than a single session. For a few obvious lines, just make the change.
- Project conventions win over `python-design`. To use other rules, edit that skill.
- Other plugins that plan and execute, such as Superpowers, may pick up the same requests. Use one at a time.

## License

MIT. `run-phase` adapts ideas from [Superpowers](https://github.com/obra/superpowers), see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
