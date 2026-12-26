# Shadab's Premiere Toolkit

Control Adobe Premiere Pro by chatting with an AI assistant such as Claude, set up for everyday video editors and students.

**Customised by Shadab, based on [premiere-pro-mcp](https://github.com/leancoderkavy/premiere-pro-mcp) by leancoderkavy (MIT).** The Premiere server and connector are their work. This version adds the guides below.

## What I added

- [Hinglish setup guide](shadab/SETUP-HINGLISH.md): install and first test, step by step
- [Editing prompts](shadab/PROMPTS.md): copy-paste prompts for reels, interviews, clean-up and export

## Quick start

You need Windows or macOS, Premiere Pro 2020-2026 and Node.js 20.19 or newer.

```bash
npm install -g premiere-pro-mcp
premiere-pro-mcp --install-cep
premiere-pro-mcp --doctor
```

These commands install the original published package. Restart Premiere, connect your AI app using the [setup guide](shadab/SETUP-HINGLISH.md), then ask:

> Run verify_premiere_connection. Make no changes.

Always test on a copy of your project first.

## Full documentation

The original README, with every tool and setting, is in [README.original.md](README.original.md). The original project's automatic publishing workflows are not included here.

## License

[MIT](LICENSE). Copyright (c) 2025 Premiere Pro MCP Contributors. This project is not affiliated with Adobe.
