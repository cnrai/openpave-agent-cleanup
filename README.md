# openpave-agent-cleanup

An AI agent that reorganizes messy working directories into clean folder structures, categorized by client, purpose, and job type.

**Never deletes files** -- only moves them.

## Usage (today)

Clone and spawn manually:

```bash
git clone https://github.com/cnrai/openpave-agent-cleanup.git
cd your-messy-directory
pave agent spawn cleanup --soul /path/to/openpave-agent-cleanup/SOUL.md
```

Or from within a PAVE session:

```
spawn an agent using /path/to/openpave-agent-cleanup/SOUL.md to clean up this directory
```

## Usage (future -- requires agent marketplace support)

```bash
pave install cnrai/openpave-agent-cleanup
```

Then from any PAVE session:

```
/cleanup
```

See [Agent Marketplace Proposal](https://github.com/cnrai/openpave/issues) for the spec.

## What it does

1. **Surveys** all files and folders in the working directory
2. **Categorizes** by client name, purpose, or job type
3. **Creates** a clean folder hierarchy:
   - `clients/<Name>/<job>/` -- Client work by engagement
   - `internal/` -- Product, brand, strategy, pricing
   - `jobs/` -- LinkedIn, email, hiring, legal, research
   - `assets/` -- Logos, templates
   - `archive/` -- Old scripts, test files, misc
4. **Moves** everything into place (never deletes)
5. **Reports** a summary of what was moved

## The `agent.yaml` manifest

This repo includes an `agent.yaml` file -- a proposed manifest format for publishable PAVE agents. It extends the skill marketplace concept to agents:

```yaml
kind: agent
name: cleanup
soul: SOUL.md
sleep: 30s
one_shot: true
```

Key fields:
- `kind: agent` -- distinguishes from `skill.yaml` (which is for executable tools)
- `soul` -- path to the SOUL markdown file containing the agent's instructions
- `sleep` -- iteration interval
- `one_shot` -- agent completes its task and stops (vs. continuous monitoring agents)

## License

MIT License - Copyright (c) 2025 C&R Wise AI Limited
