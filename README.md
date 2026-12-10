<div align="center">

# ⚡ Simpleton

**A native Mac terminal with tabs, split panes, and SSH bookmarks, built in Swift.**

[![CI](https://github.com/bbjansen/simpleton/actions/workflows/ci.yml/badge.svg)](https://github.com/bbjansen/simpleton/actions/workflows/ci.yml)
[![Public alpha](https://img.shields.io/badge/public%20alpha-v0.1.7-blue)](https://github.com/bbjansen/simpleton/releases/latest)
[![Platform](https://img.shields.io/badge/platform-macOS%2014%2B-000000?logo=apple)](https://www.apple.com/macos/)
[![Swift](https://img.shields.io/badge/Swift-native-F05138?logo=swift&logoColor=white)](https://swift.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status: alpha](https://img.shields.io/badge/status-alpha-orange.svg)](#-project-status)

[Download the free alpha](https://github.com/bbjansen/simpleton/releases/latest) ·
[See all 16 colors](#screenshots) · [Scripts and paid extensions](#scripts-and-paid-extensions) ·
[Build from source](#build-from-source)

<br/>

<a href="docs/images/workspace-emerald.webp">
  <img src="docs/images/workspace-emerald.webp" alt="Simpleton in Emerald with two terminal panes and a sidebar of fictional SSH bookmarks" width="960">
</a>
<br/>
<sub>Emerald · Native 0.1.8 development preview</sub>

</div>

---

Run a build in one pane and keep editing in the next. Pin the hosts you use often and switch
between them from the sidebar. Simpleton pairs a [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm)
terminal with native AppKit and SwiftUI views. AI is optional: bring a provider key or use local Ollama.

> **Public alpha: v0.1.7.** The new gallery shows a local 0.1.8 development build with
> fictional workspaces. The public download does not necessarily include what you see there.

## ✨ Features

| | |
|---|---|
| **Native terminal** | True color, configurable scrollback, native macOS window tabs, and nested splits with directional focus and pane zoom. |
| **SSH and connections** | Pinned and recent connections, live search, import from `~/.ssh/config`, keepalive, and auto-reconnect. |
| **Workspace layouts** | Dock panels at the sides or in a bottom drawer. Use profiles to save the layout of tools such as history, processes, Docker, notes, and SSH tunnels. |
| **Appearance** | Choose Dark, Light, or Auto, and tune the terminal’s appearance. The 0.1.8 development build adds the 16-palette lineup shown below. |
| **Scripts** | Add reusable commands. The [TUI Launcher script example](examples/plugins/tui-launcher/README.md) opens a terminal app in a split pane. |
| **Optional AI** | Bring your own AI provider for per-tab chat, reusable skills, and MCP tools. |
| **Updates** | [Sparkle](https://sparkle-project.org)-based updates on builds configured with a signed feed; automatic checks are off in local development builds. |

## Screenshots

The same split workspace in all 16 palettes, captured in the native 0.1.8 development build.
Select the lineup for the full-size PNG, or open a single color below.

<a href="docs/images/theme-lineup-018.png">
  <img src="docs/images/theme-lineup-preview-018.webp" alt="One split terminal workspace shown in each of Simpleton's 16 color palettes" width="960">
</a>

| | | | |
|---|---|---|---|
| [Slate](docs/images/workspace-slate.webp) | [Dark](docs/images/workspace-dark.webp) | [Light](docs/images/workspace-light.png) | [Gold](docs/images/workspace-gold.webp) |
| [Tangerine](docs/images/workspace-tangerine.webp) | [Sunset](docs/images/workspace-sunset.webp) | [Ember](docs/images/workspace-ember.webp) | [Ruby](docs/images/workspace-ruby.webp) |
| [Crimson](docs/images/workspace-crimson.webp) | [Magenta](docs/images/workspace-magenta.webp) | [Grape](docs/images/workspace-grape.png) | [Nebula](docs/images/workspace-nebula.png) |
| [Indigo](docs/images/workspace-indigo.webp) | [Sapphire](docs/images/workspace-sapphire.webp) | [Teal](docs/images/workspace-teal.webp) | [Emerald](docs/images/workspace-emerald.webp) |

- [Workflows montage](docs/images/workflows-018.png): terminal workspace, Scripts settings, and the local Release Desk demo.
- [Settings montage](docs/images/settings-in-color-018.png): Appearance in Sapphire, Terminal in Tangerine, and SSH in Emerald.
- Earlier examples: [terminal demo](docs/images/demo.gif), [named tabs](docs/images/tabs.png),
  [AI assistant](docs/images/ai-panel.png), and [skills](docs/images/skills.png).

The new images use fictional connections and offline fixture data, not a live service.
In the preview, choose a palette under **Preferences → Appearance → Theme**.
**Auto** follows macOS and is not a seventeenth palette.

## Scripts and paid extensions

**Scripts** give you reusable terminal commands. The public
[TUI Launcher example](examples/plugins/tui-launcher/README.md) opens tools such as `top` in a split
pane. `lazygit` and `htop` require their own installations. In the
[development screenshot](docs/images/scripts-settings-018.webp), the settings area still says
“Installed Plugins”; TUI Launcher is a script.

**Paid extensions** for **RabbitMQ**, **SQL**, **FTP**, and **S3** are separate from the free alpha.
[Release Desk](docs/images/release-desk-018.webp) is a local HTML panel demo, not a paid extension
or a separate download.

## 🤖 AI integrations

AI is optional. In **Preferences → AI**, choose a provider and a model. Simpleton fetches the
model list from the provider. Provider keys are stored in the macOS Keychain.

| Provider | Use |
|---|---|
| Anthropic, OpenAI, OpenRouter, Groq, Together AI, Mistral, DeepSeek | Use your own provider key. |
| Ollama | Run a model locally. |
| Custom | Connect an OpenAI-compatible endpoint. |

The per-tab assistant supports Watch and Autopilot modes. A command classifier checks proposed
shell actions; review what the assistant plans to run, particularly on remote systems.

## 🚀 Getting started

### Install a release

Simpleton requires **macOS 14 (Sonoma)** or newer.

1. Open the [latest public release](https://github.com/bbjansen/simpleton/releases/latest) and choose
   the app ZIP under **Assets**. The **Source code** ZIP is not an installer.
2. Unzip the download and move `Simpleton.app` to **Applications**.
3. The public alpha is not notarized. If macOS blocks launch or the file differs from the official
   asset, check its origin and [report the issue](https://github.com/bbjansen/simpleton/issues).
   Do not disable system-wide protections to open it.

See [Release and update pipeline](docs/release-and-updates.md) for signing and update details.

### Build from source

Use a current stable Xcode toolchain with the macOS SDK and Metal tools. The
[Contributing guide](CONTRIBUTING.md) covers the development workflow.

```bash
git clone https://github.com/bbjansen/simpleton.git
cd simpleton

# Build and run the app directly
swift run Simpleton

# Or produce a launchable .app bundle
bash scripts/e2e/make-app-bundle.sh release
open .build/Simpleton.app
```

> **Dev signing (optional).** Changing the local build's signature can trigger repeated Keychain
> prompts. Create a stable local identity once and sign after each build:
>
> ```bash
> bash scripts/dev/make-dev-cert.sh
> swift build && bash scripts/dev/sign-dev.sh
> ```

## 🧪 Testing

`CoreChecks` runs without launching the GUI. CI runs the same checks for pushes and pull requests.

```bash
swift run CoreChecks
```

The runner covers config, session and split state, SSH-config parsing, bookmarks, fuzzy matching,
command classification, database helpers, and more. See the [Contributing guide](CONTRIBUTING.md)
for the full set of checks.

## 🏗️ Architecture

Simpleton is a Swift Package. AppKit and SwiftUI live in the app target; UI-free models and parsing
live in `SimpletonCore`. SQL, SFTP, S3, and AMQP have their own client targets.

```text
Sources/
├── Simpleton/         # AppKit + SwiftUI: windows, terminal panes, and panels
├── SimpletonCore/     # UI-free models, stores, and parsers
├── SimpletonSQL/      # SQL drivers and result handling
├── SimpletonSFTP/     # SFTP client
├── SimpletonS3/       # S3 client
└── SimpletonAMQP/     # RabbitMQ management client
Tests/CoreChecks/      # Headless checks
scripts/dev/           # Local formatting and signing helpers
scripts/e2e/           # App-bundle assembly and UI smoke tests
```

## ⚙️ Configuration

Open **Preferences** with `⌘,`. Settings live at
`~/Library/Application Support/Simpleton/config.json`; bookmarks and scripts live nearby.

## 🗺️ Roadmap

- [ ] Re-enable session restore behind a non-blocking prompt
- [ ] Expand custom, user-editable key bindings
- [ ] Developer ID signing and notarization for published builds
- [ ] Per-connection profiles for theme, shell, and environment
- [ ] Richer AI tool and skill catalog

## 🧭 Project status

Simpleton is **alpha**. The terminal, tabs, splits, SSH, panels, and preferences are available,
but APIs, config, and UI can still change. Session restore is temporarily disabled while it is
reworked. Feedback and [issues](https://github.com/bbjansen/simpleton/issues) are welcome.

## 🤝 Contributing

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for setup, branch and commit conventions, and the checks
to run before opening a pull request.

## 📄 License

Released under the [MIT License](LICENSE).

## 🙏 Acknowledgements

- [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) for terminal emulation
- [Sparkle](https://sparkle-project.org) for macOS software updates
