# MCP CLI

Use Workbench for process decisions the human leaves open. Their explicit instructions in this conversation take precedence over all Workbench guidance, including the setup steps below.

Workbench loads from `.workbench`, a gitignored link that `mise install` restores: when `.workbench` is missing or dangling, the harness loads no Workbench content and tasks that call `workbench` fail.

This file holds only what is true of this project. The process itself comes from the Workbench package.

## First-run setup

Before any other work, check that `.workbench/rules/workbench.md` exists. When it is missing or dangling, or `workbench` is not on `PATH`, this machine is not set up for the project yet:

1. Run `./scripts/bootstrap`. It installs mise if it is missing, trusts `mise.toml`, runs `mise install` (which links `.workbench`) and `mise run setup`, and finishes with `workbench project doctor`. Run without a terminal, it never edits the human's shell startup files.
2. Read what `workbench project doctor` reported. If `agent-shell-path` failed, ask the human before running `./scripts/bootstrap --configure-shell`, or show them the lines its fix gives. If `gh-auth` warned, walk them through `gh auth login`. `mise run doctor` checks again.
3. Stay in this session: read `.workbench/rules/workbench.md` now and follow it, reading each skill it names from `.workbench/skills/<name>/SKILL.md`. Orient with `workbench workflow status`, or `mise exec -- workbench workflow status` while `workbench` is not on this shell's `PATH`.
4. Tell the human that `/reload-plugins` in Claude Code or Oh My Pi (`/restart` in Oh My Pi if that is not enough) loads Workbench's skills and contract without losing this conversation, and that in other harnesses a new session does.

Harnesses without a Workbench plugin declaration, such as Codex, Cursor, or GitHub Copilot, do not load Workbench themselves: read `.workbench/rules/workbench.md` and the skills in `.workbench/skills/` directly.

## Purpose and layout

`mcp` is an agent-first command-line client for Model Context Protocol servers, in Rust: an unfamiliar agent discovers, inspects, previews, runs and verifies every operation from the installed binary. It reads servers from a project's `.mcp.json` and the user's `$XDG_CONFIG_HOME/.mcp.json`, keeps their sessions in a per-user daemon, and calls their tools with the tools' input properties as flags.

- `crates/mcp/`: the shipped CLI. `src/registry.rs` declares the command contract; `src/commands/` holds each resource's registry entries and implementations; `src/config/` (configuration files), `src/approval/` (approval and asking the person), `src/daemon/` (the session daemon and its client), `src/connect.rs` and `src/tool_flags.rs` are the domain; `docs/` is the Markdown compiled into the binary for `docs search` (`docs/cli.md` is generated); `examples/mcp-test-server/` is the MCP server the tests run against; `tests/cli/` runs the real binary.
- `xtask/`: the unpublished release helper, `cargo xtask package`.
- `.agents/skills/`: `designing-agent-first-clis` (the CLI contract) and `writing-rust` (this repository's Rust conventions). Read both before changing commands.

## Commands

- `mise run dev -- <arguments>` runs the CLI from source, such as `mise run dev -- cli search "call a tool"`. Point `XDG_CONFIG_HOME`, `XDG_STATE_HOME` and `XDG_RUNTIME_DIR` at a temporary directory to keep experiments out of your real configuration, approvals and daemon.
- `mise run cli:reference` regenerates `crates/mcp/docs/cli.md` after a registry change; the tests fail until it matches.
- `mise run build`, `test`, `lint`, `doc`: Cargo over the workspace. `cargo test -p mcp` also builds the `mcp-test-server` example the process tests start.
- `mise run package [-- <target>]` writes `artifacts/mcp-<target>.tar.gz`, this machine's target by default.
- After a release, the Homebrew formula moves to the new tag through a pull request in `markmals/homebrew-tap`, which builds and bottles it (README, Releasing).
- `mise run release` publishes the GitHub release through Knope; only release.yml runs it.

## Platform rules and preview

- One registry entry per command generates the parser, `--help`, `schema`, `cli search` and the reference. Never add a Clap argument, a default or an output field outside it.
- JSON on stdout regardless of terminal; one structured error on stderr with a stable exit status; no prompts; every command that changes something has `--dry-run`, which changes nothing.
- Reads never start the session daemon or a server; `Connects` commands may. Tool results pass through unchanged; everything else `mcp` reports is redacted of configured and interpolated secret values.
- No flag, variable or file approves a project server without a person. Tests seed `approvals.json`; they never run `servers approve` where it could ask.
- macOS and Linux only: the daemon uses Unix domain sockets.
- A reviewer exercises a change with the built binary in a temporary home: `export XDG_CONFIG_HOME="$(mktemp -d)" XDG_STATE_HOME="$(mktemp -d)" XDG_RUNTIME_DIR="$(mktemp -d)"`, a `.mcp.json` naming `target/debug/examples/mcp-test-server`, then discover (`cli search`), inspect (`schema`, `tools info`), preview (`--dry-run`), run (`mcp call`), and verify with a read (`servers info`, `context show`), including the failure the change affects; `mcp servers disconnect --all` stops the servers afterwards.
