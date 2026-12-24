![tasc.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/banner.svg)

# One device. Many identities.

**The open personal computing platform.**

Open by design. Offline first. Modular by nature. Intelligent when needed.

## About

Tasc is an open-source platform for modular, programmable personal computing.

Our design combines an embedded operating system, installable WebAssembly applications, a compiled declarative UI framework, interchangeable software cartridges, personal AI services and extensible hardware.

The first reference device is the LILYGO T-Deck Pro, but Tasc is designed to evolve across multiple hardware platforms. The current experiments run on a development computer. Hardware validation is still required.

## Manifesto

Personal computing should be personal again.

Your device. Your applications. Your data.

No mandatory cloud.<br>
No vendor lock-in.<br>
No unnecessary distractions.

**Carry what matters.**

## Ecosystem

![Distinct pixel symbols for Core, Specs, Registry, Link, Gateway, Workspace, Web and Community.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/ecosystem.svg)

- **[Core](https://github.com/tasc-run/core)** — Operating system, runtime, compiler, UI and SDK. Try the host-side manifest inspector and [light and dark UI previews](https://github.com/tasc-run/core/blob/main/docs/index.md).
- **[Specs](https://github.com/tasc-run/specs)** — Open specifications and protocols. Read the draft RFC, examples and decision records.
- **[Registry](https://github.com/tasc-run/registry)** — Applications, components and cartridges. Browse the sample catalog and rebuild the index.
- **[Gateway](https://github.com/tasc-run/gateway)** — Personal AI, MCP and synchronization. Try the local revision comparison.
- **[Link](https://github.com/tasc-run/link)** — Companion applications. Try the command-line sync preview.
- **[Web](https://github.com/tasc-run/web)** — Public website and documentation. Astro builds the home page and guide with the same theme and control definitions as the Core previews.
- **[Workspace](https://github.com/tasc-run/workspace)** — Multi-repository development environment. Use the checkout helper, checks and design system.
- **[Community](https://github.com/tasc-run/.github)** — Governance, templates and discussions. Read the contribution guide or join the conversation.

## Architecture

![Target design. The TSX-to-WASM compiler produces applications for a WebAssembly runtime on native services and hardware abstraction. Software cartridges, companion applications and a personal gateway are planned.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/architecture.svg)

A cartridge would select a set of applications for a particular use. The [first proposal](https://github.com/tasc-run/specs/blob/main/rfcs/0001-cartridge-manifest.md) explores how to describe that set. An offline device should be useful on its own, with a companion and personal gateway available by choice.

## Project status

**Early development — establishing the foundations.**

- **Implemented** — local checks, sample data, catalog generation and development guides.
- **Experimental** — cartridge manifests, themed host previews and an offline synchronization preview using fixtures.
- **Planned** — the operating system, compiler, WebAssembly runtime, compiled UI framework, installable software, native companions and optional AI services.
- **Hardware validation required** — boot, power, display, input and memory on the LILYGO T-Deck Pro. No device build is available.

## Get involved

[Website](https://tasc.run) · [Documentation](https://tasc.run/docs/) · [Development setup](https://github.com/tasc-run/workspace/blob/main/docs/index.md) · [Roadmap](https://github.com/orgs/tasc-run/projects/1) · [RFCs](https://github.com/tasc-run/specs/tree/main/rfcs)

[Issues](https://github.com/tasc-run/core/issues) · [Discussions](https://github.com/tasc-run/.github/discussions) · [Contribution guidelines](https://github.com/tasc-run/.github/blob/main/CONTRIBUTING.md) · [Security policy](https://github.com/tasc-run/.github/blob/main/SECURITY.md)

## License

[Core](https://github.com/tasc-run/core#license) uses MPL 2.0. Other original software uses Apache 2.0. Core material keeps its license when used in Web. Documentation and specifications use CC BY 4.0. Only the original [Registry metadata identified here](https://github.com/tasc-run/registry#license) is dedicated under CC0 1.0.

The Tasc name and visual identity are reserved under the [brand policy](https://github.com/tasc-run/.github/blob/main/BRAND.md). Third-party software, fonts and other materials retain their own terms.

---

Founded on December 23, 2026.

[https://tasc.run](https://tasc.run)
