# claude-plugin

:jp: [日本語版 README](README.ja.md)

**Ask in the words of your experiment, and Claude builds the schedule and runs it.** A plugin for Claude Code that teaches Claude to design, check, and simulate reinforcement schedules with OperantKit instead of writing its own code.

> Design a concurrent VI 30-s VI 60-s schedule with a 2-s changeover delay, and write the Method section.

No special wording is needed. Claude loads the plugin when the conversation turns to conditioning, schedules, or Method sections.

- **No FR or VI code made up on the spot.** Claude is told to leave random intervals and changeover delays to OperantKit, which is tested.
- **Written, then always checked.** If an expression fails, Claude reads the error, fixes it, and checks again.
- **Answers with numbers that were run.** Responses and reinforcers are counted by simulation.
- **The words of the field.** Reinforcer, not "reward". Discriminative stimulus, not "trigger".
- **Papers and logs, too.** Go between Method sections and schedules, or ask for a summary of a record.

## Install it

```bash
pip install operantkit-mcp
claude plugin marketplace add OperantKit/claude-plugin
claude plugin install operantkit@operantkit
claude mcp list
# plugin:operantkit:operantkit: operantkit-mcp  - ✔ Connected
```

The server needs Python 3.11 or newer. If the last line says `ENOENT: Executable not found in $PATH`, activate the environment you installed the server into, and start Claude Code from there.

To call the plugin yourself, type `/operantkit:operantkit`.

### In Codex

Codex reads the same plugin from this repository.

```bash
pip install operantkit-mcp
codex plugin marketplace add OperantKit/claude-plugin
codex plugin add operantkit@operantkit
codex mcp list
# operantkit  operantkit-mcp  ...  enabled
```

`enabled` means the server is registered, not that it has started. Start Codex from the environment you installed the server into.

## What Claude does when you ask

| Request | What Claude is told to do | What comes back |
|---|---|---|
| A concurrent schedule with a changeover delay | Write `Conc(VI 30-s, VI 60-s, COD=2-s)` and check it | The canonical form, with any error or warning |
| How many reinforcers will there be? | Simulate the same expression | Responses and reinforcers on each lever |
| Write the Method section | Turn the same expression into text | English in the style of JEAB, or Japanese in the style of J-ABA |
| I want to use the procedure of this paper | Take the expression out of the Method section, and read what the tool missed | An expression that passed the check |

All of these steps are written in plain text you can read, and you can rewrite them for your own lab.

| Part | What it does |
|---|---|
| [Skill](skills/operantkit/SKILL.md) | When and how to use OperantKit |
| [Quick reference](skills/operantkit/reference.md) and [examples](skills/operantkit/examples.md) | How schedules are written |
| [Server settings](.mcp.json) | Starting [operantkit-mcp](https://github.com/OperantKit/operantkit-mcp), which does the checking, the simulation, and the analysis |

## Good to know

- The plugin is a set of instructions to Claude. Check the expressions and numbers that matter yourself.
- The simulated subject responds at a constant rate and does not learn. The simulation shows what the schedule delivers, not how an animal would behave.
- In an assistant other than Claude Code and Codex, register [operantkit-mcp](https://github.com/OperantKit/operantkit-mcp) directly.

To check a change to this plugin, run `claude plugin validate --strict .` in a clone.

MIT License. See [LICENSE](LICENSE).
