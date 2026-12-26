# Community contributors

Community contributors maintain the public profile, issue templates and project guidelines shared across Tasc.

<!-- tasc:credits -->

## Commit contributors

[@frnwtr](https://github.com/frnwtr)

[GitHub contributors](https://github.com/tasc-run/.github/graphs/contributors) · [Request credit for testing, design or review](https://github.com/tasc-run/.github/blob/main/CONTRIBUTING.md#recognition)

<!-- /tasc:credits -->

## First contribution

Try describing a browser problem using the [issue templates](ISSUE_TEMPLATE). Can a reader tell whether it happened in the simulator, in local QEMU or on a real device? Draft a clarification using fictional data and check the Markdown preview. Keep the browsable templates and [GitHub defaults](.github/ISSUE_TEMPLATE) identical.

From the repository root, run

```sh
diff -ru ISSUE_TEMPLATE .github/ISSUE_TEMPLATE
```

An empty result means both copies match. For an issue in the simulator itself, use [Core](https://github.com/tasc-run/core/issues).

## Share your work

[Search community issues](https://github.com/tasc-run/.github/issues) before opening one. Fork the repository, create a branch and open a focused pull request linking the issue. Include the preview and the check you ran. Ask another contributor to review it.

[Contribution guide](CONTRIBUTING.md) · [Report a vulnerability privately](SECURITY.md) · [All Tasc contributors](https://tasc.run/contributors/)
