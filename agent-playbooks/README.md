# agent-playbooks

Discover, search, and read agent skills and commands. Trace skill references, look up repositories, and check harness-specific subagent settings.

## Install

```sh
eget svilupp/go-utils-depot --tag 'agent-playbooks/' --to ~/.local/bin
agent-playbooks admin init
agent-playbooks admin doctor --human
```

## Use

Run `agent-playbooks self update` to update an installed binary. It requires `eget` on `PATH`.

```sh
agent-playbooks search "review a Go change"
agent-playbooks read NAME
agent-playbooks graph NAME --human
agent-playbooks graph NAME --mermaid
agent-playbooks index --scope project
agent-playbooks index --scope global
agent-playbooks tip repos NAME
agent-playbooks tip subagents
```

`--project PATH` selects a repository; add `--scope project` to exclude global guidance. Project skill-folder discovery is enabled by default. An isolated config requires `--project PATH` or `--scope project` to enable project discovery.

Reads emit Markdown by default. Other commands return JSON; use `--human` for terminal output. `admin sync-router` previews installation of the loader skill and its references; add `--apply` to write them.

The graph scans generic `SKILL.md` files in the selected scope. A named graph
follows references to and from the skill. Omit the name to scan the catalog.
JSON includes transitive edges and source lines. The terminal view of a named
skill shows its direct references and scan diagnostics.

See the [usage skill](docs/using-agent-playbooks/SKILL.md), its linked references, and [changelog](CHANGELOG.md). Use `agent-playbooks COMMAND --help` for command options.
