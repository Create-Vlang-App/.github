<div align="center">

<p>
  <img src="../assets/cva-logo.png" width="156" height="156" alt="Create Vlang App emblem" />
</p>

<img src="./banner.svg" alt="Create Vlang App — One command. Any V stack." width="100%" />

# Create Vlang App

**One command. Any V stack.**

Composition-first scaffolding toolkit for the [V programming language](https://vlang.io) — bootstrap **Vulpi** desktop apps, **veb** web servers, CLIs, publishable libraries, systems binaries, and scientific starters with composable addons.

[![Release](https://img.shields.io/github/v/release/Create-Vlang-App/create-vlang-app?filter=create-vlang-app%40*&style=flat-square&label=Release&color=3B6DB3)](https://github.com/Create-Vlang-App/create-vlang-app/releases/latest)
[![V](https://img.shields.io/badge/V-0.5.3%2B-4A7EC2?style=flat-square)](https://vlang.io)
[![Templates](https://img.shields.io/badge/Templates-8_starters_%C2%B7_19_addons-0EA5E9?style=flat-square)](https://github.com/Create-Vlang-App/cva-templates)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](https://github.com/Create-Vlang-App/create-vlang-app/blob/main/LICENSE)
[![Discord](https://img.shields.io/discord/1527933660764831825?style=flat-square&label=Discord&logo=discord&logoColor=white)](https://discord.gg/bR5VyATgka)

[Website](https://create-awesome-vlang-app.vercel.app) · [Templates Catalog](https://create-awesome-vlang-app.vercel.app/templates) · [CLI Repo](https://github.com/Create-Vlang-App/create-vlang-app) · [cva-templates](https://github.com/Create-Vlang-App/cva-templates) · [Docs](https://create-awesome-vlang-app.vercel.app/docs)

</div>

---

## Quick start

Install the [`create-vlang-app`](https://github.com/Create-Vlang-App/create-vlang-app/releases/latest) CLI (`v0.2.4` — also aliased as `create-awesome-vlang-app`):

```bash
# Install script (Linux & macOS, verifies SHA256SUMS)
curl -fsSL https://create-awesome-vlang-app.vercel.app/install.sh | sh

# Homebrew (macOS & Linux)
brew tap Create-Vlang-App/tap && brew install create-vlang-app

# Arch Linux (AUR)
paru -S create-awesome-vlang-app-bin
```

Then scaffold any V stack with one command:

```bash
# Interactive mode
create-vlang-app my-app

# Vulpi cross-platform desktop app (pinned to Vulpi v0.14.0) + React preset & storage/fs
create-vlang-app my-desktop --template vulpi --addons vulpi-react vulpi-storage-fs

# Web server (veb) + Docker + setup-v CI
create-vlang-app my-api --template web-server --addons v-docker github-setup
```

---

## Template & Addon Catalog

All starters and overlays live in [`Create-Vlang-App/cva-templates`](https://github.com/Create-Vlang-App/cva-templates) and ship with `v.mod`, `v fmt` / `v vet` / `v test` wiring, and `AGENTS.md` guidance.

### Desktop & Core Starters

| Template | Stack | Highlights |
|----------|-------|------------|
| [`vulpi`](https://github.com/Create-Vlang-App/cva-templates/tree/main/templates/vulpi) | **Vulpi v0.14.0** desktop | Native OS webviews (WebKitGTK 4.1, WKWebView, WebView2), typed IPC, deny-by-default capabilities |
| [`web-server`](https://github.com/Create-Vlang-App/cva-templates/tree/main/templates/web-server) | `veb` HTTP server | Structured routing, health module, tests, optional static assets (`veb-static-files`) |
| [`cli-app`](https://github.com/Create-Vlang-App/cva-templates/tree/main/templates/cli-app) | `cli` + `os` | Flag parsing, subcommands, operator-friendly CLI structure |
| [`library-starter`](https://github.com/Create-Vlang-App/cva-templates/tree/main/templates/library-starter) | Publishable V module | `v.mod`-first package layout with examples and `v test` suite |
| [`systems-app`](https://github.com/Create-Vlang-App/cva-templates/tree/main/templates/systems-app) | Low-level V | Systems-oriented starter with GC / `-gc none` guidance and checksums |

### Scientific, ML & Reactive Starters

| Template | Stack | Compatible Domain Addons |
|----------|-------|--------------------------|
| [`vsl-starter`](https://github.com/Create-Vlang-App/cva-templates/tree/main/templates/vsl-starter) | [vlang-science/vsl](https://github.com/vlang-science/vsl) | `vsl-plotting`, `vsl-classical-ml` |
| [`vtl-starter`](https://github.com/Create-Vlang-App/cva-templates/tree/main/templates/vtl-starter) | [vlang-science/vtl](https://github.com/vlang-science/vtl) | `vtl-nn-cpu`, `vtl-vsl-bridge` |
| [`rxv-starter`](https://github.com/Create-Vlang-App/cva-templates/tree/main/templates/rxv-starter) | [ulises-jeremias/rxv](https://github.com/ulises-jeremias/rxv) | `rxv-operators` |

### Composable Addons

- **Vulpi Desktop Presets**: `vulpi-vite-ts` (Vite + TypeScript + `@vulpi-apps/api`), `vulpi-react` (React 19), `vulpi-vue` (Vue 3), `vulpi-svelte` (Svelte 5), `vulpi-storage-fs` (capability-scoped storage & filesystem plugins)
- **CI & Tooling**: `github-setup` ([`vlang/setup-v`](https://github.com/vlang/setup-v) workflows), `v-fmt-vet` (pre-commit & Makefile gates), `v-env-example`
- **Containers & Data**: `v-docker`, `development-container`, `v-sqlite`, `v-postgres`, `v-redis`, `veb-static-files`

---

## Repositories

| Repository | Role | Status |
|------------|------|--------|
| [create-vlang-app](https://github.com/Create-Vlang-App/create-vlang-app) | V-native scaffolding CLI & core engine | [![Release](https://img.shields.io/github/v/release/Create-Vlang-App/create-vlang-app?filter=create-vlang-app%40*&style=flat-square&label=CLI)](https://github.com/Create-Vlang-App/create-vlang-app/releases/latest) |
| [cva-templates](https://github.com/Create-Vlang-App/cva-templates) | Official template & composable addon catalog (`templates.json`) | [![CI Templates](https://github.com/Create-Vlang-App/cva-templates/actions/workflows/ci-templates.yml/badge.svg?branch=main)](https://github.com/Create-Vlang-App/cva-templates/actions/workflows/ci-templates.yml) |
| [website](https://github.com/Create-Vlang-App/website) | Marketing, interactive catalog & documentation site | [![Tests](https://github.com/Create-Vlang-App/website/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Create-Vlang-App/website/actions/workflows/tests.yml) |
| [homebrew-tap](https://github.com/Create-Vlang-App/homebrew-tap) | Official Homebrew tap (`Create-Vlang-App/tap`) | [![Formula Lint](https://github.com/Create-Vlang-App/homebrew-tap/actions/workflows/formula-lint.yml/badge.svg?branch=main)](https://github.com/Create-Vlang-App/homebrew-tap/actions/workflows/formula-lint.yml) |
| [aur-package](https://github.com/Create-Vlang-App/aur-package) | Arch Linux AUR `PKGBUILD` mirror (`create-awesome-vlang-app` / `-bin`) | [![Validate PKGBUILD](https://github.com/Create-Vlang-App/aur-package/actions/workflows/validate-pkgbuild.yml/badge.svg?branch=main)](https://github.com/Create-Vlang-App/aur-package/actions/workflows/validate-pkgbuild.yml) |
| [.github](https://github.com/Create-Vlang-App/.github) | Organization profile, canonical brand assets, and community health | [![Lint](https://github.com/Create-Vlang-App/.github/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/Create-Vlang-App/.github/actions/workflows/lint.yml) |

---

## Maintainer & Ecosystem

Maintained by [Ulises Jeremias](https://github.com/ulises-jeremias), V core team member and creator of:

| Project | Description |
|---------|-------------|
| [vulpi-apps/vulpi](https://github.com/vulpi-apps/vulpi) | Cross-platform desktop apps with native OS webviews, typed IPC, and V |
| [vlang-science/vsl](https://github.com/vlang-science/vsl) | V Scientific Library: linear algebra, stats, optimization, plotting |
| [vlang-science/vtl](https://github.com/vlang-science/vtl) | V Tensor Library: n-dimensional tensors and autograd in V |
| [ulises-jeremias/rxv](https://github.com/ulises-jeremias/rxv) | Reactive Extensions for V |
| [vlang/setup-v](https://github.com/vlang/setup-v) | GitHub Action to set up V in CI workflows |

Part of the **Create Awesome App** scaffolding family: [Create-Node-App](https://github.com/Create-Node-App) · [Create-Python-App](https://github.com/Create-Python-App) · [Create-Vlang-App](https://github.com/Create-Vlang-App) · [Create-Rust-App](https://github.com/Create-Rust-App)

---

## Contributing & Community

Questions, ideas, and new template or addon proposals are welcome on [Discord](https://discord.gg/bR5VyATgka) or in the repositories:

- [create-vlang-app good first issues](https://github.com/Create-Vlang-App/create-vlang-app/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [CONTRIBUTING](https://github.com/Create-Vlang-App/create-vlang-app/blob/main/CONTRIBUTING.md)
- [cva-templates good first issues](https://github.com/Create-Vlang-App/cva-templates/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [CONTRIBUTING](https://github.com/Create-Vlang-App/cva-templates/blob/main/CONTRIBUTING.md)
- [website good first issues](https://github.com/Create-Vlang-App/website/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [Contributing docs](https://create-awesome-vlang-app.vercel.app/docs/contributing)
