# AI diff walkthrough

[diff-walkthrough](.apm/skills/diff-walkthrough/SKILL.md) is a skill for GitHub Copilot and Codex that helps you understand a Git diff one idea at a time.

## Install

With [APM](https://microsoft.github.io/apm/) installed, run this in your project:

```sh
apm install TyMick/ai-diff-walkthrough --target copilot,codex
```

For a single app, use `--target copilot` or `--target codex`.

## Try it

Open a diff, paste it into the chat, or name a Git comparison in your request. For example:

> Walk me through the changes on this branch compared with main. I know how the API works, but I'm new to the caching layer.

The agent starts with the idea that makes the rest of the change easier to follow. For example, it might show you where cached data lives before explaining how a write invalidates it. Each reply points to local files, lines, and symbols, then pauses for questions. Say “next” when you're ready to continue.

## License

[Apache License 2.0](LICENSE)
