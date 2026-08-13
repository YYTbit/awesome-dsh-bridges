# 🌉 Awesome DSH Bridge Plugins

> Bridge your favorite AI coding tools into [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) — zero migration, full compatibility.

[![dsh-plugin](https://img.shields.io/badge/topic-dsh-plugin-blue)](https://github.com/topics/dsh-plugin)

## Bridge Plugins

| Plugin | Source Tool | npm | GitHub | Features |
|--------|------------|-----|--------|----------|
| [dsh-plugin-claude-bridge](https://github.com/YYTbit/dsh-plugin-claude-bridge) | Claude Code | [![npm](https://img.shields.io/npm/v/dsh-plugin-claude-bridge)](https://www.npmjs.com/package/dsh-plugin-claude-bridge) | [GitHub](https://github.com/YYTbit/dsh-plugin-claude-bridge) | Memory + Skills + Global CLAUDE.md |
| [dsh-plugin-codex-bridge](https://github.com/YYTbit/dsh-plugin-codex-bridge) | OpenAI Codex | [![npm](https://img.shields.io/npm/v/dsh-plugin-codex-bridge)](https://www.npmjs.com/package/dsh-plugin-codex-bridge) | [GitHub](https://github.com/YYTbit/dsh-plugin-codex-bridge) | Skills + Instructions + Config |
| [dsh-plugin-opencode-bridge](https://github.com/YYTbit/dsh-plugin-opencode-bridge) | OpenCode | [![npm](https://img.shields.io/npm/v/dsh-plugin-opencode-bridge)](https://www.npmjs.com/package/dsh-plugin-opencode-bridge) | [GitHub](https://github.com/YYTbit/dsh-plugin-opencode-bridge) | Skills + Config |
| [dsh-plugin-pi-bridge](https://github.com/YYTbit/dsh-plugin-pi-bridge) | Pi Agent | [![npm](https://img.shields.io/npm/v/dsh-plugin-pi-bridge)](https://www.npmjs.com/package/dsh-plugin-pi-bridge) | [GitHub](https://github.com/YYTbit/dsh-plugin-pi-bridge) | Skills |

## Quick Install

```sh
# Install any bridge plugin
dsh plugin --profile your-profile add dsh-plugin-claude-bridge
dsh plugin --profile your-profile add dsh-plugin-codex-bridge
dsh plugin --profile your-profile add dsh-plugin-opencode-bridge
dsh plugin --profile your-profile add dsh-plugin-pi-bridge
```

## How It Works

These plugins read configuration files from other AI coding tools **directly** — no migration scripts needed:

- **Skills**: Discovered from the tool's skills directory, injected as available skills in the system prompt
- **Memory**: Read from memory files, injected as context (Claude Code)
- **Instructions**: Read from instruction files, injected as system prompt sections
- **Config**: Model and provider settings injected as context

## Compatibility Matrix

| Feature | Claude Code | Codex | OpenCode | Pi Agent |
|---------|:-----------:|:-----:|:--------:|:--------:|
| Skills | ✅ | ✅ | ✅ | ✅ |
| Memory | ✅ | ⚪ | ⚪ | ⚪ |
| Instructions | ✅ | ✅ | ⚪ | ⚪ |
| Config | ✅ | ✅ | ✅ | ⚪ |

✅ = Supported &nbsp; ⚪ = Not applicable / not found

## Contributing

Have a bridge plugin for another tool? Open a PR to add it to this list!

## License

MIT © YYTbit
