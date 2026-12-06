<!-- Source of truth: jodok/dotfiles agents/claude.md — installed to ~/.claude/CLAUDE.md by install.sh. Edit in the repo, not here. -->

@~/.agents/global-rules.md

## Claude Code specifics

For the model rankings and when to use which model, see the global rules
above. Mechanics inside Claude Code:

- Codex-hosted OpenAI models (gpt-5.5, and newly GPT Sol) run via the
  openai/codex-plugin-cc plugin (it picks up `~/.codex/config.toml`).
  Delegate to them through the plugin's slash commands and skills, never
  through hand-rolled bash wrappers. In sessions where the plugin is not
  loaded (e.g. the desktop app) but is installed and enabled for the CLI
  (`enabledPlugins` in `~/.claude/settings.json`, and not switched off by
  the project's own `.claude/settings*.json`), call its own runtime script
  directly:
  `node ~/.claude/plugins/cache/openai-codex/codex/<version>/scripts/codex-companion.mjs`
  with `task`, `status`, `result`, `cancel` or `review`, from the worktree
  the job belongs to. Keep the job id a `task` returns and pass it to
  every `status`, `result` and `cancel`: without the plugin's session hook
  a bare call picks the worktree's latest job, which may be another
  session's. That is the plugin's interface, not a wrapper. Fall
  back to Claude subagents when the plugin is not installed or was
  disabled: a disabled plugin is never called through its cached script.
  Never wrap the `codex` CLI by hand.
- Claude models (sonnet-5, opus-4.8, fable-5) run via the Agent tool's
  `model` parameter.
