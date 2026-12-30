# Muneo Code

English | [한국어](README.ko.md)

**Muneo** (*moo-nuh*, 문어) is Korean for "octopus": one light body, many arms.

Muneo Code is a native macOS app for running many coding agents side by side. It aims to give you chat, diffs and a task list in a real GUI, and to stay as light after days of use as it was at launch.

> **Status: design stage.** There is no app to run yet.

## Goals

- **Light first.** Memory and CPU budgets come before features.
- **Native.** The interface is drawn with AppKit, not Electron or web views.
- **Nothing left behind.** Closing a session ends its processes and frees its memory.
- **Agents outlive the window.** Quitting the app does not stop work in progress.

Claude Code and Codex are the first agents planned.

## Docs

Currently in Korean.

- [Background and decisions](docs/background.md): why this exists, what is settled and why
- [Design](docs/design.md): scope, stages and architecture
- [Features carried over from atrium](docs/atrium-features.md): the checklist for the first two stages
- [Work prompts](docs/prompts.md): what to hand to agents at each stage
- [Performance budgets](docs/performance.md): the limits and how they are measured

## License

[Apache License 2.0](LICENSE)
