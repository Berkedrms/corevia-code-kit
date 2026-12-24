<img src="docs/corevia/cover.svg" width="100%" alt="Corevia Code Kit: slash commands and the agents behind them">

Claude Code works better with habits: plan first, test early, ask for a second opinion, then ship. This is the pack I look things up in when I want a proven setup.

<sub>Built on [Everything Claude Code](https://github.com/affaan-m/ECC) by Affaan Mustafa · MIT · part of the [Corevia toolkit](https://github.com/Berkedrms)</sub>

## A change, from start to finish

| When | Type | What you get |
|---|---|---|
| You have an idea | `/plan` | Steps to agree on before any code is written |
| You start coding | `/tdd` | Tests first, then the code that passes them |
| The build breaks | `/build-fix` | Errors fixed one at a time, with small changes |
| It works | `/code-review` | A review of the diff for bugs and security |
| Before you ship | `/verify` | Build, types, lint and tests in one pass |

There are 79 commands in all. [COMMANDS-QUICK-REF.md](COMMANDS-QUICK-REF.md) lists them by task.

## Install

Look at the plan before anything is copied:

```bash
git clone https://github.com/Berkedrms/corevia-code-kit.git
cd corevia-code-kit
bash install.sh --dry-run --profile core
```

Happy with it? Run the same line without `--dry-run`. On Windows, use `.\install.ps1` in PowerShell with the same options.

You can also install only the rules for the languages you write:

```bash
bash install.sh typescript python
```

## Inside

- **47 agents**, including reviewers for TypeScript, Python, Go, Rust, Java, Kotlin, C#, C++, Flutter and databases
- **181 skills** covering testing, security, architecture, data and more
- **14 rule sets**: one shared, the rest for specific languages and the web
- **Hooks** that run checks while you work
- Setups for Codex, Cursor, Gemini and OpenCode next to the Claude Code one

New to this? [the-shortform-guide.md](the-shortform-guide.md) explains the ideas quickly, and [the-security-guide.md](the-security-guide.md) covers what to watch for when agents run commands.

## Credits

Corevia Code Kit stands on [Everything Claude Code](https://github.com/affaan-m/ECC) by Affaan Mustafa. The core work is theirs and their license applies: see [LICENSE](LICENSE). The original documentation is kept word for word in [UPSTREAM.md](UPSTREAM.md).

I maintain this edition, including the cover, the guide on this page and its place in the Corevia toolkit.

## Türkçe

Claude Code ile çalışırken kullandığım başvuru paketi: önce plan, sonra test, inceleme ve son kontrol. 47 ajan, 181 yetenek ve 79 komut içeriyor. Kurmadan önce `--dry-run` ile neyin kopyalanacağını görebilirsin.

---

**Corevia toolkit:** [Studio](https://github.com/Berkedrms/corevia-studio) · [Agents](https://github.com/Berkedrms/corevia-agents) · [Skills](https://github.com/Berkedrms/corevia-skills) · [Library](https://github.com/Berkedrms/corevia-library) · [Dev Team](https://github.com/Berkedrms/corevia-dev-team) · **Code Kit** · [Game Studio](https://github.com/Berkedrms/corevia-game-studio) · [Godot](https://github.com/Berkedrms/corevia-godot) · [Image Lab](https://github.com/Berkedrms/corevia-image-lab) · [Office 3D](https://github.com/Berkedrms/corevia-office-3d) · [Screen](https://github.com/Berkedrms/corevia-screen)

Made by [Berke Durmuş](https://github.com/Berkedrms) in İstanbul · [LinkedIn](https://www.linkedin.com/in/berke-durmus)
