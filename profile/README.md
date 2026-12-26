![tasc.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/banner.svg)

# One device. Many identities.

**The open personal computing platform.**

Open by design. Offline first. Modular by nature. Intelligent when needed.

[Explore Tasc](https://tasc.run/) · [Try System Core](https://sim.tasc.run/core/) · [Read the docs](https://docs.tasc.run/) · [Browse the registry](https://registry.tasc.run/) · [Help wanted](https://tasc.run/contributors/#start)

## About

Tasc is an open-source operating system for pocket computers. You can change the apps you carry, where they keep their data and even which Core runs them.

## Try it in your browser

- **Run an app.** Open [Calculator](https://sim.tasc.run/core/?app=calculator), [Ledger](https://sim.tasc.run/core/?app=ledger) or [Contacts](https://sim.tasc.run/core/?app=contacts). System Core runs the same WebAssembly packages as the firmware in local QEMU. Try switching between the reference Rust Core and the experimental TinyGo Core.
- **Plan a trip.** Reuse a checklist in [Pack](https://sim.tasc.run/core/?app=pack), convert distances in [Units](https://sim.tasc.run/core/?app=units) and read a simulated position in [Trail](https://sim.tasc.run/core/?app=trail).
- **[Find a virtual device](https://sim.tasc.run/core/?app=finder).** Approve a phone in Settings, ring the simulated T-Deck and test a [separation alert](https://docs.tasc.run/#lost-device). The experiment runs locally without Bluetooth or location access.
- **Try the [Field lab](https://docs.tasc.run/#field-lab).** Send a short message in [Mesh](https://sim.tasc.run/core/?app=mesh) or share test coordinates in [Find Me](https://sim.tasc.run/core/?app=find-me). Choose whether the virtual peer receives the message. The browser sends no radio signal and contacts no emergency service.
- **Compare two views.** [Tasc UI](https://ui.tasc.run/) shows Calculator with HTML controls and with the native monochrome renderer. [System screens](https://docs.tasc.run/#declarative-ui) use compiled TSX templates. The [app SDK](https://github.com/tasc-run/core/tree/main/sdk) supports a smaller layout with two text bindings and a button grid. Core handles focus and input.
- **Move your work.** Add a task on Device A with a [virtual cartridge](https://sim.tasc.run/core/#cartridge-lab) inserted. Eject it, switch to Device B and insert it again to finish the task. You can also carry [Calculator history](https://docs.tasc.run/#portable-sqlite) or [Contacts](https://docs.tasc.run/#portable-contacts) while leaving the apps installed locally. The standard demo stores data in plaintext.
- **[Try Secure Storage](https://sim.tasc.run/core/?secure=1#cartridge-lab).** Save a sample contact on an encrypted cartridge on A. Open it as a guest on B and C with the cartridge code alone. Their private data stays locked. [Follow the walkthrough](https://docs.tasc.run/#secure-storage) to bring edits back to A. Both demos are experimental. Use sample data only.

The separate [profile demo](https://sim.tasc.run/) switches between Essential and Focus. Both profiles share one browser note, separate from System Core.

## Manifesto

Personal computing should be personal again.

Your device. Your applications. Your data.

No mandatory cloud.<br>
No vendor lock-in.<br>
No unnecessary distractions.

**Carry what matters.**

## [Tasc Find](https://find.tasc.run/)

An open, experimental protocol for finding lost devices over LoRa. Community repeaters forward encrypted reports without reading the coordinates. You can [try a standalone relay](https://find.tasc.run/#relay) or [check your own implementation](https://github.com/tasc-run/find/tree/main/find) without Tasc OS, a Tasc device or an account.

[Repository](https://github.com/tasc-run/find) · [Packet format](https://github.com/tasc-run/find/blob/main/docs/find-network.md) · [International and regional guides](https://find.tasc.run/guide/) · [Simulated network](https://docs.tasc.run/#find-relay)

The radio profile, hardware validation and field safeguards are still open. No automatic Meshtastic or MeshCore interoperability is available.

## Ecosystem

![Distinct pixel symbols for Core, Specs, Registry, Link, Gateway, Workspace, Web, Community and Tasc Find.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/ecosystem.svg)

- **[Core](https://github.com/tasc-run/core)** — Firmware, WebAssembly runtime, App Manager and the [browser simulator](https://sim.tasc.run/core/).
- **[Specs](https://github.com/tasc-run/specs)** — Drafts for cartridge manifests, app packages and portable cartridges, test vectors and architecture decisions.
- **[Registry](https://github.com/tasc-run/registry)** — [Sample catalog](https://registry.tasc.run/) and tools to reproduce its index.
- **[Gateway](https://github.com/tasc-run/gateway)** — Local revision comparison and a temporary queue for encrypted Tasc Find reports. Personal AI services and MCP integration are planned.
- **[Link](https://github.com/tasc-run/link)** — Virtual phone pairing, encrypted test positions and a command-line sync preview.
- **[Tasc Find](https://github.com/tasc-run/find)** — Open LoRa protocol experiment, standalone relay tests and regional hardware guides.
- **[Web](https://github.com/tasc-run/web)** — Public website and [documentation](https://docs.tasc.run/).
- **[Workspace](https://github.com/tasc-run/workspace)** — Multi-repository setup, shared design system and compatibility tests for both cores.
- **[Community](https://github.com/tasc-run/.github)** — Governance, templates and discussions. Read the contribution guide or join the conversation.

## Architecture

![Local QEMU runs WebAssembly apps on Rust or TinyGo with TSX views and virtual cartridges. More app layouts, physical cartridges, companion apps and a personal gateway are planned.](https://raw.githubusercontent.com/tasc-run/.github/main/profile/assets/architecture.svg)

The [catalog manifest](https://github.com/tasc-run/specs/blob/main/rfcs/0001-cartridge-manifest.md) lists app IDs. A [`.tasc` package](https://github.com/tasc-run/specs/blob/main/rfcs/0002-app-package.md) carries one WebAssembly module and its requested permissions. An experimental [portable cartridge](https://github.com/tasc-run/specs/blob/main/rfcs/0003-portable-cartridges.md) can carry reviewed Organizer packages, a note, an agenda and app databases.

Follow the [firmware lab](https://lab.tasc.run/) to run the ESP32-S3 image locally in QEMU. [App Manager](https://github.com/tasc-run/workspace/blob/main/docs/index.md#app-manager) can install, update and remove trusted packages without rebuilding the firmware. New installations and updates start read-only. The experiment has no publisher authentication or sandbox for untrusted code.

## Project status

**Early development — establishing the foundations.**

- **Available now** — Browser experiments, local QEMU builds, offline manifest checks and a reproducible sample catalog. [Calendar, Clock and Tasks](https://docs.tasc.run/#calendar) share a scheduler and notifications. Link and Gateway can compare sample revisions offline and simulate delayed delivery of encrypted Find reports.
- **On the [roadmap](https://github.com/tasc-run/specs/blob/main/docs/roadmap.md)** — More declarative layouts, a Today view, widgets, physical cartridges, companion sync, optional AI services and offline maps.
- **Hardware validation required** — The [Hardware lab](https://docs.tasc.run/#hardware-lab) simulates device conditions. Boot, power, display, input and memory still need testing on the first reference board, the LILYGO T-Deck Pro. The [onboard GPS and radio status check](https://docs.tasc.run/#onboard-bench) and [microSD driver](https://github.com/tasc-run/core/tree/main/firmware/drivers/cartridge) await [testing on both board revisions](https://github.com/tasc-run/core/issues/1). Mesh and Find Me still use an external radio companion for physical trials. Keep emulator images off physical boards.

## Get involved

[Meet the contributors and choose a first task](https://tasc.run/contributors/). These [help wanted issues](https://github.com/search?q=org%3Atasc-run+is%3Aissue+is%3Aopen+label%3A%22help+wanted%22&type=issues) include commands you can run without a board.

- **Documentation** · [Explain why a relay drops a packet at 900 seconds](https://github.com/tasc-run/find/issues/1).
- **Rust and Go** · [Test the same timestamps on both cores](https://github.com/tasc-run/core/issues/3).
- **WebAssembly** · [Check what happens when the simulator gets a 404](https://github.com/tasc-run/core/issues/4).
- **TypeScript** · [Test a Gateway with an empty inventory](https://github.com/tasc-run/gateway/issues/1).

Check the comments before starting. You can also [review a cartridge design decision](https://github.com/tasc-run/specs/issues/1), [reproduce an offline sync problem](https://github.com/tasc-run/link/issues/1) or ask a question in [Developer support](https://github.com/orgs/tasc-run/discussions/categories/developer-support).

[Website](https://tasc.run/) · [Documentation](https://docs.tasc.run/) · [Development setup](https://github.com/tasc-run/workspace/blob/main/docs/index.md) · [Roadmap](https://github.com/orgs/tasc-run/projects/1) · [RFCs](https://github.com/tasc-run/specs/tree/main/rfcs)

[Issues](https://github.com/tasc-run/core/issues) · [Discussions](https://github.com/tasc-run/.github/discussions) · [Contribution guidelines](https://github.com/tasc-run/.github/blob/main/CONTRIBUTING.md) · [Security policy](https://github.com/tasc-run/.github/blob/main/SECURITY.md)

## License

[Core](https://github.com/tasc-run/core#license) uses MPL 2.0. Other original software uses Apache 2.0. Core material keeps its license when used in Web. Documentation and specifications use CC BY 4.0. Only the original [Registry metadata identified here](https://github.com/tasc-run/registry#license) is dedicated under CC0 1.0.

The Tasc name and visual identity are reserved under the [brand policy](https://github.com/tasc-run/.github/blob/main/BRAND.md). Third-party software, fonts and other materials retain their own terms.

---

Founded on December 23, 2026.

[https://tasc.run](https://tasc.run)
