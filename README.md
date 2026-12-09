<div align="center">

# ⚡ Simpleton

**A native macOS terminal, SSH client, and data workbench built in Swift.**

[![CI](https://github.com/bbjansen/simpleton/actions/workflows/ci.yml/badge.svg)](https://github.com/bbjansen/simpleton/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/bbjansen/simpleton?include_prereleases&sort=semver&label=release)](https://github.com/bbjansen/simpleton/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%2014%2B-000000?logo=apple)](https://www.apple.com/macos/)
[![Swift](https://img.shields.io/badge/Swift-native-F05138?logo=swift&logoColor=white)](https://swift.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status: alpha](https://img.shields.io/badge/status-alpha-orange.svg)](#-project-status)

[Download for macOS](https://github.com/bbjansen/simpleton/releases/latest) ·
[Screenshots](#screenshots) · [Build from source](#build-from-source)

<br/>

<a href="docs/images/workspace-grape.png">
  <img src="docs/images/workspace-grape.png" alt="Simpleton in Grape: pinned SSH connections on the left, two terminal panes in the center, and the tool launcher on the right" width="960">
</a>
<br/>
<sub>Grape theme · split terminal, pinned connections, and tool launcher</sub>

</div>

---

Keep a shell, remote sessions, and data tools in the same workspace. Simpleton pairs a
[SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) terminal with native AppKit and SwiftUI
views. Work in nested splits, open an SSH bookmark from the sidebar, or dock a SQL client below
the terminal without switching apps. AI is optional: bring a provider key or use local Ollama.

> **Alpha software.** The README describes the current source tree. Features and download
> options can differ between releases. See [Project status](#-project-status) before relying on it.

## ✨ Features

| | |
|---|---|
| **Native terminal** | True color, configurable scrollback, native macOS window tabs, and nested splits with directional focus and pane zoom. |
| **SSH and connections** | Pinned and recent connections, live search, import from `~/.ssh/config`, keepalive, and auto-reconnect. |
| **SQL workbench** | PostgreSQL, MySQL, and SQLite. Browse schemas, save queries, inspect results in a sortable grid or record view, and export CSV or JSON. Use a docked drawer or a dedicated window. |
| **Remote tools** | Browse files over SFTP and objects in S3, or manage RabbitMQ queues and exchanges from dedicated panels. |
| **Workspace layouts** | Dock panels at the sides or in a bottom drawer. Use profiles to save the layout of tools such as history, processes, Docker, notes, and SSH tunnels. |
| **Whole-app themes** | 16 built-in palettes plus Auto. A theme changes the terminal, sidebar, toolbar, and panels together. |
| **AI and extensions** | Bring your own AI provider for per-tab chat, reusable skills, and MCP tools. Extend the app with script plugins and HTML panels. |
| **Updates** | [Sparkle](https://sparkle-project.org)-based updates on builds configured with a signed feed; automatic checks are off in local development builds. |

## Screenshots

The same workspace in two more themes. Select an image to open it at full size.

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="docs/images/workspace-light.png">
        <img src="docs/images/workspace-light.png" alt="Simpleton split workspace in the Light theme, with a white terminal and gray connection sidebar">
      </a>
      <br/><b>Light</b>
    </td>
    <td width="50%" valign="top" align="center">
      <a href="docs/images/workspace-nebula.png">
        <img src="docs/images/workspace-nebula.png" alt="Simpleton split workspace in the Nebula theme, with a blue-purple gradient and dark terminal panes">
      </a>
      <br/><b>Nebula</b>
    </td>
  </tr>
</table>

These images are from a local 0.1.8 preview of the native macOS app, using fictional connections
and demo data. Check GitHub Releases for the current downloadable version.

Choose a theme under **Preferences → Appearance → Theme**:

- **Neutral:** Dark, Light, or Auto to follow macOS. These modes let you choose a system accent.
- **Color:** Grape, Tangerine, Emerald, Sapphire, Ruby, Teal, Indigo, Crimson, Magenta, Gold, and Slate.
- **Gradient:** Sunset, Ember, and Nebula.

See also the [terminal demo](docs/images/demo.gif), [named tabs](docs/images/tabs.png),
[AI assistant](docs/images/ai-panel.png), [skills](docs/images/skills.png), and
[appearance preferences](docs/images/settings.png) from earlier builds.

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

1. Open [GitHub Releases](https://github.com/bbjansen/simpleton/releases) and choose an app ZIP
   from the release's **Assets**. When both builds are listed, `Simpleton-<version>.zip` is the
   universal build for Intel and Apple Silicon, and `Simpleton-<version>-arm64.zip` is the
   smaller Apple Silicon build.
2. Unzip the download, move `Simpleton.app` to **Applications**, and open it.
3. Some alpha builds are not notarized. If macOS blocks an app you intended to install,
   verify that it came from this repository's release before allowing it to open.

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
`~/Library/Application Support/Simpleton/config.json`; bookmarks and plugins live nearby.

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
