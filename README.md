<div align="center">
  <img src="docs/banner.png" alt="pi-herdr spawning worker and reviewer panes" width="720" />
  <h1>pi-herdr</h1>
  <p><em>Spawn role-based Pi subagents in visible Herdr panes.</em></p>
  <p>
    <a href="https://www.npmjs.com/package/@yunosukeyoshino/pi-herdr"><img src="https://img.shields.io/npm/v/@yunosukeyoshino/pi-herdr.svg" alt="npm version" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license" /></a>
  </p>
</div>

## Features

- Watch delegated work happen. Each child is a real `pi` process in its own Herdr pane.
- Delegate by role. The built-in `worker` and `reviewer` roles start with different models.
- Control the lifecycle with three small tools: spawn children, check their status, and send follow-ups.
- Choose a model for one run, or let role, settings, and parent-session defaults resolve it.

## Installation

Install [Pi](https://pi.dev) and [Herdr](https://herdr.dev) first. Then install the extension:

```bash
pi install npm:@yunosukeyoshino/pi-herdr
```

The parent `pi` must run inside a Herdr pane (`HERDR_ENV=1`) so pi-herdr can create a sibling pane.

A git install also works:

```bash
pi install git:github.com/YunosukeYoshino/pi-herdr
```

## Usage

The shortest path is the `/herd` command:

```text
/herd worker fix the README typo
```

You can also ask in plain language:

```text
Have worker implement the current TODOs.
```

When Pi delegates, the parent calls `herd_spawn`, splits a Herdr pane, starts a child `pi`, and sends the task. `herd_spawn` waits until the child settles, then returns a unique agent name such as `worker-a1b2c3d4`. It does not return the child's transcript; watch the pane for the live session.

| Role       | Use it for       | Default model       |
| ---------- | ---------------- | ------------------- |
| `worker`   | Implementation   | `deepseek-v4-flash` |
| `reviewer` | Code review only | `kimi-k3`           |

Roles are launch profiles with names and models. Their markdown body is not sent to the child, so include behavioral instructions such as "do not implement" in the task itself.

| Tool          | What it does                                   |
| ------------- | ---------------------------------------------- |
| `herd_spawn`  | Split a pane, start Pi, and send the task      |
| `herd_status` | Read the spawned agent's Herdr status and pane |
| `herd_steer`  | Send a follow-up prompt to a spawned agent     |

pi-herdr only manages Pi children. It is not a general controller for arbitrary Herdr panes or tabs.

## Examples

**Implement in a visible pane**

```text
Have worker implement this approved plan. Prefer small diffs and verify with tests.
```

The child starts in the neighboring pane with the `worker` role and its model. The parent returns the generated name, for example `worker-a1b2c3d4`, so you can reference that exact child later.

**Review without implementing**

```text
Use reviewer to review the current git diff. Report only actionable findings. Do not implement.
```

The `reviewer` role is intended for inspection, not code changes. This is useful when you want implementation and review in separate visible sessions.

**Steer a running child**

```text
Tell worker-a1b2c3d4 to add tests too.
```

Pi uses `herd_steer` with the name returned by `herd_spawn`. The follow-up appears in the child pane as a new prompt.

**Check progress**

```text
What's the status of worker-a1b2c3d4?
```

Pi uses `herd_status` and reports the Herdr state and pane, such as `idle in w1:p2`.

**Pin a model for one run**

```text
Spawn worker with model deepseek-v4-pro on this task.
```

A per-run model overrides the role's default model for that child only.

**Require review as part of the workflow**

```text
When you finish implementing, spawn reviewer on the diff before summarizing.
```

Installing the extension does not start children by itself. If review should always happen, say so in the prompt or project instructions.

## Configuration

Configure model fallbacks in `~/.pi/agent/settings.json`. This example assumes a `scout` role that does not declare a model in frontmatter:

```json
{
  "herd": {
    "defaultModel": "deepseek-v4-flash",
    "agentOverrides": {
      "scout": { "model": "anthropic/claude-sonnet-4" }
    }
  }
}
```

Model precedence, strongest first:

1. Per-run `model` passed to `herd_spawn`
2. Role frontmatter `model`
3. `herd.agentOverrides.<role>.model`
4. `herd.defaultModel`
5. The parent session model

`agentOverrides` only affects roles that do not declare a model in frontmatter. The built-in `worker` and `reviewer` roles do declare models, so use a per-run `model` to override them.

## Custom roles

In a source checkout, roles are markdown files in `agents/`. Add `agents/researcher.md`:

```markdown
---
name: researcher
model: deepseek-v4-flash
---
```

Then use it like the built-in roles:

```text
/herd researcher map the authentication flow
```

Only `name` and `model` in the frontmatter are read. The markdown body is not sent to the child.

## Related projects

- [`pi-subagents`](https://github.com/nicobailon/pi-subagents) runs headless Pi subagents. Use pi-herdr when you want each child visible in a Herdr pane.
