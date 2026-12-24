![tasc.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/banner.svg)

# One device. Many identities.

**The open personal computing platform.**

Open by design. Offline first. Modular by nature. Intelligent when needed.

[Try the simulator](https://sim.tasc.run/) · [Read the docs](https://docs.tasc.run/) · [Browse the registry](https://registry.tasc.run/)

## About

Tasc is an open-source platform for modular, programmable personal computing.

Our design combines an embedded operating system, installable WebAssembly applications, a compiled declarative UI framework, interchangeable software cartridges, personal AI services and extensible hardware.

The first reference device is the LILYGO T-Deck Pro, but Tasc is designed to evolve across multiple hardware platforms. Validation on the board is still ahead.

Try Notes, Clock and Timer in the browser. Write a note in Essential, switch to Focus and open Notes again. The simulator keeps the note in your browser. To run the actual firmware, [start QEMU locally](https://github.com/tasc-run/workspace/blob/main/docs/index.md#run-tasc-locally).

## Manifesto

Personal computing should be personal again.

Your device. Your applications. Your data.

No mandatory cloud.<br>
No vendor lock-in.<br>
No unnecessary distractions.

**Carry what matters.**

## Ecosystem

Try [cartridges](https://sim.tasc.run/) or [run Rust and TinyGo Core in your browser](https://sim.tasc.run/core/). The [firmware lab](https://lab.tasc.run/) explains how to run the ESP32-S3 image locally in QEMU.

![Distinct pixel symbols for Core, Specs, Registry, Link, Gateway, Workspace, Web and Community.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/ecosystem.svg)

- **[Core](https://github.com/tasc-run/core)** — Firmware, WebAssembly runtime, App Manager and the [browser simulator](https://sim.tasc.run/). Explore the [UI previews](https://github.com/tasc-run/core/blob/main/docs/index.md#shared-controls).
- **[Specs](https://github.com/tasc-run/specs)** — Drafts for cartridge manifests and app packages, test vectors and architecture decisions.
- **[Registry](https://github.com/tasc-run/registry)** — [Sample catalog](https://registry.tasc.run/) and tools to reproduce its index.
- **[Gateway](https://github.com/tasc-run/gateway)** — Local revision comparison for synchronization. Personal AI services and MCP integration are planned.
- **[Link](https://github.com/tasc-run/link)** — Command-line sync preview for future companion apps.
- **[Web](https://github.com/tasc-run/web)** — Public website and [documentation](https://docs.tasc.run/).
- **[Workspace](https://github.com/tasc-run/workspace)** — Multi-repository setup, shared design system and compatibility tests for both cores.
- **[Community](https://github.com/tasc-run/.github)** — Governance, templates and discussions. Read the contribution guide or join the conversation.

## Architecture

![Local QEMU firmware runs installable WebAssembly Notes, Timer and Calculator apps on a Rust or TinyGo Core with native services and ESP-IDF drivers. General TSX compilation, on-device cartridge loading, companion apps and a personal gateway are planned.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/architecture.svg)

The [cartridge draft](https://github.com/tasc-run/specs/blob/main/rfcs/0001-cartridge-manifest.md) lists app IDs. A [`.tasc` package](https://github.com/tasc-run/specs/blob/main/rfcs/0002-app-package.md) carries one WebAssembly module and its requested permissions.

In local QEMU, [App Manager](https://github.com/tasc-run/workspace/blob/main/docs/index.md#app-manager) can install, update and remove trusted packages without rebuilding the firmware. Notes apps share one document. [Timer](https://docs.tasc.run/#timer) and [Calculator](https://docs.tasc.run/#calculator) keep private data with your permission. New installations and updates start read-only. The experiment has no publisher authentication or sandbox for untrusted code.

## Project status

**Early development — establishing the foundations.**

- **Implemented** — browser simulator, offline manifest checks, sample catalog generation and development guides.
- **Experimental** — The browser runs Rust and TinyGo Core as WebAssembly. [Home, Status, About, Notes, Settings and Timer](https://sim.tasc.run/core/) share their native renderer and [Tasc Terminal](https://github.com/tasc-run/core/tree/main/firmware/fonts) with the firmware. Open Settings from Home to inspect the device and adjust text, theme or sensor access. Try [Calculator and the shared controls](https://ui.tasc.run/) or [run Calculator in System Core](https://sim.tasc.run/core/?app=calculator). The [app SDK](https://github.com/tasc-run/core/tree/main/sdk) compiles a limited TSX grid for Rust and Go guests. Explore the e-paper target and simulate a missing service in the [Hardware lab](https://docs.tasc.run/#hardware-lab). Both local QEMU builds run Rust and Go apps and preserve saved state across restarts. Rust is the reference Core. Sync previews use sample data.
- **Planned** — General TSX-to-WASM compilation, more app layouts, on-device cartridge loading, native companion apps and optional AI services.
- **Hardware validation required** — boot, power, display, input and memory on the LILYGO T-Deck Pro. Keep emulator images off physical boards.

## Get involved

[Website](https://tasc.run/) · [Documentation](https://docs.tasc.run/) · [Development setup](https://github.com/tasc-run/workspace/blob/main/docs/index.md) · [Roadmap](https://github.com/orgs/tasc-run/projects/1) · [RFCs](https://github.com/tasc-run/specs/tree/main/rfcs)

[Issues](https://github.com/tasc-run/core/issues) · [Discussions](https://github.com/tasc-run/.github/discussions) · [Contribution guidelines](https://github.com/tasc-run/.github/blob/main/CONTRIBUTING.md) · [Security policy](https://github.com/tasc-run/.github/blob/main/SECURITY.md)

## License

[Core](https://github.com/tasc-run/core#license) uses MPL 2.0. Other original software uses Apache 2.0. Core material keeps its license when used in Web. Documentation and specifications use CC BY 4.0. Only the original [Registry metadata identified here](https://github.com/tasc-run/registry#license) is dedicated under CC0 1.0.

The Tasc name and visual identity are reserved under the [brand policy](https://github.com/tasc-run/.github/blob/main/BRAND.md). Third-party software, fonts and other materials retain their own terms.

---

Founded on December 23, 2026.

[https://tasc.run](https://tasc.run)
