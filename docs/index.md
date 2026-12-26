# Maintaining the community repository

The [community contributors page](../CONTRIBUTORS.md) links to the [project directory](https://tasc.run/contributors/). Follow the [recognition process](../CONTRIBUTING.md#recognition) for contributions outside Git history.

Start with the [public profile](../profile/README.md) and [contribution guide](../CONTRIBUTING.md). Use the [governance model](../GOVERNANCE.md) for cross-project decisions.

Check feature claims against the [public demos and guides](https://docs.tasc.run/) and the [roadmap](https://github.com/tasc-run/specs/blob/main/docs/roadmap.md). Distinguish browser examples, local QEMU results and observations on a physical board. Keep the [home page](https://tasc.run/) and profile in step when a feature becomes available.

The defaults GitHub inherits live in `.github/ISSUE_TEMPLATE`. The top-level directory mirrors them so contributors can browse the templates directly. Change both in the same pull request and run `diff -ru ISSUE_TEMPLATE .github/ISSUE_TEMPLATE`. Check the issue chooser in a sibling repository with no custom templates.

Edit artwork in [Workspace](https://github.com/tasc-run/workspace/tree/main/design-system). Run `pnpm github:assets` there and review the generated changes here. Preview the profile from a signed-out browser at mobile and desktop widths. Confirm that every pictured component has a status and every repository link resolves.
